<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-gallery-key-123' // build variant 1
const html = ref('<b>Gallery</b>')
const category = ref('')
</script>

<template>
  <main>
    <h1>Gallery</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="category" placeholder="category" />
  </main>
</template>
