<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Tools we mention</h1>
    <p>Readers asked for hands-on tools mentioned in our coverage.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Use responsibly and read the terms.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
