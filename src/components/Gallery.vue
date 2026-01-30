<script setup>
import { ref } from 'vue'

const images = [
  { id: 1, src: '/gallery/cr7-celebration.jpg', caption: 'Celebración icónica', featured: true },
  { id: 2, src: '/gallery/cr7-champions.webp', caption: 'Champions League Glory' },
  { id: 3, src: '/gallery/cr7-portugal.webp', caption: 'Capitán de Portugal' },
  { id: 4, src: '/gallery/cr7-training.webp', caption: 'Entrenamiento intenso' },
  { id: 5, src: '/gallery/cr7-goal.jpg', caption: 'Gol espectacular' },
  { id: 6, src: '/gallery/cr7-trophy.jpeg', caption: 'Balón de Oro', featured: true },
]

const selectedImage = ref(null)
const showLightbox = ref(false)

const openLightbox = (image) => {
  selectedImage.value = image
  showLightbox.value = true
  document.body.style.overflow = 'hidden'
}

const closeLightbox = () => {
  showLightbox.value = false
  selectedImage.value = null
  document.body.style.overflow = ''
}

const navigateImage = (direction) => {
  const currentIndex = images.findIndex(img => img.id === selectedImage.value.id)
  let newIndex = currentIndex + direction
  
  if (newIndex < 0) newIndex = images.length - 1
  if (newIndex >= images.length) newIndex = 0
  
  selectedImage.value = images[newIndex]
}

const handleKeydown = (e) => {
  if (!showLightbox.value) return
  
  if (e.key === 'Escape') closeLightbox()
  if (e.key === 'ArrowLeft') navigateImage(-1)
  if (e.key === 'ArrowRight') navigateImage(1)
}
</script>

<template>
  <section id="gallery" class="section gallery" @keydown="handleKeydown" tabindex="0">
    <div class="container">
      <!-- Section Header -->
      <div class="section-header center">
        <p class="section-subtitle">Momentos memorables</p>
        <h2 class="section-title">GALERÍA</h2>
      </div>

      <!-- Gallery Grid -->
      <div class="gallery-grid">
        <div 
          v-for="image in images" 
          :key="image.id"
          :class="['gallery-item', { 'gallery-item-featured': image.featured }]"
          @click="openLightbox(image)"
        >
          <img 
            :src="image.src" 
            :alt="image.caption"
            class="gallery-image"
            loading="lazy"
          />
          <div class="gallery-overlay">
            <p class="gallery-caption">{{ image.caption }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Lightbox -->
    <Teleport to="body">
      <div v-if="showLightbox" class="lightbox" @click.self="closeLightbox">
        <button class="lightbox-close" @click="closeLightbox" aria-label="Cerrar">
          <svg width="24" height="24" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
        
        <button class="lightbox-nav lightbox-prev" @click="navigateImage(-1)" aria-label="Anterior">
          <svg width="24" height="24" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        
        <div class="lightbox-content">
          <img 
            :src="selectedImage?.src" 
            :alt="selectedImage?.caption"
            class="lightbox-image"
          />
          <div class="lightbox-caption">{{ selectedImage?.caption }}</div>
        </div>
        
        <button class="lightbox-nav lightbox-next" @click="navigateImage(1)" aria-label="Siguiente">
          <svg width="24" height="24" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
          </svg>
        </button>
      </div>
    </Teleport>
  </section>
</template>

<style scoped>
.gallery-item-featured {
  grid-column: span 2;
  grid-row: span 2;
}

@media (max-width: 768px) {
  .gallery-item-featured {
    grid-column: span 1;
    grid-row: span 1;
  }
}
</style>
