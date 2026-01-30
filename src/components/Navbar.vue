<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const navLinks = [
  { name: 'Inicio', href: '#hero' },
  { name: 'Biografía', href: '#biography' },
  { name: 'Estadísticas', href: '#stats' },
  { name: 'Galería', href: '#gallery' },
  { name: 'Trofeos', href: '#trophies' },
  { name: 'Carrera', href: '#career' },
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const scrollToSection = (href) => {
  isMobileMenuOpen.value = false
  const element = document.querySelector(href)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <nav :class="['navbar', isScrolled ? 'navbar-solid' : 'navbar-transparent']">
    <div class="container navbar-container">
      <a href="#hero" class="navbar-logo" @click.prevent="scrollToSection('#hero')">
        CR7
      </a>

      <!-- Desktop Navigation -->
      <div class="navbar-nav">
        <a 
          v-for="link in navLinks" 
          :key="link.name"
          :href="link.href"
          @click.prevent="scrollToSection(link.href)"
          class="navbar-link"
        >
          {{ link.name }}
        </a>
      </div>

      <!-- Mobile Menu Button -->
      <button 
        @click="isMobileMenuOpen = !isMobileMenuOpen"
        class="navbar-menu-btn"
        aria-label="Toggle menu"
      >
        <svg v-if="!isMobileMenuOpen" width="24" height="24" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg v-else width="24" height="24" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile Navigation -->
    <div v-if="isMobileMenuOpen" class="navbar-mobile">
      <a 
        v-for="link in navLinks" 
        :key="link.name"
        :href="link.href"
        @click.prevent="scrollToSection(link.href)"
        class="navbar-mobile-link"
      >
        {{ link.name }}
      </a>
    </div>
  </nav>
</template>
