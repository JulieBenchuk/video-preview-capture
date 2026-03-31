<script setup lang="ts">

import {defineExpose, ref, useTemplateRef} from "vue";

defineProps<{
  src: string | undefined
}>()

const emit = defineEmits<{
 ( e: 'canplay'): void
}>()

const videoPlayer = useTemplateRef<HTMLVideoElement>('video')
const stats = ref<{resolution: null | string, duration: null | string}>({resolution: null, duration: null})

const updateStats = (e: Event) => {
  const video = e.target as HTMLVideoElement
  stats.value.duration = video.duration.toFixed(2)
  stats.value.resolution = `${video.videoWidth}x${video.videoHeight}`
  emit('canplay')
}

const makePreview = (canvas: HTMLCanvasElement) => {
  const videoEl = videoPlayer.value!
  const context = canvas.getContext('2d')
  canvas.width = videoEl.videoWidth
  canvas.height = videoEl.videoHeight

  context.drawImage(videoEl, 0, 0, canvas.width, canvas.height)
}

defineExpose({
    makePreview
  }
)

</script>

<template>
  <div class="player">
    <video :src ref="video" controls @canplay="updateStats"></video>
    <div class="stats" v-if="stats.resolution && stats.duration">
      Разрешение:
      Длительность:
    </div>
  </div>
</template>

<style scoped>
.player {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.player video {
  flex: 1;
}

.stats {
  margin-top: 10px;
}
</style>