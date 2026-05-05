<template>
  <section id="philosophy" ref="sectionRef" class="philosophy-section">

    <!-- Background decorative blobs -->
    <div class="blob blob-right" />
    <div class="blob blob-left" />

    <div class="philo-inner">

      <!-- Left: Text -->
      <div class="philo-text-col">
        <span class="philo-eyebrow">The Ethos</span>
        <h2 ref="textRef" class="philo-heading">
          <span
            v-for="(word, i) in philosophyWords"
            :key="i"
            class="philo-word"
          >{{ word }}</span>
        </h2>
        <div class="philo-cta">
          <button data-cursor="READ" class="philo-btn btn-outline">
            <span class="philo-btn-icon">+</span>
          </button>
          <span class="philo-cta-label">Read the Manifesto</span>
        </div>
      </div>

      <!-- Right: Image -->
      <div class="philo-img-col">
        <div class="philo-img-wrap">
          <img
            ref="imageRef"
            src="https://images.unsplash.com/photo-1558036117-15d82a90b9b1?auto=format&fit=crop&q=80&w=800"
            alt="Sculptural Interior"
            class="philo-img"
          />
        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const sectionRef = ref<HTMLElement | null>(null)
const textRef    = ref<HTMLElement | null>(null)
const imageRef   = ref<HTMLImageElement | null>(null)

const philosophyText = 'We sculpt environments that transcend automation. A sanctuary that learns your rhythms, shifting light, temperature, and sound to mirror your state of mind.'
const philosophyWords = computed(() => philosophyText.split(' '))

onMounted(() => {
  const ctx = gsap.context(() => {

    // 1. Word blur reveal
    const words = textRef.value?.querySelectorAll('.philo-word')
    if (words) {
      gsap.fromTo(words,
        { opacity: 0, filter: 'blur(15px)', y: 40, scale: 0.9 },
        {
          opacity: 1,
          filter: 'blur(0px)',
          y: 0,
          scale: 1,
          stagger: 0.05,
          ease: 'power2.out',
          scrollTrigger: {
            trigger: sectionRef.value,
            start: 'top 60%',
            end: 'center center',
            scrub: 1,
          },
        }
      )
    }

    // 2. Circle clip-path reveal on scroll
    gsap.fromTo(imageRef.value,
      { clipPath: 'circle(0% at 50% 50%)', scale: 1.2 },
      {
        clipPath: 'circle(100% at 50% 50%)',
        scale: 1,
        ease: 'none',
        scrollTrigger: {
          trigger: sectionRef.value,
          start: 'top 80%',
          end: 'bottom 20%',
          scrub: 1,
        },
      }
    )
  }, sectionRef.value!)

  return () => ctx.revert()
})
</script>

<style scoped>
.philosophy-section {
  padding: clamp(6rem, 12vw, 16rem) 1.5rem;
  position: relative;
  background-color: var(--color-background);
  display: flex;
  flex-direction: column;
  align-items: center;
  overflow: hidden;
}

.blob {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
}
.blob-right {
  top: 0; right: 0;
  width: 50vw; height: 50vw;
  background: #E8E2D7;
  filter: blur(100px);
  opacity: 0.6;
}
.blob-left {
  bottom: 0; left: 0;
  width: 40vw; height: 40vw;
  background: rgba(227,93,64,0.1);
  filter: blur(80px);
  opacity: 0.6;
}

.philo-inner {
  max-width: 72rem;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 4rem;
  align-items: center;
  position: relative;
  z-index: 1;
}
@media (min-width: 768px) {
  .philo-inner { flex-direction: row; gap: 6rem; }
}

/* Text column */
.philo-text-col { flex: 3; }

.philo-eyebrow {
  display: block;
  margin-bottom: 2rem;
  font-family: var(--font-sans);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  color: var(--color-accent);
  font-weight: 600;
}

.philo-heading {
  font-family: var(--font-serif);
  font-size: clamp(1.6rem, 3.5vw, 3.5rem);
  line-height: 1.2;
  color: var(--color-foreground);
  font-weight: 400;
}

.philo-word {
  display: inline-block;
  margin-right: 0.25em;
  will-change: transform, opacity, filter;
}

.philo-cta {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-top: 3rem;
}

.philo-btn {
  width: 4rem; height: 4rem;
  border-radius: 50%;
  border: 1px solid rgba(42,40,37,0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.5s ease, color 0.5s ease;
  cursor: none;
}
.philo-btn:hover { background: var(--color-foreground); color: white; }

.philo-btn-icon {
  font-family: var(--font-serif);
  font-style: italic;
  font-size: 1.3rem;
  transition: transform 0.3s ease;
  display: inline-block;
}
.philo-btn:hover .philo-btn-icon { transform: scale(1.1); }

.philo-cta-label {
  font-family: var(--font-sans);
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
}

/* Image column */
.philo-img-col {
  flex: 2;
  width: 100%;
  display: flex;
  justify-content: center;
}

.philo-img-wrap {
  width: 100%;
  max-width: 24rem;
  aspect-ratio: 3/4;
  position: relative;
}

.philo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 999px 999px 6rem 6rem;
  will-change: clip-path;
}
</style>
