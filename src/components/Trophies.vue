<script setup>
const trophies = [
  { 
    name: 'Balón de Oro', 
    count: 5, 
    years: '2008, 2013, 2014, 2016, 2017',
    icon: '⚽'
  },
  { 
    name: 'Champions League', 
    count: 5, 
    years: '2008, 2014, 2016, 2017, 2018',
    icon: '🏆'
  },
  { 
    name: 'Euro / Copa América', 
    count: 2, 
    years: 'Euro 2016, Nations League 2019',
    icon: '🏅'
  },
  { 
    name: 'Ligas Nacionales', 
    count: 7, 
    years: '3 Premier, 2 La Liga, 2 Serie A',
    icon: '🥇'
  },
  { 
    name: 'FIFA Best Player', 
    count: 2, 
    years: '2016, 2017',
    icon: '⭐'
  },
  { 
    name: 'Bota de Oro', 
    count: 4, 
    years: '2008, 2011, 2014, 2015',
    icon: '👟'
  },
]

const records = [
  'Máximo goleador de la historia del fútbol',
  'Máximo goleador de la historia de la Champions League',
  'Máximo goleador de la historia del Real Madrid',
  'Máximo goleador de la historia de la selección portuguesa',
  'Máximo goleador de la historia de las selecciones nacionales',
  'Único jugador en ganar ligas en Inglaterra, España e Italia',
  'Único jugador en marcar en 5 Mundiales diferentes',
  'Máximo goleador de la historia de la Eurocopa',
]
</script>

<template>
  <section id="trophies" class="section trophies">
    <div class="container">
      <!-- Section Header -->
      <div class="section-header">
        <p class="section-subtitle">Palmarés legendario</p>
        <h2 class="section-title">TROFEOS</h2>
      </div>

      <!-- Trophies Grid -->
      <div class="trophies-grid">
        <div 
          v-for="trophy in trophies" 
          :key="trophy.name"
          class="trophy-card"
        >
          <div class="trophy-icon">{{ trophy.icon }}</div>
          <p class="trophy-count">{{ trophy.count }}</p>
          <h3 class="trophy-name">{{ trophy.name }}</h3>
          <p class="trophy-years">{{ trophy.years }}</p>
        </div>
      </div>

      <!-- Records Section -->
      <div class="records-container">
        <h3 class="records-title">
          Récords Históricos
        </h3>
        <div class="records-grid">
          <div 
            v-for="(record, index) in records" 
            :key="index"
            class="record-item"
          >
            <div class="record-number">
              {{ index + 1 }}
            </div>
            <p class="record-text">{{ record }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
