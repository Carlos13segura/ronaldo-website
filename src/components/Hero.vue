<script setup>
import { ref, onMounted } from 'vue'

const isVisible = ref(false)

onMounted(() => {
  setTimeout(() => {
    isVisible.value = true
  }, 100)
})
</script>

<template>
  <section id="hero" class="hero">
    <!-- Background -->
    <div class="hero-bg"></div>
    <div class="hero-orbs">
      <div class="hero-orb-1"></div>
      <div class="hero-orb-2"></div>
    </div>

    <!-- Content -->
    <div class="container hero-content">
      <div class="hero-grid">
        <!-- Text Content -->
        <div :class="['hero-text', { visible: isVisible }]">
          <p class="hero-label">
            La Leyenda del Fútbol
          </p>
          <h1 class="hero-title">
            CRISTIANO<br />
            <span class="hero-title-accent">RONALDO</span>
          </h1>
          <p class="hero-description">
            Cinco veces ganador del Balón de Oro. Máximo goleador de la historia del fútbol. 
            Una leyenda que trasciende generaciones y continúa rompiendo récords.
          </p>
          
          <div class="hero-buttons">
            <a href="#stats" class="btn btn-primary">
              Ver Estadísticas
              <svg width="16" height="16" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <a href="#career" class="btn btn-outline">
              Su Carrera
            </a>
          </div>
        </div>

        <!-- Stats Preview -->
        <div :class="['hero-stats', { visible: isVisible }]">
          <div class="hero-stats-grid">
            <div class="hero-stat-card">
              <p class="hero-stat-value">900+</p>
              <p class="hero-stat-label">Goles Oficiales</p>
            </div>
            <div class="hero-stat-card">
              <p class="hero-stat-value">5</p>
              <p class="hero-stat-label">Balones de Oro</p>
            </div>
            <div class="hero-stat-card">
              <p class="hero-stat-value">5</p>
              <p class="hero-stat-label">Champions League</p>
            </div>
            <div class="hero-stat-card">
              <p class="hero-stat-value">7</p>
              <p class="hero-stat-label">Ligas Ganadas</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <div class="hero-scroll">
      <svg width="24" height="24" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
      </svg>
    </div>
  </section>
</template>
