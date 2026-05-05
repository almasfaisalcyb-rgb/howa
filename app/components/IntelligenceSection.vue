<template>
  <section id="intelligence" ref="containerRef" class="intel-section">
    <!-- Moving Light Flare for 3D depth -->
    <div ref="flareRef" class="tech-flare"></div>

    <div class="intel-header" ref="headerRef">
      <span class="eyebrow">Technical Infrastructure</span>
      <h2 class="section-title">
        The Intelligence <br/>
        <span class="serif-italic text-accent">Behind the Atmosphere</span>
      </h2>
    </div>

    <div class="stack-wrapper" ref="stackWrapperRef">
      <div class="cards-container">
        <div 
          v-for="(tech, idx) in technologies" 
          :key="idx"
          class="tech-card-3d"
          :class="`card-${idx}`"
          @mousemove="handleMagneticMove($event, idx)"
          @mouseleave="handleMagneticLeave(idx)"
          :ref="el => { if (el) cardRefs[idx] = el }"
        >
          <!-- 3D Back Layers (Now Orange/Amber) -->
          <div class="card-layer layer-1"></div>
          <div class="card-layer layer-2"></div>
          <div class="card-layer layer-3"></div>
          
          <!-- Main Glass Card -->
          <div class="card-main">
            <div class="card-shine"></div>
            <div class="card-inner-content">
              <div class="card-top">
                <span class="tech-num">0{{ idx + 1 }}</span>
                <div class="status-dot"></div>
              </div>
              <h3 class="tech-title">{{ tech.title }}</h3>
              <p class="tech-desc">{{ tech.desc }}</p>
              
              <div class="tech-footer">
                <div class="tech-specs-wrap">
                  <span class="specs-label">Protocol Specs:</span>
                  <ul class="tech-specs">
                    <li v-for="spec in tech.specs" :key="spec">{{ spec }}</li>
                  </ul>
                </div>
                <div class="tech-icon-wrap">
                  <div class="tech-icon-circle">
                    <svg viewBox="0 0 24 24" fill="none" class="svg-icon">
                      <path d="M12 22C17.5228 22 22 17.5228 22 12C22 6.47715 17.5228 2 12 2C6.47715 2 2 6.47715 2 12C2 17.5228 6.47715 22 12 22Z" stroke="currentColor" stroke-width="1.5"/>
                      <path d="M12 8V12L15 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
                    </svg>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="intel-footer" ref="footerRef">
      <NuxtLink to="/technical" class="tech-cta" data-cursor="CLICK">
        View Full Technical Specifications
        <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="cta-icon">
          <path d="M5 12H19M19 12L13 6M19 12L13 18" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </NuxtLink>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const technologies = [
  {
    title: 'Neural Climate',
    desc: 'Predictive thermal regulation using occupancy sensors and external weather telemetry.',
    specs: ['AI Pattern Learning', 'Multi-zone HVAC']
  },
  {
    title: 'Circadian Arrays',
    desc: 'Bio-adaptive lighting that synchronizes your home with the natural movement of the sun.',
    specs: ['Full Spectrum HCL', 'DALI-2 Protocol']
  },
  {
    title: 'Spatial Audio',
    desc: 'Invisible acoustic systems that create immersive soundscapes without visual footprint.',
    specs: ['DSP Calibration', 'Invisible Transducers']
  },
  {
    title: 'Secure Mesh',
    desc: 'Redundant network architecture with localized processing for absolute privacy.',
    specs: ['Protocol Agnostic', 'Local Processing']
  }
]

const containerRef = ref<HTMLElement | null>(null)
const flareRef = ref<HTMLElement | null>(null)
const cardRefs = ref<any[]>([])

const handleMagneticMove = (e: MouseEvent, idx: number) => {
  const card = cardRefs.value[idx]
  if (!card) return
  
  const rect = card.getBoundingClientRect()
  const x = e.clientX - rect.left - rect.width / 2
  const y = e.clientY - rect.top - rect.height / 2
  
  // High-intensity 3D Tilt
  gsap.to(card, {
    rotationY: x * 0.15,
    rotationX: -y * 0.15,
    duration: 0.6,
    ease: 'power2.out',
    transformPerspective: 1200
  })

  // Offset internal layers for deep 3D effect
  const layers = card.querySelectorAll('.card-layer')
  gsap.to(layers, {
    x: x * 0.08,
    y: y * 0.08,
    stagger: 0.05,
    duration: 0.6
  })

  // Moving Shine effect
  const shine = card.querySelector('.card-shine')
  gsap.to(shine, {
    x: x * 0.5,
    y: y * 0.5,
    opacity: 0.8,
    duration: 0.6
  })

  // Global Flare follows mouse
  if (flareRef.value) {
    gsap.to(flareRef.value, {
      x: e.clientX,
      y: e.clientY,
      duration: 1,
      ease: 'power2.out'
    })
  }
}

const handleMagneticLeave = (idx: number) => {
  const card = cardRefs.value[idx]
  if (!card) return
  
  gsap.to(card, {
    rotationY: 0,
    rotationX: 0,
    duration: 1.2,
    ease: 'elastic.out(1, 0.3)'
  })

  const layers = card.querySelectorAll('.card-layer')
  gsap.to(layers, {
    x: 0,
    y: 0,
    duration: 1.2,
    ease: 'elastic.out(1, 0.3)'
  })

  const shine = card.querySelector('.card-shine')
  gsap.to(shine, {
    x: 0,
    y: 0,
    opacity: 0,
    duration: 1
  })
}

onMounted(() => {
  const ctx = gsap.context(() => {
    
    // The Split Animation
    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top top',
        end: '+=300%',
        scrub: 1,
        pin: true,
        invalidateOnRefresh: true,
      }
    })

    const xOffsets = [-160, -55, 55, 160]
    const rotations = [-10, -3, 3, 10]

    tl.to('.tech-card-3d', {
      xPercent: (i) => xOffsets[i],
      rotation: (i) => rotations[i],
      stagger: 0,
      duration: 2,
      ease: 'power2.inOut'
    })

  }, containerRef.value!)

  return () => ctx.revert()
})
</script>

<style scoped>
.intel-section {
  min-height: 100vh;
  background-color: var(--color-surface);
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  padding: 10vh 0;
}

.tech-flare {
  position: fixed;
  top: 0;
  left: 0;
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, rgba(245, 158, 11, 0.08) 0%, transparent 70%);
  pointer-events: none;
  z-index: 1;
  transform: translate(-50%, -50%);
}

.intel-header {
  text-align: center;
  margin-bottom: 5vh;
  position: relative;
  z-index: 10;
}

.eyebrow {
  font-family: var(--font-sans);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  opacity: 0.5;
  margin-bottom: 1rem;
  display: block;
}

.section-title {
  font-family: var(--font-serif);
  font-size: clamp(2.5rem, 5vw, 5rem);
  line-height: 1.1;
  color: var(--color-foreground);
}

.text-accent {
  color: #f59e0b; /* Vibrant Orange/Amber Theme */
}

.stack-wrapper {
  width: 100%;
  height: 60vh;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  perspective: 2500px; /* Increased perspective for more 3D depth */
}

.cards-container {
  position: relative;
  width: clamp(280px, 20vw, 380px); /* Reduced width for better clearance */
  height: clamp(380px, 30vw, 550px);
}

.tech-card-3d {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
  will-change: transform;
}

/* Deep 3D Layers with Orange Gradients */
.card-layer {
  position: absolute;
  inset: 0;
  border-radius: 3rem;
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  opacity: 0.25;
  pointer-events: none;
}

.layer-1 { transform: translateZ(-30px) scale(0.96); filter: blur(8px); }
.layer-2 { transform: translateZ(-60px) scale(0.92); opacity: 0.15; filter: blur(15px); }
.layer-3 { transform: translateZ(-90px) scale(0.88); opacity: 0.1; filter: blur(25px); }

.card-main {
  position: absolute;
  inset: 0;
  background: rgba(255, 255, 255, 0.65);
  backdrop-filter: blur(30px);
  border: 1.5px solid rgba(255, 255, 255, 0.45);
  border-radius: 3rem;
  padding: 3.5rem;
  box-shadow: 
    0 40px 100px rgba(0, 0, 0, 0.1),
    inset 0 0 20px rgba(255, 255, 255, 0.2);
  display: flex;
  flex-direction: column;
  transform: translateZ(30px);
  overflow: hidden;
}

.card-shine {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.6) 0%, transparent 60%);
  pointer-events: none;
  opacity: 0;
  z-index: 1;
}

.card-inner-content {
  position: relative;
  z-index: 2;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.card-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 2.5rem;
}

.status-dot {
  width: 8px;
  height: 8px;
  background: #f59e0b;
  border-radius: 50%;
  box-shadow: 0 0 10px #f59e0b;
}

.tech-num {
  font-family: var(--font-serif);
  font-style: italic;
  font-size: 1.4rem;
  color: #d97706;
}

.tech-title {
  font-family: var(--font-serif);
  font-size: 2.5rem;
  line-height: 1;
  color: #78350f;
  margin-bottom: 1.5rem;
}

.tech-desc {
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.7;
  color: #92400e;
  opacity: 0.75;
}

.tech-footer {
  margin-top: auto;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
}

.specs-label {
  font-family: var(--font-sans);
  font-size: 0.6rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  color: #d97706;
  display: block;
  margin-bottom: 0.75rem;
  opacity: 0.6;
}

.tech-specs {
  list-style: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.tech-specs li {
  font-family: var(--font-sans);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: #b45309;
  opacity: 0.6;
}

.tech-icon-wrap {
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.tech-icon-circle {
  width: 100%;
  height: 100%;
  border: 1px solid rgba(245, 158, 11, 0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #f59e0b;
  opacity: 0.5;
}

.intel-footer {
  margin-top: 5vh;
  position: relative;
  z-index: 10;
}

.tech-cta {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-family: var(--font-sans);
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: var(--color-foreground);
  text-decoration: none;
  font-weight: 600;
  opacity: 0.6;
}

@media (max-width: 768px) {
  .cards-container {
    width: 300px;
    height: 480px;
  }
}
</style>
