<template>
  <div class="howa-app">
    <!-- Custom Cursor -->
    <AppCursor />

    <!-- Preloader -->
    <AppPreloader v-if="!loaded" @complete="onPreloaderComplete" />

    <!-- Main Content -->
    <div :class="['main-wrapper', loaded ? 'opacity-shown' : 'opacity-hidden']">
      <AppNavigation />
      <main>
        <HeroSection />
        <PhilosophySection />
        <VisionSection />
        <ShowcaseSection />
        <FeaturesSection />
        <IntelligenceSection />
        <ContactSection />
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const loaded = ref(false)

let lenis: any = null

onMounted(async () => {
  // Dynamic import for Lenis (client-only)
  const LenisModule = await import('lenis')
  const Lenis = LenisModule.default

  lenis = new Lenis({
    duration: 1.8,
    easing: (t: number) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    smoothWheel: true,
    wheelMultiplier: 1,
    touchMultiplier: 2,
  })

  function raf(time: number) {
    lenis.raf(time)
    requestAnimationFrame(raf)
  }
  requestAnimationFrame(raf)

  lenis.on('scroll', ScrollTrigger.update)
  gsap.ticker.add((time: number) => lenis.raf(time * 1000))
  gsap.ticker.lagSmoothing(0)
})

watch(loaded, (val) => {
  if (val) {
    setTimeout(() => ScrollTrigger.refresh(), 500)
  }
})

function onPreloaderComplete() {
  loaded.value = true
}

onUnmounted(() => {
  lenis?.destroy()
})
</script>

<style scoped>
.howa-app {
  background-color: var(--color-background);
  min-height: 100vh;
  color: var(--color-foreground);
  position: relative;
}

.main-wrapper {
  position: relative;
  transition: opacity 1000ms ease;
}

.opacity-shown { opacity: 1; }
.opacity-hidden { opacity: 0; height: 100vh; overflow: hidden; }
</style>
