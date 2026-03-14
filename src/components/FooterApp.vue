<template>
  <footer>
    <div>
      <h5>J&J</h5>
      <p>JUNE 23, 2025</p>
    </div>
  </footer>
</template>

<style scoped>
footer {
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #2c2c2c;
  padding: 3rem 1rem;
}

footer div {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

footer h5 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.5rem, 6vw, 4rem);
  color: white;
  font-weight: 400;
  letter-spacing: 0.1em;
}

footer p {
  font-family: 'Montserrat', sans-serif;
  font-size: clamp(0.85rem, 2vw, 1rem);
  color: white;
  font-weight: 300;
  letter-spacing: 0.15em;
}

@media (max-width: 480px) {
  footer {
    padding: 2rem 1rem;
  }
}
</style>
