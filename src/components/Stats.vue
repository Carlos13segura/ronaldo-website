<script setup>
import { ref, onMounted } from 'vue'

const stats = [
  { label: 'Goles Oficiales', value: 900, suffix: '+' },
  { label: 'Partidos Jugados', value: 1200, suffix: '+' },
  { label: 'Asistencias', value: 230, suffix: '+' },
  { label: 'Hat-tricks', value: 65, suffix: '' },
  { label: 'Goles con Portugal', value: 135, suffix: '+' },
  { label: 'Goles en Champions', value: 140, suffix: '+' },
]

const clubStats = [
  { club: 'Sporting CP', years: '2002-03', games: 31, goals: 5, color: '#16a34a' },
  { club: 'Manchester United', years: '2003-09, 2021-22', games: 346, goals: 145, color: '#dc2626' },
  { club: 'Real Madrid', years: '2009-2018', games: 438, goals: 450, color: '#ffffff' },
  { club: 'Juventus', years: '2018-2021', games: 134, goals: 101, color: '#ffffff' },
  { club: 'Al-Nassr', years: '2023-', games: 90, goals: 85, color: '#eab308' },
]

const animatedStats = ref(stats.map(() => 0))
const hasAnimated = ref(false)

const animateNumbers = () => {
  if (hasAnimated.value) return
  hasAnimated.value = true
  
  stats.forEach((stat, index) => {
    const duration = 2000
    const steps = 60
    const increment = stat.value / steps
    let current = 0
    
    const timer = setInterval(() => {
      current += increment
      if (current >= stat.value) {
        animatedStats.value[index] = stat.value
        clearInterval(timer)
      } else {
        animatedStats.value[index] = Math.floor(current)
      }
    }, duration / steps)
  })
}

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          animateNumbers()
        }
      })
    },
    { threshold: 0.3 }
  )
  
  const section = document.getElementById('stats')
  if (section) observer.observe(section)
})
</script>

<template>
  <section id="stats" class="section">
    <div class="container">
      <!-- Section Header -->
      <div class="section-header center">
        <p class="section-subtitle">Números que hablan</p>
        <h2 class="section-title">ESTADÍSTICAS</h2>
      </div>

      <!-- Main Stats Grid -->
      <div class="stats-grid">
        <div 
          v-for="(stat, index) in stats" 
          :key="stat.label"
          class="stat-card"
        >
          <p class="stat-value">
            {{ animatedStats[index] }}{{ stat.suffix }}
          </p>
          <p class="stat-label">{{ stat.label }}</p>
        </div>
      </div>

      <!-- Club Stats -->
      <h3 class="stats-table-title">
        Estadísticas por Club
      </h3>

      <div class="stats-table-wrapper">
        <table class="stats-table">
          <thead>
            <tr>
              <th>Club</th>
              <th>Temporadas</th>
              <th>Partidos</th>
              <th>Goles</th>
              <th>Media</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="club in clubStats" :key="club.club">
              <td>
                <div class="club-cell">
                  <div class="club-indicator" :style="{ backgroundColor: club.color }"></div>
                  <span class="club-name">{{ club.club }}</span>
                </div>
              </td>
              <td class="club-years">{{ club.years }}</td>
              <td class="stat-games">{{ club.games }}</td>
              <td class="stat-goals">{{ club.goals }}</td>
              <td class="stat-average">{{ (club.goals / club.games).toFixed(2) }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>
</template>
