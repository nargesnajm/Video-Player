<template>
  <div
    class="flex justify-center items-center h-screen bg-gray-800"
    :class="{ 'items-start justify-end p-4': isPiP }"
  >
    <div
      class="bg-gray-800 rounded-2xl shadow-xl overflow-hidden transition-all duration-300 flex flex-col"
      :class="{
        'fixed bottom-4 right-4 z-[999] w-[360px] h-[202px]overflow-visible': isPiP,
  'w-[720px] ': !isPiP,
}"
    >
      <!-- Video Container -->
      <div class="relative w-full flex-grow bg-black">
        <video
          ref="video"
          class="w-full h-full object-cover"
          :poster="poster"
          @timeupdate="updateProgress"
          @loadedmetadata="setDuration"
          @dblclick="togglePlay"
        >
          <source src="/template2.mp4" type="video/mp4" />
        </video>
      </div>

      <!-- Controls (always visible, even in PiP) -->
      <div class="w-full bg-gray-900">
        <PlayerControls
          :isPlaying="isPlaying"
          :currentTime="currentTime"
          :duration="duration"
          :progress="progress"
          :volume="volume"
          :muted="muted"
          :playbackRate="playbackRate"
          :isPiP="isPiP"
          @togglePlay="togglePlay"
          @seek="seek"
          @toggleMute="toggleMute"
          @changeVolume="changeVolume"
          @toggleFullscreen="toggleFullscreen"
          @togglePiP="togglePiP"
          @changeRate="changeRate"
        />
      </div>
    </div>
  </div>
</template>

<script>
import PlayerControls from './components/PlayerControls.vue'

export default {
  components: {
    PlayerControls,
  },
  data() {
    return {
      isPlaying: false,
      currentTime: 0,
      duration: 0,
      progress: 0,
      volume: 1,
      muted: false,
      playbackRate: 1,
      isPiP: false,
      poster: '/temp3.webp',
    }
  },
  methods: {
    togglePlay() {
      const video = this.$refs.video
      this.isPlaying ? video.pause() : video.play()
      this.isPlaying = !this.isPlaying
    },
    updateProgress() {
      const video = this.$refs.video
      this.currentTime = video.currentTime
      this.progress = (video.currentTime / video.duration) * 100
    },
    setDuration() {
      this.duration = this.$refs.video.duration
    },
    seek(time) {
      this.$refs.video.currentTime = time
    },
    toggleMute() {
      const video = this.$refs.video
      video.muted = !video.muted
      this.muted = video.muted
    },
    changeVolume(value) {
      const video = this.$refs.video
      video.volume = value
      this.volume = value
    },
    toggleFullscreen() {
      const video = this.$refs.video
      if (document.fullscreenElement) {
        document.exitFullscreen()
      } else {
        video.requestFullscreen()
      }
    },
    togglePiP() {
      const video = this.$refs.video
      if (!this.isPiP) {
        this.isPiP = true
      } else {
        this.isPiP = false
      }
    },
    changeRate(rate) {
      const video = this.$refs.video
      video.playbackRate = rate
      this.playbackRate = rate
    },
  },
}
</script>