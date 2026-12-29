<script setup lang="ts">
import { ref, onMounted, nextTick } from 'vue';
import { Bot, X, Send, Play, Terminal, Loader2, CheckCircle2, AlertCircle } from 'lucide-vue-next';

interface RoutineTask {
  id: string;
  title: string;
  description: string;
  category: string;
}

interface TaskResult {
  taskId: string;
  success: boolean;
  summary: string;
  output: string;
  durationMs: number;
}

interface ChatItem {
  role: 'user' | 'assistant';
  content: string;
  taskResult?: TaskResult | null;
}

const props = defineProps<{
  isOpen: boolean;
}>();

const emit = defineEmits<{
  (e: 'close'): void;
}>();

const apiBase = (import.meta as unknown as { env?: Record<string, string> }).env?.VITE_OPS_API_URL || '';
const apiOnline = ref<boolean | null>(null);
const tasks = ref<RoutineTask[]>([]);
const messages = ref<ChatItem[]>([
  {
    role: 'assistant',
    content: 'AI Ops Assistant ready. Pick a routine task below or ask a question.'
  }
]);
const input = ref('');
const loading = ref(false);
const chatContainer = ref<HTMLElement | null>(null);

async function scrollToBottom() {
  await nextTick();
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight;
  }
}

async function checkHealthAndLoadTasks() {
  try {
    const res = await fetch(`${apiBase}/api/ops/health`);
    apiOnline.value = res.ok;
    if (res.ok) {
      const tRes = await fetch(`${apiBase}/api/ops/tasks`);
      if (tRes.ok) {
        tasks.value = await tRes.json();
      }
    }
  } catch {
    apiOnline.value = false;
  }
}

async function runTask(task: RoutineTask) {
  if (loading.value) return;
  messages.value.push({ role: 'user', content: `Run task: ${task.title}` });
  loading.value = true;
  await scrollToBottom();

  try {
    const res = await fetch(`${apiBase}/api/ops/tasks/${encodeURIComponent(task.id)}/run`, {
      method: 'POST'
    });
    const data: TaskResult = await res.json();
    messages.value.push({
      role: 'assistant',
      content: `${data.summary} (${data.durationMs} ms)`,
      taskResult: data
    });
  } catch (err) {
    messages.value.push({
      role: 'assistant',
      content: `Failed to reach .NET Ops API: ${err instanceof Error ? err.message : 'Unknown error'}`
    });
  } finally {
    loading.value = false;
    await scrollToBottom();
  }
}

async function sendMessage() {
  const text = input.value.trim();
  if (!text || loading.value) return;

  input.value = '';
  messages.value.push({ role: 'user', content: text });
  loading.value = true;
  await scrollToBottom();

  try {
    const history = messages.value.slice(-10).map((m) => ({
      role: m.role,
      content: m.content
    }));
    const res = await fetch(`${apiBase}/api/ops/chat`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ message: text, history })
    });
    const data = await res.json();
    messages.value.push({
      role: 'assistant',
      content: data.reply || data.error || 'No response',
      taskResult: data.taskResult ?? null
    });
  } catch (err) {
    messages.value.push({
      role: 'assistant',
      content: `Error: ${err instanceof Error ? err.message : 'Failed to connect to .NET Ops API'}`
    });
  } finally {
    loading.value = false;
    await scrollToBottom();
  }
}

onMounted(() => {
  checkHealthAndLoadTasks();
});
</script>

<template>
  <Teleport to="body">
    <div
      v-if="props.isOpen"
      class="fixed inset-0 z-50 flex justify-end bg-slate-900/40 backdrop-blur-sm"
      @click.self="emit('close')"
    >
      <div class="flex h-full w-full max-w-md flex-col bg-white shadow-2xl dark:bg-slate-900">
        <!-- Header -->
        <div class="flex items-center justify-between border-b border-slate-200 px-4 py-3 dark:border-slate-800">
          <div class="flex items-center gap-2.5">
            <div class="flex h-9 w-9 items-center justify-center rounded-xl bg-emerald-500/10 text-emerald-600 dark:text-emerald-400">
              <Bot class="h-5 w-5" />
            </div>
            <div>
              <h2 class="text-sm font-semibold text-slate-900 dark:text-white">AI Ops Assistant</h2>
              <div class="flex items-center gap-1.5 text-xs">
                <span
                  class="h-2 w-2 rounded-full"
                  :class="apiOnline === true ? 'bg-emerald-500' : apiOnline === false ? 'bg-rose-500' : 'bg-amber-400'"
                />
                <span class="text-slate-500 dark:text-slate-400">
                  {{ apiOnline === true ? 'Edge API Online' : apiOnline === false ? 'Edge API Offline' : 'Checking...' }}
                </span>
              </div>
            </div>
          </div>
          <button
            type="button"
            class="rounded-lg p-1.5 text-slate-400 hover:bg-slate-100 hover:text-slate-600 dark:hover:bg-slate-800"
            @click="emit('close')"
          >
            <X class="h-5 w-5" />
          </button>
        </div>

        <!-- Routine Task Chips -->
        <div v-if="tasks.length > 0" class="flex flex-wrap gap-1.5 border-b border-slate-100 bg-slate-50/70 px-4 py-2.5 dark:border-slate-800 dark:bg-slate-950/40">
          <button
            v-for="task in tasks"
            :key="task.id"
            type="button"
            :disabled="loading"
            class="inline-flex items-center gap-1 rounded-full border border-slate-200 bg-white px-2.5 py-1 text-xs font-medium text-slate-700 transition hover:border-emerald-400 hover:text-emerald-600 disabled:opacity-50 dark:border-slate-700 dark:bg-slate-800 dark:text-slate-200"
            :title="task.description"
            @click="runTask(task)"
          >
            <Play class="h-3 w-3" />
            {{ task.title }}
          </button>
        </div>

        <!-- Messages -->
        <div ref="chatContainer" class="flex-1 space-y-3 overflow-y-auto p-4">
          <div
            v-for="(msg, idx) in messages"
            :key="idx"
            class="flex flex-col"
            :class="msg.role === 'user' ? 'items-end' : 'items-start'"
          >
            <div
              class="max-w-[88%] rounded-2xl px-3.5 py-2.5 text-sm leading-relaxed"
              :class="
                msg.role === 'user'
                  ? 'bg-emerald-600 text-white'
                  : 'bg-slate-100 text-slate-800 dark:bg-slate-800 dark:text-slate-100'
              "
            >
              <p class="whitespace-pre-wrap">{{ msg.content }}</p>

              <div
                v-if="msg.taskResult && msg.taskResult.output"
                class="mt-2 rounded-lg border border-slate-200/80 bg-slate-950 p-2.5 text-xs text-slate-200 dark:border-slate-700"
              >
                <div class="mb-1 flex items-center gap-1.5 font-mono text-[11px] text-slate-400">
                  <Terminal class="h-3.5 w-3.5" />
                  <span>{{ msg.taskResult.taskId }}</span>
                  <CheckCircle2 v-if="msg.taskResult.success" class="ml-auto h-3.5 w-3.5 text-emerald-400" />
                  <AlertCircle v-else class="ml-auto h-3.5 w-3.5 text-rose-400" />
                </div>
                <pre class="max-h-48 overflow-auto whitespace-pre-wrap font-mono text-[11px] leading-snug">{{ msg.taskResult.output }}</pre>
              </div>
            </div>
          </div>

          <div v-if="loading" class="flex items-center gap-2 text-xs text-slate-400">
            <Loader2 class="h-4 w-4 animate-spin" />
            <span>Running...</span>
          </div>
        </div>

        <!-- Input -->
        <form
          class="flex items-center gap-2 border-t border-slate-200 p-3 dark:border-slate-800"
          @submit.prevent="sendMessage"
        >
          <input
            v-model="input"
            type="text"
            placeholder="Ask AI Ops or type 'git status', 'test'..."
            class="flex-1 rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-sm text-slate-900 outline-none focus:border-emerald-500 dark:border-slate-700 dark:bg-slate-800 dark:text-white"
          />
          <button
            type="submit"
            :disabled="loading || !input.trim()"
            class="inline-flex h-9 w-9 items-center justify-center rounded-xl bg-emerald-600 text-white transition hover:bg-emerald-700 disabled:opacity-50"
          >
            <Send class="h-4 w-4" />
          </button>
        </form>
      </div>
    </div>
  </Teleport>
</template>
