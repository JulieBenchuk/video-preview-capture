<script setup lang="ts"></script>

<template>
  <div class="wrap" role="application">
    <header>
      <h1>Генератор превью</h1>

      <div class="controls">
        <label class="file" title="Выберите видео файл">
          <input type="file" accept="video/*" />
        </label>
        <button class="btn secondary" disabled>Предпросмотр</button>
        <button class="btn" disabled>Скачать превью</button>
      </div>
    </header>

    <div class="grid">
      <section class="panel" aria-labelledby="playerLabel">
        <header><h2 id="playerLabel">Проигрыватель</h2></header>
        <div class="body">
          <video controls playsinline></video>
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
