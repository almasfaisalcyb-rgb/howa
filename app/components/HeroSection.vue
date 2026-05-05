<template>
  <section ref="containerRef" class="hero-section">
    <!-- Sophisticated Background Blobs (matching PhilosophySection) -->
    <div class="hero-blobs">
      <video src="/1.mp4" autoplay loop muted playsinline class="bg-video"></video>
      <div class="blob blob-1"></div>
      <div class="blob blob-2"></div>
    </div>

    <div class="hero-container">
      <!-- Main Layout -->
      <div class="hero-main">
        <!-- Left: Typography & Copy -->
        <div class="hero-content">
          <h1 class="hero-title" ref="titleRef">
            <span class="line"><span class="inner">The Art of</span></span>
            <span class="line"><span class="inner serif-italic text-accent">Atmospheric</span></span>
            <span class="line"><span class="inner">Living Spaces</span></span>
          </h1>
          
          <div class="hero-description-wrap" ref="descRef">
            <p class="hero-desc">
              Sculpting environments that transcend automation through 
              atmospheric intelligence and architectural precision.
            </p>
            <div class="hero-cta">
              <button class="cta-circle" data-cursor="EXPLORE">
                <span class="cta-text">Enter the Ethos</span>
                <span class="cta-arrow">↓</span>
              </button>
            </div>
          </div>
        </div>

        <!-- Right: The Portal Image -->
        <div class="hero-visual">
          <div class="portal-container">
            <div class="portal-wrapper" ref="portalRef" data-cursor="PLAY">
              <img 
                src="/hero-v2-main.png" 
                alt="Architectural Portal" 
                class="portal-img"
                ref="imgRef"
              />
              <!-- <video 
                src="/portal-hover.mp4" 
                autoplay loop muted playsinline 
                class="portal-video" 
                ref="vidRef"
              ></video> -->
            </div>
            <!-- Floating Detail Card - Now correctly relative to the portal -->
            <div class="floating-card" ref="cardRef" data-cursor="PLAY">
              <div class="card-img-wrap">
                <video 
                  src="/2.mp4" 
                  autoplay 
                  loop 
                  muted 
                  playsinline 
                  class="card-video"
                ></video>
              </div>
              <div class="card-content">
                <span class="eyebrow">Tactile Ref. 042</span>
                <p class="card-label">Hand-poured Concrete</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Bottom Status -->
      <footer class="hero-footer">
        <div class="scroll-prompt">
          <span class="eyebrow">Scroll to Experience</span>
          <div class="scroll-line">
            <div class="line-fill"></div>
          </div>
        </div>
        <div class="chapter-info">
          <span class="serif-italic">Vol.</span> 01 / <span class="opacity-40">Intro</span>
        </div>
      </footer>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const containerRef = ref<HTMLElement | null>(null)
const titleRef = ref<HTMLElement | null>(null)
const descRef = ref<HTMLElement | null>(null)
const portalRef = ref<HTMLElement | null>(null)
const imgRef = ref<HTMLImageElement | null>(null)
const vidRef = ref<HTMLVideoElement | null>(null)
const cardRef = ref<HTMLElement | null>(null)
const cardVidRef = ref<HTMLVideoElement | null>(null)

onMounted(() => {
  const ctx = gsap.context(() => {
    const tl = gsap.timeline({ defaults: { ease: 'expo.out' } })

    // Reset states
    gsap.set('.inner', { y: '110%' })
    gsap.set('.hero-desc, .hero-cta, .hero-footer', { opacity: 0, y: 20 })
    gsap.set(portalRef.value, { clipPath: 'inset(100% 0 0 0)', scale: 1.1 })
    gsap.set(cardRef.value, { opacity: 0, x: 50, scale: 0.9 })

    // Force play for the card video
    nextTick(() => {
      if (cardVidRef.value) {
        cardVidRef.value.play().catch(() => {})
      }
    })

    // Entrance sequence
    tl.to(portalRef.value, {
      clipPath: 'inset(0% 0 0 0)',
      scale: 1,
      duration: 2.2,
      ease: 'expo.inOut'
    })
    .to('.inner', {
      y: '0%',
      duration: 1.5,
      stagger: 0.1
    }, '-=1.2')
    .to('.hero-desc, .hero-cta', {
      opacity: 1,
      y: 0,
      duration: 1.2,
      stagger: 0.1
    }, '-=1')
    .to(cardRef.value, {
      opacity: 1,
      x: 0,
      scale: 1,
      duration: 1.5
    }, '-=0.8')
    .to('.hero-footer', {
      opacity: 1,
      y: 0,
      duration: 1.2,
      stagger: 0.2
    }, '-=1.2')

    // Parallax on Scroll
    gsap.to([imgRef.value, vidRef.value], {
      yPercent: 15,
      scale: 1.1,
      ease: 'none',
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top top',
        end: 'bottom top',
        scrub: true
      }
    })

    gsap.to(cardRef.value, {
      yPercent: -40,
      rotation: 5,
      ease: 'none',
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top top',
        end: 'bottom top',
        scrub: true
      }
    })

    // Continuous Floating Animation
    gsap.to(cardRef.value, {
      y: '+=15',
      duration: 4,
      repeat: -1,
      yoyo: true,
      ease: 'sine.inOut'
    })

  }, containerRef.value!)

  return () => ctx.revert()
})
</script>

<script lang="ts">
export default {
  name: 'HeroSection'
}
</script>

<style scoped>
.hero-section {
  position: relative;
  min-height: 100vh;
  width: 100%;
  background-color: var(--color-background);
  overflow: hidden;
  color: var(--color-foreground);
}

.hero-blobs {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 0;
}

.bg-video {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.4; /* Increased visibility significantly */
  filter: blur(5px); /* Much sharper */
  mix-blend-mode: normal;
  pointer-events: none;
}

.blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.4;
}

.blob-1 {
  top: -10%;
  right: -10%;
  width: 50vw;
  height: 50vw;
  background: #E8E2D7;
}

.blob-2 {
  bottom: 0;
  left: -5%;
  width: 40vw;
  height: 40vw;
  background: rgba(227, 93, 64, 0.1);
}

.hero-container {
  position: relative;
  z-index: 10;
  width: 100%;
  max-width: 1440px;
  margin: 0 auto;
  padding: 12rem 4vw 2rem; /* Increased to clear navigation */
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.eyebrow {
  font-family: var(--font-sans);
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.25em;
  opacity: 0.5;
}

/* Main Content Area */
.hero-main {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr 1.1fr;
  align-items: center;
  gap: 6vw;
}

.hero-content {
  display: flex;
  flex-direction: column;
}

.hero-title {
  font-family: var(--font-serif);
  font-size: clamp(3rem, 6.5vw, 8rem);
  line-height: 1;
  letter-spacing: -0.02em;
  margin-bottom: 2rem;
  padding-top: 0.2em; /* Ensure ascenders are not clipped */
}

.line {
  display: block;
  overflow: hidden;
  padding-top: 0.1em;
  margin-top: -0.1em;
}

.inner {
  display: block;
}

.serif-italic {
  font-family: var(--font-serif);
  font-style: italic;
}

.text-accent {
  color: var(--color-accent);
}

.hero-desc {
  font-family: var(--font-sans);
  font-size: clamp(0.9rem, 1.2vw, 1.1rem);
  line-height: 1.6;
  max-width: 420px;
  margin-bottom: 2.5rem;
  opacity: 0.7;
}

/* CTA */
.cta-circle {
  background: transparent;
  border: 1px solid rgba(42, 40, 37, 0.2);
  padding: 1rem 2.5rem;
  border-radius: 99px;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  cursor: pointer;
  transition: all 0.5s cubic-bezier(0.23, 1, 0.32, 1);
}

.cta-text {
  font-family: var(--font-sans);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
}

.cta-arrow {
  font-size: 1.2rem;
  font-weight: 300;
  transition: transform 0.5s ease;
}

.cta-circle:hover {
  background: var(--color-foreground);
  color: var(--color-background);
  border-color: var(--color-foreground);
}

.cta-circle:hover .cta-arrow {
  transform: translateY(5px);
}

/* Visual Portal */
.hero-visual {
  position: relative;
  width: 100%;
  display: flex;
  justify-content: flex-end;
}

.portal-container {
  position: relative;
}

.portal-wrapper {
  width: 100%;
  max-width: 540px;
  aspect-ratio: 3/4;
  border-radius: 999px 999px 2rem 2rem; /* Arch shape matching PhilosophySection */
  overflow: hidden;
  position: relative;
}

.portal-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: scale(1.1);
  transition: opacity 0.8s ease;
}

.portal-video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  position: absolute;
  top: 0;
  left: 0;
  opacity: 0;
  transition: opacity 0.8s ease;
  transform: scale(1.1);
}

.portal-wrapper:hover .portal-img {
  opacity: 0;
}

.portal-wrapper:hover .portal-video {
  opacity: 1;
}

/* Floating Card */
.floating-card {
  position: absolute;
  bottom: 5%;
  left: -25%; /* Slightly more overlap for the wider card */
  width: 320px; /* Increased width */
  background: var(--color-background);
  padding: 12px;
  border-radius: 1.5rem;
  box-shadow: 0 30px 60px rgba(0,0,0,0.15);
  z-index: 20;
}

.card-img-wrap {
  width: 100%;
  aspect-ratio: 16/9; /* Wider, cinematic ratio */
  border-radius: 1rem;
  overflow: hidden;
  margin-bottom: 1rem;
  background: #000; /* Fallback for video loading */
}

.card-video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card-content {
  padding: 0 0.5rem 0.5rem;
}

.card-label {
  font-family: var(--font-sans);
  font-size: 0.6rem;
  opacity: 0.6;
  margin-top: 2px;
}

/* Footer Status */
.hero-footer {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-top: auto;
  padding-top: 4vh;
}

.scroll-prompt {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  align-items: center;
}

.scroll-line {
  width: 1px;
  height: 60px;
  background: rgba(42, 40, 37, 0.1);
  position: relative;
  overflow: hidden;
}

.line-fill {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 50%;
  background: var(--color-accent);
  animation: scrollDown 2s infinite ease-in-out;
}

@keyframes scrollDown {
  0% { transform: translateY(-100%); }
  50% { transform: translateY(100%); }
  100% { transform: translateY(100%); }
}

.chapter-info {
  font-family: var(--font-serif);
  font-size: 1.2rem;
  letter-spacing: 0.1em;
}

/* Mobile Responsive */
@media (max-width: 1024px) {
  .hero-main {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 8vh;
  }

  .hero-content {
    order: 2;
    align-items: center;
  }

  .hero-visual {
    order: 1;
    justify-content: center;
  }

  .portal-wrapper {
    width: 100%;
    max-width: 400px;
  }

  .floating-card {
    display: none;
  }

  .hero-desc {
    margin-left: auto;
    margin-right: auto;
  }

  .hidden-mobile {
    display: none;
  }
}
</style>


