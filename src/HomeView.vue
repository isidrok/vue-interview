<template>
  <div class="home-view">
    <header>
      <h1>Pokemon Explorer</h1>
      <p>Explore and discover Pokemon!</p>
    </header>

    <!-- TODO: Implement Pokemon grid here -->
    <!-- 
      Requirements:
      - Fetch Pokemon from PokeAPI
      - Display them in a grid of cards
      - Show Pokemon image, name, and types
    -->
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
.home-view {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px;
}

header {
  text-align: center;
  margin-bottom: 32px;
}

h1 {
  font-size: 36px;
  color: #333;
  margin: 0 0 8px 0;
}

header p {
  color: #666;
  font-size: 16px;
  margin: 0;
}
</style>
