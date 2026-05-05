<template>
  <section id="features" class="features-section">
    <div class="features-inner">

      <div class="features-header">
        <h2 class="features-title">Core Expertise</h2>
        <p class="features-desc">
          Integrated technological systems operating silently within your architecture to enhance every aspect of daily life.
        </p>
      </div>

      <!-- Expanding Accordion Grid -->
      <div class="features-grid">
        <div
          v-for="(feature, idx) in features"
          :key="idx"
          :data-cursor="'VIEW'"
          :class="['feature-panel', hoveredIndex === idx ? 'panel-expanded' : 'panel-collapsed']"
          @mouseenter="hoveredIndex = idx"
        >
          <!-- Background image -->
          <div class="panel-bg">
            <div class="panel-overlay" />
            <img
              :src="feature.img"
              :alt="feature.title"
              class="panel-img"
              :style="{ transform: hoveredIndex === idx ? 'scale(1)' : 'scale(1.1)' }"
            />
          </div>

          <!-- Content -->
          <div class="panel-content">
            <span class="panel-num">0{{ idx + 1 }}</span>
            <h3 :class="['panel-name', hoveredIndex === idx ? 'name-full' : 'name-shrunk']">
              {{ feature.title }}
            </h3>
            <div :class="['panel-desc-wrap', hoveredIndex === idx ? 'desc-visible' : 'desc-hidden']">
              <p class="panel-desc">{{ feature.desc }}</p>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const features = [
  {
    title: 'Fluid Atmosphere',
    img: 'https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&fit=crop&q=80&w=1200',
    desc: 'Micro-climate zones that adapt continuously to human presence.',
  },
  {
    title: 'Acoustic Resonance',
    img: 'https://images.unsplash.com/photo-1550989460-0adf9ea622e2?auto=format&fit=crop&q=80&w=1200',
    desc: 'Surfaces engineered to emit and absorb sound waves perfectly.',
  },
  {
    title: 'Biorhythmic Light',
    img: 'https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?auto=format&fit=crop&q=80&w=1200',
    desc: 'Illumination that mimics the exact wavelength of the sun.',
  },
  {
    title: 'Neural Biometrics',
    img: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?auto=format&fit=crop&q=80&w=1200',
    desc: 'Frictionless entry via spatial mapping.',
  },
]

const hoveredIndex = ref<number>(0)
</script>

<style scoped>
.features-section {
  padding: clamp(6rem, 10vw, 12rem) 1.5rem;
  background-color: var(--color-background);
  position: relative;
}
@media (min-width: 1024px) { .features-section { padding-left: 3rem; padding-right: 3rem; } }

.features-inner { max-width: 90rem; margin: 0 auto; }

.features-header { margin-bottom: 5rem; }

.features-title {
  font-family: var(--font-serif);
  font-size: clamp(3rem, 6vw, 5rem);
  color: var(--color-foreground);
  margin-bottom: 1.5rem;
  line-height: 1;
}

.features-desc {
  font-family: var(--font-sans);
  color: rgba(42,40,37,0.6);
  max-width: 28rem;
  font-size: clamp(0.85rem, 1vw, 1rem);
  line-height: 1.7;
}

/* Grid */
.features-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  height: auto;
}
@media (min-width: 768px) {
  .features-grid {
    flex-direction: row;
    height: 60vh;
  }
}

.feature-panel {
  position: relative;
  border-radius: 2rem;
  overflow: hidden;
  cursor: none;
  transition: flex 0.7s cubic-bezier(0.76, 0, 0.24, 1);
  min-height: 12rem;
}
.panel-expanded { flex: 3; }
.panel-collapsed { flex: 1; }

/* BG */
.panel-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
.panel-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.2);
  z-index: 10;
  transition: background 0.7s ease;
}
.feature-panel:hover .panel-overlay { background: rgba(0,0,0,0.1); }

.panel-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  position: absolute;
  top: 0; left: 0;
  min-width: 300px;
  transition: transform 1s cubic-bezier(0.76, 0, 0.24, 1);
}

/* Content */
.panel-content {
  position: relative;
  z-index: 20;
  height: 100%;
  padding: 1.5rem 2rem;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  gap: 0.5rem;
}

.panel-num {
  font-family: var(--font-serif);
  font-style: italic;
  color: rgba(255,255,255,0.8);
  font-size: 1.2rem;
}

.panel-name {
  font-family: var(--font-serif);
  font-size: clamp(1.5rem, 2.5vw, 2.5rem);
  color: white;
  white-space: nowrap;
  transition: transform 0.7s cubic-bezier(0.76, 0, 0.24, 1);
  transform-origin: left center;
}
.name-full    { transform: scale(1); }
.name-shrunk  { transform: scale(0.75) translateX(-0.5rem); }

.panel-desc-wrap {
  overflow: hidden;
  transition: max-height 0.7s cubic-bezier(0.76, 0, 0.24, 1),
              opacity   0.7s cubic-bezier(0.76, 0, 0.24, 1),
              margin    0.7s cubic-bezier(0.76, 0, 0.24, 1);
}
.desc-visible { max-height: 6rem; opacity: 1; margin-top: 0.5rem; }
.desc-hidden  { max-height: 0;    opacity: 0; margin-top: 0; }

.panel-desc {
  font-family: var(--font-sans);
  color: rgba(255,255,255,0.8);
  font-size: 0.85rem;
  line-height: 1.6;
  max-width: 20rem;
  white-space: normal;
}
</style>
