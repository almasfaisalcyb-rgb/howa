<template>
  <section id="vision" ref="containerRef" class="vision-section">
    <div class="vision-container">
      
      <!-- Left: Evocative Image -->
      <div class="vision-image-wrap" ref="imageWrapRef">
        <div class="image-inner">
          <img 
            src="https://images.unsplash.com/photo-1600607687644-c7171b42498f?auto=format&fit=crop&q=80&w=1200" 
            alt="Vision"
            class="vision-img"
            ref="imageRef"
          />
        </div>
      </div>

      <!-- Right: Clean Typography -->
      <div class="vision-text-wrap">
        <span class="eyebrow" ref="eyebrowRef">Perspective</span>
        <h2 class="vision-title" ref="titleRef">Our Vision</h2>
        <div class="vision-desc-wrap" ref="descRef">
          <p>
            We believe that true intelligence in architecture is invisible. Our vision is to create spaces that breathe with you—environments that transition seamlessly from high-performance workspaces to serene biological sanctuaries.
          </p>
          <p>
            By bridging the gap between organic living and technical infrastructure, we define the future of the private residence.
          </p>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const containerRef = ref<HTMLElement | null>(null)
const imageWrapRef = ref<HTMLElement | null>(null)
const imageRef = ref<HTMLElement | null>(null)
const eyebrowRef = ref<HTMLElement | null>(null)
const titleRef = ref<HTMLElement | null>(null)
const descRef = ref<HTMLElement | null>(null)

onMounted(() => {
  const ctx = gsap.context(() => {
    
    // Initial States
    gsap.set(imageWrapRef.value, { clipPath: 'inset(0% 100% 0% 0%)' })
    gsap.set(imageRef.value, { scale: 1.2 })
    gsap.set([eyebrowRef.value, titleRef.value, descRef.value], { opacity: 0, y: 50 })

    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: containerRef.value,
        start: 'top 60%',
      }
    })

    tl.to(imageWrapRef.value, {
      clipPath: 'inset(0% 0% 0% 0%)',
      duration: 1.5,
      ease: 'expo.inOut'
    })
    .to(imageRef.value, {
      scale: 1,
      duration: 1.5,
      ease: 'expo.inOut'
    }, '-=1.5')
    .to([eyebrowRef.value, titleRef.value, descRef.value], {
      opacity: 1,
      y: 0,
      duration: 1.2,
      stagger: 0.1,
      ease: 'power3.out'
    }, '-=0.5')

  }, containerRef.value!)

  return () => ctx.revert()
})
</script>

<style scoped>
.vision-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  background-color: var(--color-background);
  padding: 10rem 6vw;
}

.vision-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8vw;
  align-items: center;
  max-width: 1400px;
  margin: 0 auto;
}

/* Image Column */
.vision-image-wrap {
  position: relative;
  width: 100%;
  aspect-ratio: 4/5;
  overflow: hidden;
  border-radius: 0.5rem;
}

.image-inner {
  width: 100%;
  height: 100%;
}

.vision-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Text Column */
.vision-text-wrap {
  display: flex;
  flex-direction: column;
}

.eyebrow {
  font-family: var(--font-sans);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  opacity: 0.5;
  margin-bottom: 2rem;
}

.vision-title {
  font-family: var(--font-serif);
  font-size: clamp(3rem, 6vw, 6rem);
  line-height: 1;
  color: var(--color-foreground);
  margin-bottom: 3rem;
}

.vision-desc-wrap {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.vision-desc-wrap p {
  font-family: var(--font-sans);
  font-size: 1.15rem;
  line-height: 1.6;
  opacity: 0.6;
}

@media (max-width: 1024px) {
  .vision-container {
    grid-template-columns: 1fr;
    gap: 4rem;
  }
  .vision-image-wrap {
    aspect-ratio: 16/10;
  }
}
</style>
