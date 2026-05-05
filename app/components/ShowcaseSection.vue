<template>
  <section id="showcase" ref="containerRef" class="showcase-section">
    <!-- Huge Background Number (Parallax) -->
    <div class="bg-number-wrap">
      <div ref="bgNumberRef" class="bg-number">0{{ currentSlide + 1 }}</div>
    </div>

    <div class="showcase-layout">
      <!-- Left: Horizontal Project Gallery -->
      <div class="gallery-column">
        <div ref="scrollWrapperRef" class="gallery-track">
          <div
            v-for="(slide, idx) in slides"
            :key="idx"
            class="gallery-item"
            :class="{ 'is-active': currentSlide === idx }"
            @mouseenter="onItemHover(idx)"
          >
            <div class="image-reveal-wrapper">
              <div class="image-mask">
                <img
                  :src="slide.img"
                  :alt="slide.title"
                  class="gallery-img"
                  :ref="el => { if (el) imgRefs[idx] = el }"
                />
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Right: Fixed Info Panel -->
      <div class="info-column">
        <div class="info-sticky">
          <div class="info-content-wrap">
            <div class="info-header">
              <span class="eyebrow">Project Portfolio</span>
              <div class="info-line"></div>
            </div>

            <div class="active-info">
              <div class="title-wrap overflow-hidden">
                <h3 ref="titleRef" class="active-title">{{ slides[currentSlide].title }}</h3>
              </div>
              <div class="sub-wrap overflow-hidden">
                <p ref="subRef" class="active-sub">{{ slides[currentSlide].subtitle }}</p>
              </div>
            </div>

            <div class="info-footer">
              <div class="progress-container">
                <div class="progress-bar" :style="{ transform: `scaleX(${(currentSlide + 1) / slides.length})` }"></div>
              </div>
              <div class="counter">
                <span class="count-now">0{{ currentSlide + 1 }}</span>
                <span class="count-total">/ 0{{ slides.length }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const slides = [
  { img: 'https://images.unsplash.com/photo-1600607687920-4e2a09cf159d?auto=format&fit=crop&q=80&w=1200', title: 'Luminous',  subtitle: 'An exploration of dynamic circadian arrays within a subterranean sanctuary.' },
  { img: 'https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?auto=format&fit=crop&q=80&w=1200', title: 'Thermal',   subtitle: 'Intelligent micro-climate zones that adapt to the physiological state of the inhabitant.' },
  { img: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&q=80&w=1200', title: 'Acoustic',  subtitle: 'Invisible soundscapes engineered to enhance cognitive focus and biological rest.' },
  { img: 'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&q=80&w=1200', title: 'Kinetic',   subtitle: 'Responsive architectural systems that mimic the fluid movements of organic life.' },
]

const containerRef = ref<HTMLElement | null>(null)
const scrollWrapperRef = ref<HTMLDivElement | null>(null)
const bgNumberRef = ref<HTMLElement | null>(null)
const titleRef = ref<HTMLElement | null>(null)
const subRef = ref<HTMLElement | null>(null)
const imgRefs = ref<any[]>([])
const currentSlide = ref(0)

const onItemHover = (idx: number) => {
  // Optional hover interaction
}

onMounted(() => {
  const ctx = gsap.context(() => {
    const wrapper = scrollWrapperRef.value
    if (!wrapper) return

    // 1. Horizontal Gallery Scroll
    const scrollTween = gsap.to(wrapper, {
      x: () => -(wrapper.scrollWidth - window.innerWidth * 0.7),
      ease: 'none',
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top top',
        end: () => `+=${wrapper.scrollWidth}`,
        scrub: 1,
        pin: true,
        invalidateOnRefresh: true,
        onUpdate: (self) => {
          // Track active slide based on scroll progress
          const progress = self.progress
          const newIdx = Math.min(Math.floor(progress * slides.length), slides.length - 1)
          if (newIdx !== currentSlide.value) {
            currentSlide.value = newIdx
            animateTextChange()
          }
        }
      },
    })

    // 2. Background Number Parallax
    gsap.to(bgNumberRef.value, {
      x: -200,
      opacity: 0.05,
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top top',
        end: 'bottom top',
        scrub: true
      }
    })

    // 3. Individual Item Animations (Reveal & Parallax)
    gsap.utils.toArray<HTMLElement>('.gallery-item').forEach((item, idx) => {
      const img = item.querySelector('.gallery-img')
      
      // Image Parallax within its mask
      gsap.to(img, {
        xPercent: 15,
        ease: 'none',
        scrollTrigger: {
          trigger: item,
          containerAnimation: scrollTween,
          start: 'left right',
          end: 'right left',
          scrub: true
        }
      })

      // Zoom effect on center
      gsap.to(item, {
        scale: 1.1,
        duration: 0.5,
        scrollTrigger: {
          trigger: item,
          containerAnimation: scrollTween,
          start: 'left center',
          end: 'right center',
          toggleActions: 'play reverse play reverse'
        }
      })
    })

    // Initial Text State
    gsap.set([titleRef.value, subRef.value], { y: 15, opacity: 0 })

  }, containerRef.value!)

  function animateTextChange() {
    // Kill existing text animations to prevent stacking/lag
    gsap.killTweensOf([titleRef.value, subRef.value])
    
    // Snappy reveal of new content
    gsap.fromTo([titleRef.value, subRef.value], 
      { y: 15, opacity: 0 },
      { y: 0, opacity: 1, duration: 0.4, ease: 'power2.out', stagger: 0.05 }
    )
  }

  return () => ctx.revert()
})
</script>

<style scoped>
.showcase-section {
  min-height: 100vh;
  width: 100%;
  overflow: hidden;
  background-color: var(--color-background);
  position: relative;
}

.bg-number-wrap {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  pointer-events: none;
  z-index: 0;
  width: 100%;
  display: flex;
  justify-content: center;
}

.bg-number {
  font-family: var(--font-serif);
  font-size: 60vh;
  font-weight: 900;
  color: var(--color-foreground);
  opacity: 0.03;
  line-height: 1;
  white-space: nowrap;
}

.showcase-layout {
  display: flex;
  height: 100vh;
  width: 100%;
  position: relative;
  z-index: 10;
}

/* Gallery Column (65%) */
.gallery-column {
  width: 65%;
  height: 100%;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
}

.gallery-track {
  display: flex;
  align-items: center;
  padding-left: 5vw;
  padding-right: 20vw;
  gap: 15vw;
  width: max-content;
}

.gallery-item {
  width: 40vw;
  aspect-ratio: 16/10;
  flex-shrink: 0;
  position: relative;
  transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.image-reveal-wrapper {
  width: 100%;
  height: 100%;
  overflow: hidden;
  border-radius: 1rem; /* More rounded */
  box-shadow: 0 40px 100px rgba(0,0,0,0.1);
}

.image-mask {
  width: 100%;
  height: 100%;
  overflow: hidden;
  position: relative;
}

.gallery-img {
  position: absolute;
  top: 0;
  left: -20%;
  width: 140%;
  height: 100%;
  object-fit: cover;
  will-change: transform;
}

/* Info Column (35%) */
.info-column {
  width: 35%;
  height: 100%;
  background-color: var(--color-background);
  border-left: 1px solid rgba(0,0,0,0.05);
  position: relative;
}

.info-sticky {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding-left: 4vw;
  padding-right: 5vw; /* Added right padding for safety */
}

.info-content-wrap {
  display: flex;
  flex-direction: column;
  gap: 4rem;
}

.info-header {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.eyebrow {
  font-family: var(--font-sans);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  opacity: 0.4;
  white-space: nowrap;
}

.info-line {
  flex-grow: 1;
  height: 1px;
  background: var(--color-foreground);
  opacity: 0.1;
}

.active-info {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.active-title {
  font-family: var(--font-serif);
  font-size: clamp(2.5rem, 4.5vw, 5rem); /* Refined size */
  line-height: 0.95;
  color: var(--color-foreground);
  margin: 0;
  white-space: normal; /* Allow wrapping if needed */
}

.active-sub {
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.6;
  opacity: 0.6;
  max-width: 350px;
  margin: 0;
}

.info-footer {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.progress-container {
  width: 100%;
  height: 2px;
  background: rgba(0,0,0,0.05);
  position: relative;
  overflow: hidden;
}

.progress-bar {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: var(--color-accent);
  transform-origin: left;
  transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.counter {
  font-family: var(--font-serif);
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
}

.count-now {
  font-size: 2.5rem;
  font-style: italic;
  color: var(--color-accent);
}

.count-total {
  font-size: 1rem;
  opacity: 0.2;
}

.overflow-hidden {
  overflow: hidden;
}

@media (max-width: 1024px) {
  .showcase-layout {
    flex-direction: column;
  }
  .gallery-column, .info-column {
    width: 100%;
    height: 50vh;
  }
  .gallery-item {
    width: 70vw;
  }
  .info-column {
    border-left: none;
    border-top: 1px solid rgba(0,0,0,0.05);
  }
}
</style>
