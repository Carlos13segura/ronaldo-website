<script setup>
import { ref } from 'vue'

const clubs = [
  {
    name: 'Sporting CP',
    logo: '/logos/sporting.png',
    period: '2002 - 2003',
    description: 'Donde todo comenzó. El joven Cristiano dio sus primeros pasos profesionales en la academia del Sporting, mostrando un talento que llamó la atención de los grandes clubes europeos.',
    achievements: ['Debut profesional', 'Descubierto por Alex Ferguson'],
    stats: { games: 31, goals: 5, trophies: 0 }
  },
  {
    name: 'Manchester United',
    logo: '/logos/descarga.png',
    period: '2003 - 2009',
    description: 'Bajo la tutela de Sir Alex Ferguson, Cristiano se transformó de un joven talentoso en uno de los mejores jugadores del mundo, ganando su primer Balón de Oro.',
    achievements: ['3 Premier League', '1 Champions League', '1 Balón de Oro'],
    stats: { games: 292, goals: 118, trophies: 10 }
  },
  {
    name: 'Real Madrid',
    logo: '/logos/Real.png',
    period: '2009 - 2018',
    description: 'La era más gloriosa. Cristiano se convirtió en el máximo goleador de la historia del club y ganó cuatro Champions League, consolidándose como una leyenda del fútbol mundial.',
    achievements: ['4 Champions League', '2 La Liga', '4 Balones de Oro'],
    stats: { games: 438, goals: 450, trophies: 16 }
  },
  {
    name: 'Juventus',
    logo: '/logos/Juventus.png',
    period: '2018 - 2021',
    description: 'Un nuevo desafío en Italia. Cristiano conquistó el Calcio con su habitual efectividad, ganando dos títulos de Serie A consecutivos.',
    achievements: ['2 Serie A', '2 Supercoppa Italiana'],
    stats: { games: 134, goals: 101, trophies: 5 }
  },
  {
    name: 'Al-Nassr',
    logo: '/logos/Al-Nassr.png',
    period: '2023 - Presente',
    description: 'Una nueva aventura en Arabia Saudí. Cristiano continúa marcando goles y rompiendo récords, demostrando que la edad es solo un número.',
    achievements: ['Copa Árabe de Campeones', 'Embajador del fútbol saudí'],
    stats: { games: 90, goals: 85, trophies: 1 }
  },
]

const selectedClub = ref(0)
</script>

<template>
  <section id="career" class="section">
    <div class="container">
      <!-- Section Header -->
      <div class="section-header center">
        <p class="section-subtitle">Un viaje legendario</p>
        <h2 class="section-title">CARRERA</h2>
      </div>

      <!-- Club Selector -->
      <div class="career-selector">
        <button
          v-for="(club, index) in clubs"
          :key="club.name"
          @click="selectedClub = index"
          :class="['career-btn', { active: selectedClub === index }]"
        >
          <img :src="club.logo" :alt="club.name + ' logo'" class="career-btn-icon" />
          <span class="career-btn-text">{{ club.name }}</span>
        </button>
      </div>

      <!-- Club Details -->
      <div class="career-details">
        <!-- Info -->
        <div class="career-info">
          <div class="career-header">
            <img :src="clubs[selectedClub].logo" :alt="clubs[selectedClub].name + ' logo'" class="career-logo" />
            <div>
              <h3 class="career-club-name">{{ clubs[selectedClub].name }}</h3>
              <p class="career-period">{{ clubs[selectedClub].period }}</p>
            </div>
          </div>
          
          <p class="career-description">
            {{ clubs[selectedClub].description }}
          </p>

          <div>
            <h4 class="career-achievements-title">Logros Destacados</h4>
            <ul class="career-achievements-list">
              <li 
                v-for="achievement in clubs[selectedClub].achievements" 
                :key="achievement"
                class="career-achievement"
              >
                <svg class="career-achievement-icon" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
                {{ achievement }}
              </li>
            </ul>
          </div>
        </div>

        <!-- Stats -->
        <div class="career-stats-grid">
          <div class="career-stat">
            <p class="career-stat-value">{{ clubs[selectedClub].stats.games }}</p>
            <p class="career-stat-label">Partidos</p>
          </div>
          <div class="career-stat">
            <p class="career-stat-value highlight">{{ clubs[selectedClub].stats.goals }}</p>
            <p class="career-stat-label">Goles</p>
          </div>
          <div class="career-stat">
            <p class="career-stat-value">{{ clubs[selectedClub].stats.trophies }}</p>
            <p class="career-stat-label">Trofeos</p>
          </div>
          
          <!-- Goals per game ratio -->
          <div class="career-ratio">
            <div class="career-ratio-header">
              <p class="career-ratio-label">Media Goleadora</p>
              <p class="career-ratio-value">
                {{ (clubs[selectedClub].stats.goals / clubs[selectedClub].stats.games).toFixed(2) }}
              </p>
            </div>
            <div class="career-ratio-bar">
              <div 
                class="career-ratio-fill"
                :style="{ width: `${Math.min((clubs[selectedClub].stats.goals / clubs[selectedClub].stats.games) * 100, 100)}%` }"
              ></div>
            </div>
          </div>
        </div>
      </div>

      <!-- Portugal Section -->
      <div class="portugal-section">
        <div class="portugal-grid">
          <div>
            <div class="career-header">
              <img src="/logos/Portugal.png" alt="Portugal logo" class="career-logo" />
              <div>
                <h3 class="career-club-name">Selección de Portugal</h3>
                <p class="career-period">2003 - Presente | Capitán</p>
              </div>
            </div>
            <p class="career-description">
              Como capitán de Portugal, Cristiano llevó a su selección a la gloria en la Eurocopa 2016 y la 
              UEFA Nations League 2019, convirtiéndose en el máximo goleador de la historia de las 
              selecciones nacionales.
            </p>
            <ul class="career-achievements-list">
              <li class="career-achievement">
                <svg class="career-achievement-icon" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
                Eurocopa 2016 - Campeón
              </li>
              <li class="career-achievement">
                <svg class="career-achievement-icon" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
                UEFA Nations League 2019 - Campeón
              </li>
              <li class="career-achievement">
                <svg class="career-achievement-icon" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                </svg>
                135+ Goles con la selección
              </li>
            </ul>
          </div>
          <div class="portugal-stats-grid">
            <div class="portugal-stat">
              <p class="portugal-stat-value">210+</p>
              <p class="portugal-stat-label">Partidos</p>
            </div>
            <div class="portugal-stat">
              <p class="portugal-stat-value">135+</p>
              <p class="portugal-stat-label">Goles</p>
            </div>
            <div class="portugal-stat">
              <p class="portugal-stat-value">5</p>
              <p class="portugal-stat-label">Mundiales</p>
            </div>
            <div class="portugal-stat">
              <p class="portugal-stat-value">6</p>
              <p class="portugal-stat-label">Eurocopas</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
