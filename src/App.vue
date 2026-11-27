<script setup>
import AppHeader from "./components/AppHeader.vue";
</script>

<template>
  <div class="app">
    <AppHeader />
    <RouterView />
    <footer>
      <p>© 2026 CookBook - Projet Vue.js CFC</p>
    </footer>
  </div>
</template>
<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
footer {
  background: #173d35;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 40px;
  font-size: 13px;
}
</style>
