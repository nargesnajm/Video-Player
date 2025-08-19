<template>
  <div ref="container" class="relative bg-black rounded-xl  shadow-lg">
    <video
      ref="video"
      :src="src"
      :poster="posterUrl"
      :muted="isMuted"
      class="w-full rounded-t-xl"
      @timeupdate="onTimeUpdate"
      @loadedmetadata="onLoadedMetadata"
      @ended="$emit('toggle-play')"
    ></video>

    <!-- Controls -->
    <div
      class="absolute bottom-0 left-0 right-0 rounded-b-xl bg-gradient-to-t from-black/80 to-transparent text-white px-4 py-3 space-y-3"
    >
      <!-- Progress -->
      <div class="flex items-center gap-3">
        <span class="text-xs md:text-sm opacity-80">{{ formatTime(currentTime) }}</span>

        <input
          type="range"
          min="0"
          max="100"
          step="0.1"
          :value="progress"
          class="flex-1 accent-indigo-500 cursor-pointer"
          @input="onSeekInput"
        />

        <span class="text-xs md:text-sm opacity-80">{{ formatTime(duration) }}</span>
      </div>

      <!-- Buttons -->
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2">
          <!-- Play -->
          <button
            class="w-10 h-10 flex items-center justify-center rounded-full bg-indigo-600 hover:bg-indigo-500 hover:scale-105 transition"
            @click="$emit('toggle-play')"
          >
            <span v-if="!isPlaying">▶</span>
            <span v-else>⏸</span>
          </button>

          <!-- Mute -->
          <button
            class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-700 hover:bg-gray-600 hover:scale-105 transition"
            @click="$emit('toggle-mute')"
          >
            <span v-if="isMuted">🔇</span>
            <span v-else>🔊</span>
          </button>

          <!-- Volume -->
          <input
            type="range"
            min="0"
            max="1"
            step="0.01"
            :value="volume"
            class="w-28 accent-indigo-500 cursor-pointer"
            @input="$emit('volume-change', Number($event.target.value))"
          />

          <!-- Speed -->
          <select
            :value="rate"
            class="rounded-lg bg-gray-700 px-2 py-1 text-sm hover:bg-gray-600 transition"
            @change="$emit('rate-change', Number($event.target.value))"
          >
            <option :value="0.5">×0.5</option>
            <option :value="1">×1</option>
            <option :value="1.5">×1.5</option>
            <option :value="2">×2</option>
          </select>
        </div>

        <div class="flex items-center gap-2">
          <!-- Poster -->
          <label
            class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-700 hover:bg-gray-600 cursor-pointer hover:scale-105 transition"
          >
            🖼️
            <input
              type="file"
              accept="image/*"
              class="hidden"
              @change="onPosterFile"
            />
          </label>

          <!-- Fullscreen -->
          <button
            class="w-10 h-10 flex items-center justify-center rounded-full bg-gray-700 hover:bg-gray-600 hover:scale-105 transition"
            @click="$emit('toggle-fullscreen', container)"
          >
            <span v-if="!isFullscreen">⛶</span>
            <span v-else>🗗</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from "vue";

const props = defineProps({
  src: String,
  posterUrl: String,
  isPlaying: Boolean,
  isMuted: Boolean,
  volume: Number,
  rate: Number,
  duration: Number,
  currentTime: Number,
  progress: Number,
  isFullscreen: Boolean,
  isPiP: Boolean,
 
});

const emit = defineEmits([
  "toggle-play",
  "toggle-mute",
  "volume-change",
  "rate-change",
  "seek",
  "toggle-fullscreen",
  "poster-change",
  "update:currentTime",
  "update:duration",
  "toggle-PiP",
]);

const video = ref(null);
const container = ref(null);

onMounted(() => {
  if (props.isPlaying) video.value.play().catch(() => {});
  else video.value.pause();

  video.value.muted = props.isMuted;
  video.value.volume = props.volume;
  video.value.playbackRate = props.rate;
});

watch(() => props.isPlaying, (newVal) => {
  if (newVal) video.value.play().catch(() => {});
  else video.value.pause();
});

watch(() => props.isMuted, (newVal) => {
  video.value.muted = newVal;
});

watch(() => props.volume, (val) => {
  video.value.volume = val;
});

watch(() => props.rate, (val) => {
  video.value.playbackRate = val;
});

function onTimeUpdate() {
  emit("update:currentTime", video.value.currentTime);
  if (video.value.duration) emit("update:duration", video.value.duration);
}

function onLoadedMetadata() {
  emit("update:duration", video.value.duration);
}

function onSeekInput(event) {
  const seekTime = (Number(event.target.value) / 100) * props.duration;
  video.value.currentTime = seekTime;
  emit("seek", seekTime);
}

function formatTime(sec) {
  if (!isFinite(sec)) return "00:00";
  const s = Math.floor(sec % 60);
  const m = Math.floor((sec / 60) % 60);
  const h = Math.floor(sec / 3600);
  const pad = (n) => n.toString().padStart(2, "0");
  return h > 0 ? `${h}:${pad(m)}:${pad(s)}` : `${pad(m)}:${pad(s)}`;
}

function onPosterFile(e) {
  const file = e.target.files?.[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = () => emit("poster-change", reader.result);
  reader.readAsDataURL(file);
}
</script>
