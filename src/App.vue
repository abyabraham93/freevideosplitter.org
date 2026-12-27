<script setup>
import VideoUploader from './components/VideoUploader.vue'
</script>

<template>
  <header>
    <div class="brand">
      <svg viewBox="0 0 32 32" fill="none" stroke="white" stroke-width="2.1">
        <circle cx="9" cy="9" r="3.4" />
        <circle cx="9" cy="23" r="3.4" />
        <path d="M12 11 25 24M12 21 25 8" stroke-linecap="round" />
      </svg>
      FreeVideoSplitter<span>.org</span>
    </div>
    <small>
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <rect x="5" y="10" width="14" height="11" rx="3" />
        <path d="M8 10V7a4 4 0 1 1 8 0v3M12 14v3" />
      </svg>
      Runs on your device
    </small>
  </header>
  <main><VideoUploader /></main>
  <footer>
    <span>Free forever · No ads · No watermark</span>
    <a href="https://github.com/abyabraham93/freevideosplitter.org" target="_blank" rel="noopener"
      >Source on GitHub ↗</a
    >
  </footer>
</template>
