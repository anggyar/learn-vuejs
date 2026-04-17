<!-- Script -->
<script setup>
import { ref } from 'vue'
const emoji = ref('😎')
</script>

<!-- Tempplate -->
<template>
  <header>
    <span>{{ emoji }}</span>
  </header>
</template>

<!-- Style -->
<style>
header span {
  font-size: 3rem;
}
</style>
