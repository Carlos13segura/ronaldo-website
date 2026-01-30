<script setup>
import Navbar from '../components/Navbar.vue'
import Hero from '../components/Hero.vue'
import Biography from '../components/Biography.vue'
import Stats from '../components/Stats.vue'
import Gallery from '../components/Gallery.vue'
import Trophies from '../components/Trophies.vue'
import Career from '../components/Career.vue'
import Footer from '../components/Footer.vue'
</script>

<template>
  <div class="app-container">
    <Navbar />
    <main>
      <Hero />
      <Biography />
      <Stats />
      <Gallery />
      <Trophies />
      <Career />
    </main>
    <Footer />
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  background-color: var(--color-background);
}
</style>
