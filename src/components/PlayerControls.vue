<template>
  <div class="bg-gray-900 p-1 border-gray-700"
    :class="{ 'text-xs px-0 scale-[0.85]': isPiP }">
    <!-- Progress Bar -->
    <input
      type="range"
      min="0"
      max="100"
      step="0.1"
      :value="progress"
      @input="$emit('seek', $event.target.value)"
      class="w-full accent-red-500 cursor-pointer"
      :style="{
        background: `linear-gradient(to right, #8a8888 ${progress}%, #374151 ${progress}%)`
      }"
    />

    <!-- Controls -->
    <div class="flex justify-between items-center mt-3 text-white">
      <div class="flex items-center gap-4">
        <!-- Play/Pause -->
        <button
          @click="$emit('togglePlay')"
          class="bg-gray-700 hover:bg-gray-600 px-3 py-1 rounded-lg shadow-lg transition"
        >
          <span v-if="isPlaying">⏸</span>
          <span v-else>▶</span>
        </button>

        <!-- Volume + Slider -->
        <div
          class="flex items-end gap-2 relative"
          @mouseenter="showVolume = true"
          @mouseleave="showVolume = false"
        >
          <button
            @click="$emit('toggleMute')"
            class="bg-gray-700 hover:bg-gray-600 px-3 py-1 rounded-lg"
          >
            <!-- show mute if muted OR volume == 0 -->
            {{ muted || volume === 0 ? "🔇" : "🔊" }}
          </button>

          <!-- Slider (appears & pushes text right) -->
          <transition name="fade">
            <input
              v-if="showVolume"
              type="range"
              min="0"
              max="1"
              step="0.05"
              :value="volume"
              @input="handleVolumeChange"
              class="h-24 w-6 accent-red-500 cursor-pointer mb-4"
              :style="{
                background: `linear-gradient(to right, #8a8888 ${volume * 100}%, #374151 ${volume * 100}%)`
              }"
            />
          </transition>
        </div>

        <!-- Time Display -->
        <span class="text-sm font-mono transition-all duration-300">
          {{ formatTime(currentTime) }} {{ formatTime(duration) }}
        </span>
      </div>

      <div class="flex items-center gap-3">
        <!-- Speed -->
        <select
          @change="$emit('changeRate', parseFloat($event.target.value))"
          :value="playbackRate"
          class="bg-gray-700 px-2 py-1 rounded-lg"
        >
          <option :value="0.5">0.5x</option>
          <option :value="1">1x</option>
          <option :value="1.5">1.5x</option>
          <option :value="2">2x</option>
        </select>
         
        <!-- PiP -->
        <button
          @click="$emit('togglePiP')"
          class="bg-gray-700 hover:bg-gray-600 px-3 py-1 rounded-lg shadow"
        >
        {{ isPiP ? "🖵" : "🗗" }}
        </button>

        <!-- Fullscreen -->
        <button
          @click="$emit('toggleFullscreen')"
          class="bg-gray-700 hover:bg-gray-600 px-3 py-1 rounded-lg shadow"
        >
          ⛶
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    isPlaying: Boolean,
    currentTime: Number,
    duration: Number,
    progress: Number,
    volume: Number,
    muted: Boolean,
    playbackRate: Number,
    isPiP: Boolean,
  },
  data() {
    return {
      showVolume: false,
    };
  },
  methods: {
    formatTime(seconds) {
      if (isNaN(seconds)) return "00:00";
      const minutes = Math.floor(seconds / 60);
      const secs = Math.floor(seconds % 60);
      return `${String(minutes).padStart(2, "0")}:${String(secs).padStart(2, "0")}`;
    },
    handleVolumeChange(e) {
      const value = parseFloat(e.target.value);
      this.$emit("changeVolume", value);

      // auto mute/unmute logic
      if (value === 0 && !this.muted) {
        this.$emit("toggleMute");
      }
      if (value > 0 && this.muted) {
        this.$emit("toggleMute");
      }
    },
  },
};
</script>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: scaleY(0.8);
}
</style>
