<template>
  <footer ref="containerRef" class="howa-footer">

    <!-- SVG Organic Wave Background -->
    <div class="footer-svg-wrap">
      <svg viewBox="0 0 1000 1000" preserveAspectRatio="none" class="footer-svg">
        <path
          ref="pathRef"
          d="M 0 300 Q 250 0 500 300 T 1000 300 L 1000 1000 L 0 1000 Z"
        />
      </svg>
    </div>

    <!-- Content -->
    <div class="footer-content">

      <div class="footer-grid">
        <!-- CTA Column -->
        <div class="footer-cta-col">
          <h3 class="footer-cta-heading">Begin the Dialogue.</h3>
          <p class="footer-cta-body">
            Connect with our spatial architects to explore the integration of
            intelligent systems into your sanctuary.
          </p>
          <button data-cursor="CLICK" class="footer-cta-btn">
            Schedule Consultation
          </button>
        </div>

        <!-- Info Columns -->
        <div class="footer-info-cols">
          <div class="footer-info-col">
            <span class="footer-info-heading">Location</span>
            <p>1240 Organic Way</p>
            <p>Los Angeles, CA</p>
          </div>
          <div class="footer-info-col">
            <span class="footer-info-heading">Social</span>
            <a href="#" class="footer-link">Instagram</a>
            <a href="#" class="footer-link">Pinterest</a>
            <a href="#" class="footer-link">Twitter</a>
          </div>
        </div>
      </div>

      <!-- Big Typographic Logo -->
      <div ref="textRef" class="footer-logo-row">
        <span v-for="(char, i) in ['H','O','W','A','.']" :key="i" class="footer-logo-char">
          {{ char }}
        </span>
      </div>

      <!-- Bottom Bar -->
      <div class="footer-bar">
        <span>&copy; {{ year }} HOWA Architecture</span>
        <div class="footer-bar-links">
          <a href="#" class="footer-bar-link">Privacy</a>
          <a href="#" class="footer-bar-link">Terms</a>
        </div>
      </div>

    </div>

  </footer>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const containerRef = ref<HTMLElement | null>(null)
const pathRef      = ref<SVGPathElement | null>(null)
const textRef      = ref<HTMLDivElement | null>(null)

const year = computed(() => new Date().getFullYear())

onMounted(() => {
  const ctx = gsap.context(() => {

    // 1. SVG wave flattens on scroll
    gsap.to(pathRef.value, {
      attr: { d: 'M 0 100 Q 250 100 500 100 T 1000 100 L 1000 1000 L 0 1000 Z' },
      ease: 'none',
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top bottom',
        end: 'top 20%',
        scrub: 1,
      },
    })

    // 2. Blooming text reveal
    gsap.fromTo(
      Array.from(textRef.value?.children || []),
      { y: 150, opacity: 0, rotateZ: 10, scale: 0.8 },
      {
        y: 0, opacity: 1, rotateZ: 0, scale: 1,
        stagger: 0.1, duration: 1.5, ease: 'power4.out',
        scrollTrigger: {
          trigger: containerRef.value,
          start: 'top 60%',
        },
      }
    )

  }, containerRef.value!)

  return () => ctx.revert()
})
</script>

<style scoped>
.howa-footer {
  position: relative;
  padding-top: 16rem;
  padding-bottom: 3rem;
  overflow: hidden;
  background-color: var(--color-background);
}

/* SVG wave */
.footer-svg-wrap {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}
.footer-svg {
  width: 100%;
  height: 100%;
  fill: var(--color-foreground);
}

/* Content */
.footer-content {
  position: relative;
  z-index: 10;
  padding: 0 1.5rem;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  color: var(--color-background);
}
@media (min-width: 1024px) {
  .footer-content { padding: 0 3rem; }
}

/* Grid */
.footer-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 3rem;
  margin-bottom: 8rem;
  align-items: end;
}
@media (min-width: 768px) {
  .footer-grid {
    grid-template-columns: 5fr 7fr;
    gap: 0;
  }
}

/* CTA col */
.footer-cta-col {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.footer-cta-heading {
  font-family: var(--font-serif);
  font-size: clamp(1.8rem, 3vw, 3rem);
  font-style: italic;
  font-weight: 300;
}

.footer-cta-body {
  font-family: var(--font-sans);
  font-size: 0.8rem;
  color: rgba(244,239,230,0.7);
  max-width: 22rem;
}

.footer-cta-btn {
  align-self: flex-start;
  border: none;
  border-bottom: 1px solid rgba(244,239,230,0.8);
  background: transparent;
  color: rgba(244,239,230,0.8);
  font-family: var(--font-sans);
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  padding-bottom: 4px;
  cursor: none;
  transition: color 0.3s ease, border-color 0.3s ease;
}
.footer-cta-btn:hover {
  color: var(--color-accent);
  border-color: var(--color-accent);
}

/* Info cols */
.footer-info-cols {
  display: flex;
  justify-content: flex-end;
  gap: 4rem;
}

.footer-info-col {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  font-family: var(--font-sans);
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: rgba(244,239,230,0.6);
}

.footer-info-heading {
  color: var(--color-accent);
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.footer-link {
  color: inherit;
  text-decoration: none;
  transition: color 0.3s ease;
}
.footer-link:hover { color: rgba(244,239,230,1); }

/* Big logo */
.footer-logo-row {
  width: 100%;
  display: flex;
  justify-content: center;
  border-top: 1px solid rgba(244,239,230,0.2);
  padding-top: 2rem;
  padding-bottom: 1rem;
  overflow: hidden;
}

.footer-logo-char {
  display: block;
  font-family: var(--font-serif);
  font-size: clamp(12vw, 18vw, 18vw);
  line-height: 0.8;
  letter-spacing: -0.04em;
  color: var(--color-background);
  font-weight: 300;
  will-change: transform, opacity;
}

/* Bottom bar */
.footer-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 3rem;
  font-family: var(--font-sans);
  font-size: 0.6rem;
  color: rgba(244,239,230,0.4);
  text-transform: uppercase;
  letter-spacing: 0.2em;
}

.footer-bar-links { display: flex; gap: 2rem; }
.footer-bar-link {
  color: inherit;
  text-decoration: none;
  transition: color 0.3s ease;
}
.footer-bar-link:hover { color: rgba(244,239,230,1); }
</style>
