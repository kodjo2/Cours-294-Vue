<script setup>
import { computed } from "vue";
import { useRoute } from "vue-router";
import { recipes } from "../data/recipes.js";

const route = useRoute();
const recipe = computed(() =>
  recipes.find((item) => item.id === Number(route.params.id)),
);
</script>

<template>
  <main class="recipe-detail">
    <RouterLink class="back-link" to="/">← Toutes les recettes</RouterLink>

    <article v-if="recipe" class="detail-card">
      <div class="recipe-emoji" aria-hidden="true">{{ recipe.emoji }}</div>
      <div class="detail-content">
        <h1>{{ recipe.name }}</h1>
        <p class="description">{{ recipe.description }}</p>
        <div class="recipe-meta">
          <span>⏱ {{ recipe.time }} min</span>
          <span>👥 {{ recipe.servings }} portions</span>
          <span class="difficulty" :class="recipe.difficulty.toLowerCase()">
            {{ recipe.difficulty }}
          </span>
        </div>

        <section>
          <h2>Ingrédients</h2>
          <ul>
            <li v-for="ingredient in recipe.ingredients" :key="ingredient">
              {{ ingredient }}
            </li>
          </ul>
        </section>

        <section>
          <h2>Préparation</h2>
          <ol>
            <li v-for="step in recipe.preparation" :key="step">{{ step }}</li>
          </ol>
        </section>
      </div>
    </article>

    <section v-else class="not-found">
      <h1>Recette introuvable</h1>
      <RouterLink to="/">Retour à l'accueil</RouterLink>
    </section>
  </main>
</template>

<style scoped>
.recipe-detail {
  max-width: 900px;
  margin: 0 auto;
  padding: 30px 40px 50px;
}
.back-link {
  display: inline-block;
  margin-bottom: 20px;
  color: #173d35;
  font-weight: bold;
  text-decoration: none;
}
.detail-card {
  display: grid;
  grid-template-columns: 280px 1fr;
  overflow: hidden;
  background: white;
  border-radius: 12px;
  box-shadow: 0 3px 12px rgba(0, 0, 0, 0.08);
}
.recipe-emoji {
  min-height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #e8f1ec;
  font-size: 110px;
}
.detail-content {
  padding: 30px;
}
.detail-content h1 {
  color: #173d35;
  font-size: 32px;
}
.description {
  margin-top: 8px;
  color: #666;
}
.recipe-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 20px 0 30px;
}
.recipe-meta span {
  background: #f1f5f2;
  border-radius: 20px;
  padding: 7px 12px;
  font-size: 13px;
}
.recipe-meta .facile {
  background: #d9f5df;
  color: #23733b;
}
.recipe-meta .moyen {
  background: #fff0ce;
  color: #946000;
}
section {
  margin-top: 25px;
}
section h2 {
  color: #173d35;
  margin-bottom: 12px;
}
ul,
ol {
  padding-left: 22px;
  line-height: 1.8;
}
.not-found {
  text-align: center;
  padding: 60px 20px;
}
.not-found a {
  color: #173d35;
}
@media (max-width: 700px) {
  .recipe-detail {
    padding: 20px;
  }
  .detail-card {
    grid-template-columns: 1fr;
  }
  .recipe-emoji {
    min-height: 180px;
  }
}
</style>
