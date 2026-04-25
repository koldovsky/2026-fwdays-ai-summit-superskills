<script setup lang="ts">
import { computed, watch } from "vue";
import { useNav } from "@slidev/client";
import { useNow, useStorage } from "@vueuse/core";

const PRESENTATION_MINUTES = 35;

const { slides, currentSlideNo } = useNav();

const totalSlides = computed(() => slides.value.length);
const showHud = computed(() => currentSlideNo.value > 1);

const startedAt = useStorage<number | null>(
  "ai-summit-deck-started-at",
  null,
);

watch(
  currentSlideNo,
  (no) => {
    if (no > 1 && !startedAt.value) {
      startedAt.value = Date.now();
    }
  },
  { immediate: true },
);

const now = useNow({ interval: 1000 });

const totalDurationSeconds = PRESENTATION_MINUTES * 60;

const contentSlides = computed(() => Math.max(1, totalSlides.value - 1));
const secondsPerSlide = computed(
  () => totalDurationSeconds / contentSlides.value,
);

const elapsedSeconds = computed(() => {
  if (!startedAt.value) return 0;
  return Math.max(0, (now.value.getTime() - startedAt.value) / 1000);
});

const expectedSlide = computed(() => {
  if (!startedAt.value) return currentSlideNo.value;
  return Math.min(
    totalSlides.value,
    2 + elapsedSeconds.value / secondsPerSlide.value,
  );
});

const secondsDiff = computed(
  () => (currentSlideNo.value - expectedSlide.value) * secondsPerSlide.value,
);

const paceClass = computed(() => {
  if (!startedAt.value) return "pace-idle";
  const s = secondsDiff.value;
  if (s > 60) return "pace-fast";
  if (s > 30) return "pace-ahead";
  if (s >= -30) return "pace-on";
  if (s >= -60) return "pace-slow";
  return "pace-late";
});

function formatMmSs(totalSeconds: number): string {
  const abs = Math.max(0, Math.round(totalSeconds));
  const mm = Math.floor(abs / 60);
  const ss = (abs % 60).toString().padStart(2, "0");
  return `${mm}:${ss}`;
}

const offsetLabel = computed(() => {
  if (!startedAt.value) return "";
  const s = Math.round(secondsDiff.value);
  const sign = s >= 0 ? "+" : "−";
  return `${sign}${formatMmSs(Math.abs(s))}`;
});

const remainingLabel = computed(() => {
  if (!startedAt.value) return formatMmSs(totalDurationSeconds);
  const remaining = totalDurationSeconds - elapsedSeconds.value;
  if (remaining <= 0) return "0:00";
  return formatMmSs(remaining);
});

const isOvertime = computed(
  () => !!startedAt.value && elapsedSeconds.value >= totalDurationSeconds,
);

const tooltip = computed(() => {
  if (!startedAt.value) return "Таймер запуститься на 2-му слайді";
  const elapsedMin = Math.floor(elapsedSeconds.value / 60);
  const elapsedSec = Math.floor(elapsedSeconds.value % 60)
    .toString()
    .padStart(2, "0");
  return `Минуло: ${elapsedMin}:${elapsedSec} з ${PRESENTATION_MINUTES}:00 · подвійний клік — рестарт`;
});

function resetTimer() {
  startedAt.value = Date.now();
}
</script>

<template>
  <div v-if="showHud" class="ai-summit-global-logo">
    <img src="/ai-summit-logo.png" alt="fwdays AI Summit" />
  </div>

  <div
    v-if="showHud"
    :class="['slide-hud', paceClass]"
    :title="tooltip"
    @dblclick="resetTimer"
  >
    <div class="slide-hud__row">
      <span class="slide-hud__cur">{{ currentSlideNo }}</span>
      <span class="slide-hud__slash">/</span>
      <span class="slide-hud__tot">{{ totalSlides }}</span>
    </div>
    <div v-if="offsetLabel" class="slide-hud__offset">{{ offsetLabel }}</div>
    <div :class="['slide-hud__remaining', { 'is-overtime': isOvertime }]">
      <span class="slide-hud__remaining-label">LEFT</span>
      <span class="slide-hud__remaining-value">{{ remainingLabel }}</span>
    </div>
  </div>
</template>

<style scoped>
.ai-summit-global-logo {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 50;
  pointer-events: none;
}

.ai-summit-global-logo img {
  height: 64px;
  width: auto;
  display: block;
  opacity: 0.95;
}

.slide-hud {
  position: fixed;
  bottom: 10px;
  right: 16px;
  z-index: 100;
  padding: 5px 8px 6px;
  border-radius: 3px;
  font-family:
    ui-monospace, "Cascadia Code", "Segoe UI Mono", Consolas, monospace;
  font-size: 10px;
  font-weight: 600;
  line-height: 1.2;
  letter-spacing: 0.02em;
  font-variant-numeric: tabular-nums;
  pointer-events: auto;
  user-select: none;
  cursor: pointer;
  transform: scale(0.5);
  transform-origin: bottom right;
  transition:
    color 0.4s,
    border-color 0.4s,
    background 0.4s,
    text-shadow 0.4s;
  box-shadow:
    0 0 0 1px rgba(0, 0, 0, 0.35) inset,
    0 1px 8px rgba(0, 0, 0, 0.35);
}

.slide-hud__row {
  display: grid;
  grid-template-columns: 3ch 1ch 3ch;
  column-gap: 2px;
  align-items: center;
}

.slide-hud__cur {
  text-align: right;
}

.slide-hud__slash {
  text-align: center;
  opacity: 0.7;
}

.slide-hud__tot {
  text-align: left;
}

.slide-hud__offset {
  margin-top: 3px;
  text-align: center;
  font-size: 9px;
  letter-spacing: 0.05em;
  opacity: 0.95;
}

.slide-hud__remaining {
  margin-top: 2px;
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 4px;
  font-size: 9px;
  letter-spacing: 0.05em;
}

.slide-hud__remaining-label {
  opacity: 0.55;
  font-weight: 500;
}

.slide-hud__remaining-value {
  font-weight: 700;
  opacity: 0.95;
}

.slide-hud__remaining.is-overtime .slide-hud__remaining-value {
  color: #ffb8b8;
  text-shadow: 0 0 6px rgba(255, 90, 90, 0.6);
  animation: hud-blink 1.2s ease-in-out infinite;
}

@keyframes hud-blink {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.45;
  }
}

/* Idle (timer not yet started — first slide already passed but no pace info yet) */
.slide-hud.pace-idle {
  color: #c9c9c9;
  text-shadow: 0 0 1px rgba(0, 0, 0, 0.9);
  background: linear-gradient(
    165deg,
    rgba(20, 20, 20, 0.82),
    rgba(35, 35, 35, 0.72)
  );
  border: 1px solid rgba(160, 160, 160, 0.28);
}

/* On pace — green (default look from course) */
.slide-hud.pace-on {
  color: #c8ffc4;
  text-shadow:
    0 0 6px rgba(80, 255, 120, 0.45),
    0 0 1px rgba(0, 0, 0, 0.9);
  background: linear-gradient(
    165deg,
    rgba(0, 14, 6, 0.82),
    rgba(0, 22, 10, 0.72)
  );
  border: 1px solid rgba(60, 200, 90, 0.28);
}

/* Slightly ahead — light blue */
.slide-hud.pace-ahead {
  color: #c4e0ff;
  text-shadow:
    0 0 6px rgba(120, 180, 255, 0.45),
    0 0 1px rgba(0, 0, 0, 0.9);
  background: linear-gradient(
    165deg,
    rgba(4, 12, 24, 0.82),
    rgba(8, 22, 40, 0.72)
  );
  border: 1px solid rgba(110, 170, 235, 0.32);
}

/* Significantly ahead — vivid blue */
.slide-hud.pace-fast {
  color: #aac8ff;
  text-shadow:
    0 0 8px rgba(80, 140, 255, 0.6),
    0 0 1px rgba(0, 0, 0, 0.9);
  background: linear-gradient(
    165deg,
    rgba(2, 10, 28, 0.85),
    rgba(6, 20, 50, 0.78)
  );
  border: 1px solid rgba(90, 150, 255, 0.45);
}

/* Slightly behind — yellow */
.slide-hud.pace-slow {
  color: #ffeaa0;
  text-shadow:
    0 0 6px rgba(255, 200, 60, 0.5),
    0 0 1px rgba(0, 0, 0, 0.9);
  background: linear-gradient(
    165deg,
    rgba(28, 22, 0, 0.85),
    rgba(45, 32, 0, 0.78)
  );
  border: 1px solid rgba(230, 190, 70, 0.42);
}

/* Significantly behind — red */
.slide-hud.pace-late {
  color: #ffb8b8;
  text-shadow:
    0 0 8px rgba(255, 90, 90, 0.6),
    0 0 1px rgba(0, 0, 0, 0.9);
  background: linear-gradient(
    165deg,
    rgba(36, 4, 4, 0.88),
    rgba(60, 8, 8, 0.82)
  );
  border: 1px solid rgba(240, 100, 100, 0.5);
}
</style>
