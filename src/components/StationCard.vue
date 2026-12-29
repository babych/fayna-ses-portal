<script setup lang="ts">
import { ref, computed } from 'vue';
import { useI18n } from 'vue-i18n';
import { Share2, Check } from 'lucide-vue-next';
import type { StationTelemetry } from '@/types/models';
import BatteryVisual from './BatteryVisual.vue';
import PowerFlowCard from './PowerFlowCard.vue';
import { useStationI18n } from '@/composables/useStationI18n';

const { t } = useI18n();
const { getStationName, getStationDesc } = useStationI18n();

const props = defineProps<{
  station: StationTelemetry;
  isInitialLoading?: boolean;
}>();

const emit = defineEmits<{
  (e: 'show-history', station: StationTelemetry): void;
  (e: 'remove', id: string): void;
}>();

const copied = ref(false);

const isElevator = computed(() => {
  return /elevator|ліфт/i.test(props.station.name) || /elevator|ліфт/i.test(props.station.description || '');
});

const isDeadDuringBlackout = computed(() => {
  return props.station.isStale && props.station.gridPower === 0;
});

const shareStation = async () => {
  const url = `${window.location.origin}/?station=${props.station.id}`;
  if (navigator.clipboard) {
    await navigator.clipboard.writeText(url).catch(() => {});
    copied.value = true;
    setTimeout(() => {
      copied.value = false;
    }, 2000);
  }
};

const formatTimeAgo = (seconds: number) => {
  if (seconds < 60) return t('secAgo', { n: seconds });
  const minutes = Math.floor(seconds / 60);
  if (minutes < 60) return t('minAgo', { n: minutes });
  const hours = Math.floor(minutes / 60);
  return t('hAgo', { n: hours });
};
</script>

<template>
  <article
    class="group relative h-full rounded-xl bg-light-surface-container-lowest border border-light-outline-variant p-4 sm:p-5 flex flex-col justify-between gap-4 hover:border-light-primary/40 hover:shadow-md transition-all duration-150"
  >
    <!-- Header -->
    <header class="flex items-start justify-between gap-2.5">
      <div class="min-w-0 flex-1">
        <div class="flex items-center gap-2">
          <button
            type="button"
            @click="emit('show-history', station)"
            @pointerenter="import('@/components/StationHistoryModal.vue').catch(() => {})"
            class="text-left group/title focus:outline-none min-w-0"
            :title="t('analytics')"
          >
            <h3 class="text-[15px] font-semibold text-light-on-surface tracking-tight truncate group-hover/title:text-light-primary transition-colors cursor-pointer">
              {{ getStationName(station) }}
            </h3>
          </button>
          <span v-if="station.isCustom" class="px-1.5 py-0.5 rounded text-[10px] font-semibold bg-light-secondary-container text-light-on-secondary-container shrink-0">
            {{ t('custom') }}
          </span>
        </div>
        <p class="text-xs text-light-on-surface-variant mt-0.5 min-h-[16px] truncate">
          {{ getStationDesc(station) || 'Power station' }}
        </p>
      </div>

      <button
        type="button"
        @click="shareStation"
        class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-light-surface-container-low text-light-on-surface-variant hover:text-light-on-surface transition-colors shrink-0"
        :class="copied ? 'bg-light-secondary-container text-light-on-secondary-container' : ''"
        :title="copied ? t('copied') : t('share')"
      >
        <Check v-if="copied" class="w-4 h-4" />
        <Share2 v-else class="w-4 h-4" />
      </button>
    </header>

    <!-- Compact Nordic Daylight Telemetry Box -->
    <button
      type="button"
      @click="emit('show-history', station)"
      class="w-full text-left bg-light-surface-container-low rounded-lg p-3.5 flex flex-col gap-2.5 hover:bg-light-surface-container transition-colors cursor-pointer"
    >
      <div class="flex items-baseline justify-between gap-2">
        <span
          class="font-mono text-xl font-bold tabular-nums"
          :class="isInitialLoading ? 'text-light-outline' : station.isDrained ? 'text-light-error' : station.batteryLevel < 25 ? 'text-warning' : 'text-light-secondary'"
        >
          {{ isInitialLoading ? '—' : `${Math.round(station.batteryLevel)}%` }}
        </span>
        <span v-if="station.batteryKwh > 0" class="font-mono text-xs font-medium text-light-on-surface-variant tabular-nums">
          {{ isInitialLoading ? '—' : `${station.remainingEnergyKwh.toFixed(1)} / ${station.batteryKwh} ${t('kwhUnit')}` }}
        </span>
      </div>

      <div class="w-full h-2 rounded-full bg-light-surface-container-high overflow-hidden">
        <div
          class="h-full rounded-full transition-all duration-500"
          :class="isInitialLoading ? 'bg-light-outline-variant' : station.isDrained ? 'bg-light-error' : station.batteryLevel < 25 ? 'bg-warning' : 'bg-light-secondary'"
          :style="{ width: isInitialLoading ? '0%' : `${Math.max(0, Math.min(100, station.batteryLevel))}%` }"
        ></div>
      </div>

      <div class="flex items-center justify-between gap-2 pt-0.5 text-xs text-light-on-surface-variant">
        <span class="tabular-nums truncate">
          {{ station.inverterKw > 0 ? `${t('history.inverter')}: ${station.inverterKw} ${t('kwUnit')} · ${station.inverterLoadPercent}%` : '—' }}
        </span>
        <span v-if="station.pvKw > 0" class="px-2 py-0.5 rounded-full text-[11px] font-medium bg-warning-container text-on-warning-container tabular-nums shrink-0">
          {{ station.pvKw }} {{ t('kwUnit') }} SES
        </span>
      </div>
    </button>

    <!-- Footer -->
    <footer class="flex items-center justify-between gap-2 pt-1 text-xs">
      <div class="flex items-center gap-1.5 min-w-0 truncate">
        <span
          v-if="!isInitialLoading && station.batteryPower > 50"
          class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-warning-container text-on-warning-container tabular-nums shrink-0"
        >
          ↑ {{ t('discharging') || '−' }} {{ Math.abs(station.batteryPower) >= 1000 ? `${(Math.abs(station.batteryPower) / 1000).toFixed(2)} ${t('kwUnit')}` : `${Math.abs(station.batteryPower)} ${t('wUnit')}` }}
        </span>
        <span
          v-else-if="!isInitialLoading && station.batteryPower < -50"
          class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-light-secondary-container text-light-on-secondary-container tabular-nums shrink-0"
        >
          ↓ {{ Math.abs(station.batteryPower) >= 1000 ? `${(Math.abs(station.batteryPower) / 1000).toFixed(2)} ${t('kwUnit')}` : `${Math.abs(station.batteryPower)} ${t('wUnit')}` }}
        </span>
        <span
          v-else
          class="inline-flex items-center gap-1.5 text-light-on-surface-variant shrink-0"
        >
          <span
            class="w-2 h-2 rounded-full shrink-0"
            :class="isInitialLoading ? 'bg-light-outline-variant' : station.isDrained ? 'bg-light-error' : station.isStale ? 'bg-warning' : 'bg-light-secondary'"
          ></span>
          <span>{{ isInitialLoading ? '—' : station.isDrained ? t('drainedTag') : station.isStale ? t('stale') : t('online') }}</span>
          <span class="opacity-60">· {{ isInitialLoading ? '—' : formatTimeAgo(station.ageSeconds) }}</span>
        </span>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <span
          v-if="!isInitialLoading && station.estimatedAutonomyHours && station.estimatedAutonomyHours > 0"
          class="font-mono text-xs font-medium text-light-on-surface-variant tabular-nums"
        >
          ~{{ station.estimatedAutonomyHours.toFixed(1) }} {{ t('hUnit') }}
        </span>
        <button
          v-if="station.isCustom"
          type="button"
          @click="emit('remove', station.id)"
          class="text-xs text-light-error hover:underline shrink-0"
        >
          {{ t('delete') }}
        </button>
      </div>
    </footer>
  </article>
</template>
