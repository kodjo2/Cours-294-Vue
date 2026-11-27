<script setup>
import RecipeList from "../components/RecipeList.vue";
import { recipes } from "../data/recipes.js";
</script>

<template>
  <main>
    <section class="hero">
      <h1>Bienvenue dans ma cuisine !</h1>
      <p>Découvrez des recettes simples et délicieuses.</p>
    </section>
    <RecipeList :recipes="recipes" />
  </main>
</template>

<style scoped>
.hero {
  background: #e8f1ec;
  padding: 50px 30px;
  text-align: center;
}
.hero h1 {
  color: #173d35;
  font-size: 32px;
}
.hero p {
  color: #526b60;
  margin-top: 8px;
}
</style>
