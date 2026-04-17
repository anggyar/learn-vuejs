<!-- Script -->
<script setup>
import { ref } from 'vue'
const year = ref('2026')
</script>

<!-- Template -->
<template>
  <footer>
    <p>&copy; {{ year }}</p>
  </footer>
</template>

<!-- Style -->
<style>
footer p {
  color: rgb(35, 35, 222);
  font-weight: bolder;
}
</style>
