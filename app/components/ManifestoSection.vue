<template>
  <section id="manifesto" class="placeholder-section">
    <div class="container">
      <span class="eyebrow">Manifesto</span>
      <h2 class="section-heading">Our <br/> <span class="serif-italic">Ethos</span></h2>
    </div>
  </section>
</template>

<script setup lang="ts">
// Placeholder component for Manifesto
</script>

<style scoped>
.placeholder-section {
  min-height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  background-color: var(--color-background);
  color: var(--color-foreground);
  border-top: 1px solid rgba(0,0,0,0.05);
  position: relative;
  z-index: 2;
}
.eyebrow {
  font-family: var(--font-sans);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.25em;
  opacity: 0.5;
  display: block;
  margin-bottom: 2rem;
}
.section-heading {
  font-family: var(--font-serif);
  font-size: clamp(3rem, 7vw, 6rem);
  line-height: 1;
  letter-spacing: -0.02em;
}
.serif-italic {
  font-family: var(--font-serif);
  font-style: italic;
  color: var(--color-accent);
}
</style>
