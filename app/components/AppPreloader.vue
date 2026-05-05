<template>
  <div ref="containerRef" class="preloader">
    <div class="preloader-content">
      <!-- Clear Mission Statement -->
      <div class="preloader-mission">
        <h2 class="mission-text">WE AUTOMATE <span class="text-accent">HOMES</span></h2>
      </div>

      <!-- High-Tech Progress Visualization -->
      <div class="tech-indicator">
        <div class="indicator-ring"></div>
        <div class="indicator-inner">
          <div ref="numberRef" class="preloader-number">{{ progress }}%</div>
        </div>
      </div>

      <!-- System Status Logs -->
      <div class="status-wrap">
        <div class="status-log-container">
          <div ref="logRef" class="status-log">
            {{ currentLog }}
          </div>
        </div>
        <div class="progress-bar-wrap">
          <div class="progress-bar" :style="{ width: progress + '%' }"></div>
        </div>
      </div>

      <div class="preloader-brand">
        <span class="brand-name">HOWA</span>
        <span class="brand-tag">Spatial Intelligence Systems</span>
      </div>
    </div>

    <!-- Screen Wipe -->
    <div ref="wipeRef" class="screen-wipe"></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import gsap from 'gsap'

const emit = defineEmits<{ complete: [] }>()

const containerRef = ref<HTMLDivElement | null>(null)
const numberRef = ref<HTMLDivElement | null>(null)
const logRef = ref<HTMLDivElement | null>(null)
const wipeRef = ref<HTMLDivElement | null>(null)
const progress = ref(0)
const currentLog = ref('Initializing...')

const logs = [
  'Booting Spatial Core...',
  'Syncing Neural Climate...',
  'Calibrating Circadian Arrays...',
  'Initializing Secure Mesh...',
  'Optimizing Spatial Audio...',
  'Environment Ready.'
]

onMounted(() => {
  const ctx = gsap.context(() => {
    const progressObj = { value: 0 }

    const tl = gsap.timeline({
      onComplete: () => {
        gsap.set(containerRef.value, { display: 'none' })
        emit('complete')
      },
    })

    // 1. Progress Count & Log Rotation
    tl.to(progressObj, {
      value: 100,
      duration: 3,
      ease: 'none',
      onUpdate: () => {
        progress.value = Math.floor(progressObj.value)
        // Update logs based on progress steps
        const logIdx = Math.floor((progress.value / 100) * (logs.length - 1))
        if (currentLog.value !== logs[logIdx]) {
          gsap.fromTo(logRef.value, 
            { y: 10, opacity: 0 }, 
            { y: 0, opacity: 1, duration: 0.2, ease: 'power2.out' }
          )
          currentLog.value = logs[logIdx]
        }
      }
    })

    // 2. Outro
    .to('.preloader-content', {
      opacity: 0,
      y: -20,
      duration: 0.5,
      ease: 'power2.in'
    })
    .to(wipeRef.value, {
      yPercent: -100,
      duration: 1,
      ease: 'expo.inOut'
    }, '-=0.2')

    // Indicator Spin
    gsap.to('.indicator-ring', {
      rotation: 360,
      duration: 2,
      repeat: -1,
      ease: 'none'
    })

  }, containerRef.value!)
})
</script>

<style scoped>
.preloader {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background-color: #0d0d0d; /* Dark background for system feel */
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

/* Mission Heading */
.preloader-mission {
  text-align: center;
  margin-bottom: 2rem;
}

.mission-text {
  font-family: var(--font-sans);
  font-size: clamp(2rem, 8vw, 6rem); /* Adjusted for better mobile scaling */
  font-weight: 900;
  line-height: 1.1;
  color: #fff;
  text-transform: uppercase;
  letter-spacing: -0.02em;
  /* Removed white-space: nowrap to allow wrapping on very small screens */
}

.text-accent {
  color: #f59e0b;
}

.preloader-content {
  position: relative;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  width: 100%;
  padding: 0 1rem; /* Added padding for mobile safety */
}

/* Tech Indicator */
.tech-indicator {
  position: relative;
  width: 120px;
  height: 120px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.indicator-ring {
  position: absolute;
  inset: 0;
  border: 2px solid rgba(245, 158, 11, 0.1);
  border-top: 2px solid #f59e0b;
  border-radius: 50%;
}

.preloader-number {
  font-family: var(--font-sans);
  font-size: 1.5rem;
  font-weight: 600;
  color: #f59e0b;
  letter-spacing: -0.05em;
}

/* Status Logs */
.status-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  width: 100%;
  max-width: 300px; /* Made responsive */
}

.status-log-container {
  height: 1.5rem;
  overflow: hidden;
}

.status-log {
  font-family: var(--font-sans);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.25em;
  color: #fff;
  opacity: 0.7;
  text-align: center;
}

.progress-bar-wrap {
  width: 100%;
  height: 2px;
  background: rgba(255,255,255,0.1);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: #f59e0b;
  transition: width 0.1s linear;
}

/* Branding */
.preloader-brand {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  margin-top: 2rem;
}

.brand-name {
  font-family: var(--font-serif);
  font-size: 1.2rem;
  font-weight: 700;
  letter-spacing: 0.2em;
  color: #fff;
}

.brand-tag {
  font-family: var(--font-sans);
  font-size: 0.6rem;
  text-transform: uppercase;
  letter-spacing: 0.4em;
  opacity: 0.4;
  color: #fff;
  text-align: center;
}

/* Screen Wipe */
.screen-wipe {
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: var(--color-background);
  z-index: 5;
}

/* Mobile Responsiveness */
@media (max-width: 768px) {
  .tech-indicator {
    width: 90px;
    height: 90px;
  }
  
  .preloader-number {
    font-size: 1.2rem;
  }
  
  .preloader-mission {
    margin-bottom: 1rem;
  }
  
  .preloader-content {
    gap: 1rem;
  }
}
</style>
