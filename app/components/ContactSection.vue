<template>
  <footer id="contact" ref="containerRef" class="contact-footer">
    <!-- SVG Organic Wave Transition -->
    <div class="footer-svg-wrap">
      <svg viewBox="0 0 1000 300" preserveAspectRatio="none" class="footer-svg">
        <path
          ref="pathRef"
          d="M 0 300 Q 250 300 500 300 T 1000 300 L 1000 300 L 0 300 Z"
          fill="#0d0d0d"
        />
      </svg>
    </div>

    <div class="footer-container">
      
      <!-- Part 1: High Impact Heading -->
      <div class="footer-top">
        <h2 class="footer-heading" ref="headingRef">
          <span class="line">Let's build the</span>
          <span class="line italic-accent">future together.</span>
        </h2>
        <div class="footer-cta-wrap">
          <a href="mailto:hello@howa.ai" class="footer-email-cta" data-cursor="CLICK">
            hello@howa.ai
            <div class="cta-arrow">
              <svg viewBox="0 0 24 24" fill="none"><path d="M7 17L17 7M17 7H7M17 7V17" stroke="currentColor" stroke-width="2"/></svg>
            </div>
          </a>
        </div>
      </div>

      <!-- Part 2: Detailed Information Grid -->
      <div class="footer-grid" ref="gridRef">
        <!-- Brand / About -->
        <div class="footer-col brand-col">
          <div class="footer-logo">Howa.</div>
          <p class="brand-desc">
            Architecting intelligent environments where technology and humanity coexist in perfect equilibrium.
          </p>
        </div>

        <!-- Directory -->
        <div class="footer-col">
          <span class="footer-label">Navigation</span>
          <ul class="footer-links">
            <li><a href="#hero" class="f-link">Home</a></li>
            <li><a href="#philosophy" class="f-link">Philosophy</a></li>
            <li><a href="#showcase" class="f-link">Selected Works</a></li>
            <li><a href="#intelligence" class="f-link">Intelligence</a></li>
          </ul>
        </div>

        <!-- Social -->
        <div class="footer-col">
          <span class="footer-label">Socials</span>
          <ul class="footer-links">
            <li><a href="#" class="f-link">Instagram</a></li>
            <li><a href="#" class="f-link">LinkedIn</a></li>
            <li><a href="#" class="f-link">Pinterest</a></li>
            <li><a href="#" class="f-link">X / Twitter</a></li>
          </ul>
        </div>

        <!-- Offices -->
        <div class="footer-col">
          <span class="footer-label">Our Studios</span>
          <div class="office-list">
            <div class="office">
              <span class="office-city">Los Angeles</span>
              <span class="office-addr">9240 Sunset Blvd, CA</span>
            </div>
            <div class="office">
              <span class="office-city">Zurich</span>
              <span class="office-addr">Bahnhofstrasse 12, CH</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Part 3: Massive Branding Footer -->
      <div class="footer-bottom-branding">
        <h1 class="massive-logo" ref="massiveLogoRef">HOWA</h1>
      </div>

      <!-- Part 4: Legal & Credit -->
      <div class="footer-legal">
        <div class="legal-left">
          <span>&copy; 2024 HOWA ARCHITECTURAL INTELLIGENCE. ALL RIGHTS RESERVED.</span>
        </div>
        <div class="legal-right">
          <button @click="scrollToTop" class="back-to-top" data-cursor="CLICK">BACK TO TOP</button>
        </div>
      </div>

    </div>
  </footer>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const containerRef = ref<HTMLElement | null>(null)
const pathRef = ref<SVGPathElement | null>(null)
const headingRef = ref<HTMLElement | null>(null)
const gridRef = ref<HTMLElement | null>(null)
const massiveLogoRef = ref<HTMLElement | null>(null)

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(() => {
  const ctx = gsap.context(() => {
    
    // 1. Wave Animation (Rises and flattens)
    gsap.fromTo(pathRef.value, 
      { attr: { d: 'M 0 300 Q 250 0 500 300 T 1000 300 L 1000 300 L 0 300 Z' } },
      {
        attr: { d: 'M 0 0 Q 250 0 500 0 T 1000 0 L 1000 300 L 0 300 Z' },
        ease: 'none',
        scrollTrigger: {
          trigger: containerRef.value,
          start: 'top bottom',
          end: 'top top',
          scrub: 1,
        }
      }
    )

    // 2. Content Animations
    gsap.set('.line', { y: 100, opacity: 0 })
    gsap.set('.footer-col', { opacity: 0, y: 30 })
    gsap.set(massiveLogoRef.value, { y: 200, opacity: 0.05 })

    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top 40%',
      }
    })

    tl.to('.line', {
      y: 0,
      opacity: 1,
      duration: 1.2,
      stagger: 0.1,
      ease: 'expo.out'
    })
    .to('.footer-col', {
      opacity: 1,
      y: 0,
      duration: 1,
      stagger: 0.1,
      ease: 'power3.out'
    }, '-=0.8')
    .to(massiveLogoRef.value, {
      y: 0,
      opacity: 0.1,
      duration: 2,
      ease: 'expo.out'
    }, '-=1.5')

  }, containerRef.value!)

  return () => ctx.revert()
})
</script>

<style scoped>
.contact-footer {
  background-color: #0d0d0d;
  color: #fff;
  padding: 8rem 4vw 4rem;
  position: relative;
}

/* Wave Styling */
.footer-svg-wrap {
  position: absolute;
  top: -150px; /* Offset to transition from previous section */
  left: 0;
  width: 100%;
  height: 150px;
  z-index: 10;
  pointer-events: none;
}

.footer-svg {
  width: 100%;
  height: 100%;
}

.footer-container {
  max-width: 1600px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

/* Part 1: Top */
.footer-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 10rem;
  gap: 4rem;
  flex-wrap: wrap;
}

.footer-heading {
  font-family: var(--font-serif);
  font-size: clamp(3rem, 7vw, 7rem);
  line-height: 0.9;
  margin: 0;
}

.line { display: block; }
.italic-accent {
  font-style: italic;
  color: var(--color-accent);
}

.footer-cta-wrap {
  margin-bottom: 1rem;
}

.footer-email-cta {
  font-family: var(--font-sans);
  font-size: clamp(1.2rem, 2vw, 2rem);
  color: #fff;
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  transition: color 0.4s ease;
}

.footer-email-cta:hover {
  color: var(--color-accent);
}

.cta-arrow {
  width: 40px;
  height: 40px;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.4s ease;
}

.footer-email-cta:hover .cta-arrow {
  background: var(--color-accent);
  border-color: var(--color-accent);
  color: #000;
  transform: rotate(45deg);
}

/* Part 2: Grid */
.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 4rem;
  margin-bottom: 10rem;
  border-top: 1px solid rgba(255,255,255,0.05);
  padding-top: 4rem;
}

.footer-label {
  font-family: var(--font-sans);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  opacity: 0.4;
  display: block;
  margin-bottom: 2rem;
}

.brand-col .footer-logo {
  font-family: var(--font-serif);
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
}

.brand-desc {
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.6;
  opacity: 0.5;
  max-width: 320px;
}

.footer-links {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.f-link {
  color: #fff;
  text-decoration: none;
  font-family: var(--font-sans);
  font-size: 1rem;
  opacity: 0.6;
  transition: opacity 0.4s ease, color 0.4s ease;
}

.f-link:hover {
  opacity: 1;
  color: var(--color-accent);
}

.office-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.office-city {
  display: block;
  font-family: var(--font-sans);
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.office-addr {
  font-family: var(--font-sans);
  font-size: 0.9rem;
  opacity: 0.4;
}

/* Part 3: Massive Logo */
.footer-bottom-branding {
  pointer-events: none;
  user-select: none;
  margin-bottom: -2rem;
}

.massive-logo {
  font-family: var(--font-serif);
  font-size: 28vw;
  font-weight: 900;
  line-height: 0.8;
  letter-spacing: -0.05em;
  margin: 0;
  text-align: center;
  color: #fff;
  opacity: 0.05;
}

/* Part 4: Legal */
.footer-legal {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 4rem;
  border-top: 1px solid rgba(255,255,255,0.05);
}

.legal-left {
  font-family: var(--font-sans);
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  opacity: 0.3;
}

.back-to-top {
  background: none;
  border: none;
  color: #fff;
  font-family: var(--font-sans);
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  cursor: pointer;
  opacity: 0.5;
  transition: opacity 0.4s ease;
}

.back-to-top:hover {
  opacity: 1;
}

@media (max-width: 1024px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
  }
}

@media (max-width: 768px) {
  .footer-top {
    flex-direction: column;
    align-items: flex-start;
  }
  .footer-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
}
</style>
