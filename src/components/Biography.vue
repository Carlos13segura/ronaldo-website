<script setup>
const timeline = [
  { year: '1985', event: 'Nacimiento en Funchal, Madeira, Portugal' },
  { year: '2003', event: 'Debut profesional con el Sporting de Lisboa' },
  { year: '2003', event: 'Fichaje por el Manchester United' },
  { year: '2009', event: 'Traspaso récord al Real Madrid' },
  { year: '2018', event: 'Nuevo capítulo con la Juventus' },
  { year: '2021', event: 'Regreso al Manchester United' },
  { year: '2023', event: 'Nueva aventura en Al-Nassr' },
]
</script>

<template>
  <section id="biography" class="section biography">
    <div class="container">
      <!-- Section Header -->
      <div class="section-header">
        <p class="section-subtitle">Conoce a la leyenda</p>
        <h2 class="section-title">BIOGRAFÍA</h2>
      </div>

      <div class="biography-grid">
        <!-- Bio Text -->
        <div class="biography-text">
          <p class="biography-paragraph">
            <span class="biography-highlight">Cristiano Ronaldo dos Santos Aveiro</span> nació el 5 de febrero 
            de 1985 en Funchal, Madeira, Portugal. Desde temprana edad, mostró un talento excepcional para el fútbol, 
            lo que lo llevó a unirse a la academia del Sporting de Lisboa.
          </p>
          <p class="biography-paragraph">
            Su ascenso a la fama comenzó cuando Sir Alex Ferguson lo fichó para el Manchester United en 2003, 
            donde desarrolló sus habilidades y se convirtió en uno de los mejores jugadores del mundo, ganando 
            su primer Balón de Oro en 2008.
          </p>
          <p class="biography-paragraph">
            En 2009, el Real Madrid pagó un traspaso récord de 94 millones de euros, iniciando una era dorada 
            donde CR7 se consolidó como máximo goleador histórico del club y ganó cuatro Champions League.
          </p>
          <p class="biography-paragraph">
            Conocido por su increíble ética de trabajo, dedicación al entrenamiento y mentalidad ganadora, 
            Cristiano ha inspirado a millones de personas en todo el mundo, demostrando que con disciplina 
            y determinación, los sueños se hacen realidad.
          </p>

          <!-- Quick Facts -->
          <div class="biography-facts">
            <div class="biography-fact">
              <p class="biography-fact-label">Nombre Completo</p>
              <p class="biography-fact-value">Cristiano Ronaldo dos Santos Aveiro</p>
            </div>
            <div class="biography-fact">
              <p class="biography-fact-label">Fecha de Nacimiento</p>
              <p class="biography-fact-value">5 de Febrero, 1985</p>
            </div>
            <div class="biography-fact">
              <p class="biography-fact-label">Lugar de Nacimiento</p>
              <p class="biography-fact-value">Funchal, Madeira</p>
            </div>
            <div class="biography-fact">
              <p class="biography-fact-label">Posición</p>
              <p class="biography-fact-value">Delantero</p>
            </div>
          </div>
        </div>

        <!-- Timeline -->
        <div>
          <h3 class="timeline-title">Momentos Clave</h3>
          <div class="timeline">
            <div 
              v-for="(item, index) in timeline" 
              :key="index"
              class="timeline-item"
            >
              <div class="timeline-marker">
                <div class="timeline-dot"></div>
                <div v-if="index < timeline.length - 1" class="timeline-line"></div>
              </div>
              <div class="timeline-content">
                <p class="timeline-year">{{ item.year }}</p>
                <p class="timeline-event">{{ item.event }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
