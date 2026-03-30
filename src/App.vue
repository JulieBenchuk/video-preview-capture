<script setup lang="ts">

import { ref, useTemplateRef } from "vue";

const fileUrl = ref<string | null>(null)
const isVideoLoaded = ref(false)
const isPreviewLoaded = ref(false)
const videoPlayer = useTemplateRef<HTMLVideoElement>('player')
const previewCanvas = useTemplateRef<HTMLCanvasElement>('preview')

const makePreview = () => {
  const canvas = previewCanvas.value!
  const context = canvas.getContext('2d')!
  const videoPlayerEl = videoPlayer.value!
  canvas.width = videoPlayerEl.videoWidth
  canvas.height = videoPlayerEl.videoHeight
  context.drawImage(videoPlayerEl, 0, 0)
  isPreviewLoaded.value = true
}

const downloadPreview = async () => {
  const blob = await new Promise<Blob | null>((resolve) =>
    previewCanvas.value!.toBlob(resolve, 'image/png'),
  )

  if (!blob) {
    alert('Не удалось сохранить превью')
    return
  }

  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = 'preview.png'
  link.click()

  setTimeout(() => URL.revokeObjectURL(url), 1000)
}

const cleanUp = () => {
  isPreviewLoaded.value = false
  previewCanvas.value?.getContext('2d')?.clearRect(0, 0, previewCanvas.value?.width, previewCanvas.value?.height)
  if (fileUrl.value) {
    URL.revokeObjectURL(fileUrl.value)
    fileUrl.value = null
  }
}

window.addEventListener('beforeunload', cleanUp)

const selectVideoFile = (event: Event) => {
  isVideoLoaded.value = false
  const input = event.target as HTMLInputElement
  const file = input.files?.[0]
  if (!file) return

  fileUrl.value = URL.createObjectURL(file)
}

</script>

<template>
  <div class="wrap" role="application">
    <header>
      <h1>Генератор превью</h1>

      <div class="controls">
        <label class="file" title="Выберите видео файл" @change="selectVideoFile">
          <input type="file" accept="video/*" />
        </label>
        <button class="btn secondary" :disabled="!isVideoLoaded" @click="makePreview">Предпросмотр</button>
        <button class="btn" :disabled="!isPreviewLoaded" @click="downloadPreview">Скачать превью</button>
      </div>
    </header>

    <div class="grid">
      <section class="panel" aria-labelledby="playerLabel">
        <header><h2 id="playerLabel">Проигрыватель</h2></header>
        <div class="body">
          <video
              ref="player"
              controls
              playsinline
              :src="fileUrl ?? undefined"
              @canplay="isVideoLoaded = true">

          </video>
        </div>
      </section>

      <aside class="panel" aria-labelledby="previewLabel">
        <header><h2 id="previewLabel">Превью</h2></header>
        <div class="body">
          <canvas ref="preview"></canvas>
        </div>
      </aside>
    </div>
  </div>
</template>
