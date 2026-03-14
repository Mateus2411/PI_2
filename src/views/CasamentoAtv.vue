<script setup>
import HeaderApp from '@/components/HeaderApp.vue'
import FooterApp from '@/components/FooterApp.vue'
</script>

<template>
  <HeaderApp />
  <main>
    <section class="hero">
      <h1>JENNY & JASON</h1>
    </section>

    <section class="intro">
      <div class="intro-content">
        <p>
          PRAESENT DICTUM TORTOR NON MOLESTIE MATTIS. FUSCE BIBENDUM NEQUE MASSA, VITAE TINCIDUNT
          SEM RUTRUM EUIS. ALIQUAM EGET TURPIS ENIM. VIVERRA PROIN PLAM LOREM IPSUM DOLOR SIT AMET,
          CONSECTETUR ADIPISCING ELIT. PRAESENT PORTTITOR QUIS ENIM. VIVERRA PROIN PLAM LOREM IPSUM
          DOLOR SIT AMET, CONSECTETUR ADIPISCING ELIT.
        </p>
      </div>
    </section>

    <section class="cards-section">
      <div class="cards-grid">
        <div class="card card-1">
          <span>OUR STORY</span>
        </div>
        <div class="card card-2">
          <span>THE DETAILS</span>
        </div>
        <div class="card card-3">
          <span>RSVP</span>
        </div>
        <div class="card card-4">
          <span>REGISTRY</span>
        </div>
      </div>
    </section>

    <section class="registry">
      <h2>REGISTRY</h2>
      <p>
        VESTIBULUM ID DIAM LECTUS. FUSCE ALIQUET PORTTITOR SED DUIS TURPIS AT. VENENATIS DICTUS. ET
        MATTIS TURPIS. MOLDING VITAE PARTURIENT LAOREET. ORCI TURPIS NATOQUE FRINGILLA MAURIS SED
        PARTURIENT TURPIS CONSEQUAT TURPIS. MOLESTIE QUAM VITAE PORTTITOR ETIAM TURPIS NATOQUE
        FRINGILLA MAURIS SED PARTURIENT TURPIS.
      </p>
      <button class="registry-btn">GO TO REGISTRY</button>
    </section>
  </main>
  <FooterApp />
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

main {
  width: 100%;
}

/* Hero Section */
.hero {
  background-color: #f5f5f5;
  padding: 80px 20px;
  text-align: center;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(3rem, 8vw, 6rem);
  font-weight: 400;
  letter-spacing: 0.1em;
  color: #2c2c2c;
}

.intro {
  background:
    linear-gradient(rgba(64, 64, 64, 0.6), rgba(64, 64, 64, 0.6)),
    url('https://images.unsplash.com/photo-1490750967868-88aa4486c946?w=1200') center/cover;
  padding: 100px 20px;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 400px;
}

.intro-content {
  max-width: 800px;
  text-align: center;
}

.intro-content p {
  color: white;
  font-size: clamp(0.9rem, 2vw, 1.1rem);
  line-height: 1.8;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  font-weight: 300;
}

/* Cards Section */
.cards-section {
  background-color: white;
  padding: 60px 20px;
  display: flex;
  justify-content: center;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 2fr));
  gap: 20px;
  max-width: 1200px;
  width: 100%;
}

.card {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  background-size: cover;
  background-position: center;
  position: relative;
  cursor: pointer;
  transition: transform 0.3s ease;
  border-radius: 20px;
}

.card:hover {
  transform: scale(1.02);
}

.card span {
  color: white;
  font-size: clamp(1.2rem, 3vw, 1.8rem);
  font-weight: 400;
  letter-spacing: 0.15em;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  z-index: 1;
}

.card-1 {
  background:
    linear-gradient(rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.3)),
    url('https://images.unsplash.com/photo-1513885535751-8b9238bd345a?w=600') center/cover;
}

.card-2 {
  background:
    linear-gradient(rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.3)),
    url('https://images.unsplash.com/photo-1505236858219-8359eb29e329?w=600') center/cover;
}

.card-3 {
  background:
    linear-gradient(rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.3)),
    url('https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=600') center/cover;
}

.card-4 {
  background:
    linear-gradient(rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.3)),
    url('https://images.unsplash.com/photo-1522673607200-164d1b6ce486?w=600') center/cover;
}

.registry {
  background: linear-gradient(rgba(0, 0, 0, 0.54), rgba(0, 0, 0, 0.54)), url('/bah.png');
  color: white;
  padding: 80px 20px;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 30px;
}

.registry h2 {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 400;
  letter-spacing: 0.15em;
}

.registry p {
  max-width: 700px;
  font-size: clamp(0.85rem, 2vw, 1rem);
  line-height: 1.8;
  letter-spacing: 0.05em;
  font-weight: 300;
  font-size: clamp(1.3rem, 2vw, 1rem);
}

.registry-btn {
  background-color: white;
  color: #2c2c2c;
  border: none;
  border-radius: 50px;
  padding: 15px 40px;
  font-size: 1rem;
  letter-spacing: 0.1em;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
}

.registry-btn:hover {
  background-color: #f0f0f0;
  transform: translateY(-2px);
}

@media (max-width: 768px) {
  .cards-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .cards-grid {
    grid-template-columns: 1fr;
  }
}
</style>
