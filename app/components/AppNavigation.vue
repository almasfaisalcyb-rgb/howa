<template>
  <nav ref="navRef" class="howa-nav">
    <!-- Ambient Audio Track -->
    <audio ref="audioRef" loop crossorigin="anonymous">
      <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-15.mp3" type="audio/mpeg">
    </audio>

    <!-- Logo -->
    <div ref="logoRef" class="nav-logo">
      <a href="#" data-cursor="HOME" class="logo-link">Howa.</a>
    </div>

    <!-- Expandable Navigation Pill -->
    <div class="nav-menu-wrapper">
      <div class="nav-links-wrap" ref="linksWrapRef">
        <div class="nav-links" ref="linksRef">
          <a
            v-for="link in links"
            :key="link"
            :href="'#' + link.toLowerCase()"
            data-cursor="EXPLORE"
            class="nav-item"
          >
            <span class="nav-item-text">{{ link }}</span>
          </a>
        </div>
      </div>

      <!-- Sound Toggle -->
      <button 
        class="nav-sound" 
        data-cursor="CLICK" 
        @click="toggleSound"
      >
        <div class="sound-bars">
          <span class="bar" :class="{ playing: isPlaying }"></span>
          <span class="bar" :class="{ playing: isPlaying }" style="animation-delay: 0.2s"></span>
          <span class="bar" :class="{ playing: isPlaying }" style="animation-delay: 0.4s"></span>
        </div>
        <span class="sound-text">Sound</span>
      </button>

      <!-- Toggle Button -->
      <button 
        class="nav-toggle" 
        data-cursor="CLICK" 
        @click="toggleNav"
      >
        <div class="toggle-text-wrap">
          <span class="btn-text" :class="{ 'slide-up': isOpen }">Menu</span>
          <span class="btn-text btn-text-close" :class="{ 'slide-up': isOpen }">Close</span>
        </div>
      </button>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick } from 'vue'
import gsap from 'gsap'

const navRef = ref<HTMLElement | null>(null)
const logoRef = ref<HTMLDivElement | null>(null)
const linksWrapRef = ref<HTMLElement | null>(null)
const linksRef = ref<HTMLElement | null>(null)
const audioRef = ref<HTMLAudioElement | null>(null)

const isOpen = ref(false)
const isPlaying = ref(false)

const links = [
  'Philosophy',
  'Vision',
  'Showcase',
  'Features',
  'Intelligence',
  'Contact'
]

onMounted(() => {
  gsap.fromTo(navRef.value,
    { y: -50, opacity: 0 },
    { y: 0, opacity: 1, duration: 1.5, ease: 'expo.out', delay: 2.5 }
  )
})

const toggleSound = () => {
  if (!audioRef.value) return
  
  if (isPlaying.value) {
    audioRef.value.pause()
  } else {
    audioRef.value.volume = 0
    const playPromise = audioRef.value.play()
    
    if (playPromise !== undefined) {
      playPromise.then(() => {
        gsap.to(audioRef.value, { volume: 0.5, duration: 2 })
      }).catch(error => {
        console.error("Playback failed:", error)
      })
    }
  }
  
  isPlaying.value = !isPlaying.value
}

const toggleNav = async () => {
  isOpen.value = !isOpen.value
  
  await nextTick()
  
  if (!linksWrapRef.value || !linksRef.value) return
  
  const wrap = linksWrapRef.value
  
  if (isOpen.value) {
    gsap.set(wrap, { width: 'auto' })
    const targetWidth = wrap.offsetWidth
    gsap.set(wrap, { width: 0 })
    
    gsap.to(wrap, {
      width: targetWidth,
      duration: 0.8,
      ease: 'expo.inOut',
      onComplete: () => {
        gsap.set(wrap, { width: 'auto' })
      }
    })
    
    gsap.fromTo('.nav-item-text', 
      { opacity: 0, y: 15 },
      { 
        opacity: 1, 
        y: 0, 
        duration: 0.6, 
        stagger: 0.04, 
        ease: 'power2.out', 
        delay: 0.3 
      }
    )
  } else {
    gsap.to('.nav-item-text', {
      opacity: 0,
      y: -10,
      duration: 0.3,
      stagger: 0.02,
      ease: 'power2.in'
    })
    
    gsap.to(wrap, {
      width: 0,
      duration: 0.8,
      ease: 'expo.inOut',
      delay: 0.2
    })
  }
}
</script>

<style scoped>
.howa-nav {
  position: fixed;
  top: 0; 
  left: 0;
  width: 100%;
  z-index: 100;
  padding: 2rem 3rem;
  display: flex;
  justify-content: space-between;
  align-items: center; /* Aligned center for the pill */
  mix-blend-mode: difference;
  color: white;
  pointer-events: none;
}

.nav-logo { 
  pointer-events: auto; 
}

.logo-link {
  font-family: var(--font-serif);
  font-size: clamp(1.6rem, 2.5vw, 2.2rem);
  font-style: italic;
  font-weight: 500;
  letter-spacing: -0.02em;
  color: inherit;
  text-decoration: none;
  opacity: 1;
  transition: opacity 0.3s ease;
}

.logo-link:hover { 
  opacity: 0.7; 
}

/* Expandable Pill Menu */
.nav-menu-wrapper {
  display: flex;
  align-items: center;
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 99px;
  padding: 4px;
  pointer-events: auto;
  transition: border-color 0.3s ease;
}

.nav-menu-wrapper:hover {
  border-color: rgba(255, 255, 255, 0.4);
}

.nav-links-wrap {
  width: 0; /* Hidden by default */
  overflow: hidden;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 2rem;
  padding: 0 2rem 0 1.5rem;
  white-space: nowrap;
}

.nav-item {
  color: white;
  text-decoration: none;
  font-family: var(--font-sans);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  position: relative;
  overflow: hidden;
}

.nav-item-text {
  display: inline-block;
  opacity: 0; /* Managed by GSAP */
  transition: color 0.3s ease;
}

.nav-item:hover .nav-item-text {
  color: var(--color-accent);
}

/* Sound Toggle */
.nav-sound {
  height: 2.5rem;
  padding: 0 1.2rem;
  border-radius: 99px;
  border: none;
  background: transparent;
  color: white;
  font-family: var(--font-sans);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.6rem;
  transition: opacity 0.3s ease;
}

.nav-sound:hover {
  opacity: 0.7;
}

.sound-bars {
  display: flex;
  align-items: flex-end;
  gap: 2px;
  height: 10px;
}

.bar {
  width: 2px;
  height: 2px; /* Default height when off */
  background-color: currentColor;
  border-radius: 2px;
  transition: height 0.3s ease;
}

.bar.playing {
  animation: eq 1s ease-in-out infinite alternate;
}

@keyframes eq {
  0% { height: 2px; }
  100% { height: 10px; }
}

.sound-text {
  margin-top: 1px;
}

/* Toggle Button */
.nav-toggle {
  height: 2.5rem;
  padding: 0 1.5rem;
  border-radius: 99px;
  border: none;
  background: white;
  color: black;
  font-family: var(--font-sans);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  font-weight: 600;
  cursor: pointer;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s cubic-bezier(0.23, 1, 0.32, 1);
}

.nav-toggle:hover {
  transform: scale(0.95);
}

.toggle-text-wrap {
  position: relative;
  height: 1.2rem; /* Explicit height for sliding effect */
  width: 3rem; /* Explicit width to prevent jitter */
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.btn-text {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 1.2rem;
  width: 100%;
  transition: transform 0.5s cubic-bezier(0.83, 0, 0.17, 1);
}

.btn-text-close {
  position: absolute;
  top: 100%;
  left: 0;
  width: 100%;
  text-align: center;
}

.slide-up {
  transform: translateY(-100%);
}

/* Mobile Responsiveness */
@media (max-width: 768px) {
  .howa-nav {
    padding: 1.5rem 1.5rem;
  }

  .nav-sound {
    padding: 0 0.8rem;
    gap: 0.4rem;
  }

  .sound-text {
    display: none; /* Hide 'Sound' text on mobile to save space */
  }

  .nav-links {
    gap: 1rem;
    padding: 0 1rem 0 0.5rem;
  }

  .nav-item {
    font-size: 0.6rem;
  }

  .nav-toggle {
    padding: 0 1rem;
  }
}
</style>
