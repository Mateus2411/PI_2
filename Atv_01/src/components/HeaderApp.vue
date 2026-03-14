<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}

const closeMenu = () => {
  menuOpen.value = false
}
</script>

<template>
  <header>
    <div class="logo">J&J <span class="data">June, 23rd, 2025</span></div>

    <!-- Hamburger Button -->
    <button class="hamburger" @click="toggleMenu" :class="{ active: menuOpen }">
      <span></span>
      <span></span>
      <span></span>
    </button>

    <!-- Navigation -->
    <nav class="nav" :class="{ open: menuOpen }">
      <a href="#" @click="closeMenu">HOME</a>
      <a href="#" @click="closeMenu">OUR HISTORY</a>
      <a href="#" @click="closeMenu">DETAILS</a>
      <a href="#" @click="closeMenu">RSVP</a>
    </nav>
  </header>
</template>

<style scoped>
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  background-color: white;
  position: relative;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 1.8rem;
  font-weight: 500;
  z-index: 1001;
}

.logo .data {
  font-size: 0.9rem;
  font-weight: 300;
}

/* Hamburger Menu */
.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 5px;
  z-index: 1001;
}

.hamburger span {
  width: 25px;
  height: 3px;
  background-color: #2c2c2c;
  transition: all 0.3s ease;
  border-radius: 2px;
}

.hamburger.active span:nth-child(1) {
  transform: rotate(45deg) translate(8px, 8px);
}

.hamburger.active span:nth-child(2) {
  opacity: 0;
}

.hamburger.active span:nth-child(3) {
  transform: rotate(-45deg) translate(7px, -7px);
}

/* Navigation */
.nav {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav a {
  text-decoration: none;
  color: #2c2c2c;
  font-size: 0.95rem;
  letter-spacing: 0.05em;
  transition: color 0.3s ease;
  position: relative;
}

.nav a::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 0;
  height: 1px;
  background-color: #2c2c2c;
  transition: width 0.3s ease;
}

.nav a:hover::after {
  width: 100%;
}

.nav a:hover {
  color: #666;
}

/* Mobile Styles */
@media (max-width: 768px) {
  header {
    padding: 1rem 1.5rem;
  }

  .logo {
    font-size: 1.5rem;
  }

  .logo .data {
    font-size: 0.75rem;
  }

  .hamburger {
    display: flex;
  }

  .nav {
    position: fixed;
    top: 0;
    right: -100%;
    width: 70%;
    max-width: 300px;
    height: 100vh;
    background-color: white;
    flex-direction: column;
    justify-content: center;
    gap: 2.5rem;
    padding: 2rem;
    box-shadow: -5px 0 15px rgba(0, 0, 0, 0.1);
    transition: right 0.3s ease;
    z-index: 1000;
  }

  .nav.open {
    right: 0;
  }

  .nav a {
    font-size: 1.2rem;
    width: 100%;
    text-align: center;
  }

  .nav a::after {
    left: 50%;
    transform: translateX(-50%);
  }
}

@media (max-width: 480px) {
  .logo {
    font-size: 1.2rem;
    flex-direction: column;
    gap: 0.2rem;
  }

  .logo .data {
    font-size: 0.65rem;
  }
}
</style>
