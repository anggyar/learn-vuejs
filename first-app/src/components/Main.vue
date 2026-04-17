<!-- Script -->
<script setup>
import { ref } from 'vue'
const name = ref('Anggyar')
</script>

<!-- Template -->
<template>
  <main>
    <h1>Hello, {{ name }}</h1>
    <p>I'm about to learn <a href="https://vuejs.org">Vue.js</a></p>
  </main>
</template>

<!-- Style -->
<style>
main h1 {
  font-weight: bold;
}

main p a {
  color: #42b983;
}
</style>
