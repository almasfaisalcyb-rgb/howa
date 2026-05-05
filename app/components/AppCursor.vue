<template>
  <div
    ref="cursorRef"
    class="howa-cursor"
  >
    <div ref="textRef" class="cursor-label">{{ cursorText }}</div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'

const cursorRef = ref<HTMLDivElement | null>(null)
const textRef   = ref<HTMLDivElement | null>(null)
const cursorText = ref('')

onMounted(() => {
  const cursor = cursorRef.value
  if (!cursor) return

  const xTo = gsap.quickTo(cursor, 'x', { duration: 0.4, ease: 'power3.out' })
  const yTo = gsap.quickTo(cursor, 'y', { duration: 0.4, ease: 'power3.out' })

  const onMouseMove = (e: MouseEvent) => {
    xTo(e.clientX)
    yTo(e.clientY)
  }

  const handleMouseOver = (e: MouseEvent) => {
    const target = e.target as HTMLElement
    const interactable = target.closest('a, button, [data-cursor]')

    if (interactable) {
      const text = interactable.getAttribute('data-cursor') || 'VIEW'
      cursorText.value = text

      gsap.to(cursor, {
        scale: 8, /* Scaled up significantly because base size is a dot */
        backgroundColor: 'var(--color-accent)',
        mixBlendMode: 'normal',
        duration: 0.5,
        ease: 'expo.out',
      })
      gsap.to(textRef.value, {
        opacity: 1,
        scale: 0.125, /* Inverse of scale: 1/8 to keep text size normal */
        duration: 0.3,
        delay: 0.1,
      })
    } else {
      cursorText.value = ''
      gsap.to(cursor, {
        scale: 1,
        backgroundColor: 'var(--color-foreground)',
        mixBlendMode: 'difference',
        duration: 0.5,
        ease: 'expo.out',
      })
      gsap.to(textRef.value, {
        opacity: 0,
        scale: 0,
        duration: 0.2,
      })
    }
  }

  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('mouseover', handleMouseOver)

  onUnmounted(() => {
    window.removeEventListener('mousemove', onMouseMove)
    window.removeEventListener('mouseover', handleMouseOver)
  })
})
</script>

<style scoped>
.howa-cursor {
  position: fixed;
  top: 0; left: 0;
  width: 0.5rem; height: 0.5rem; /* Changed to a dot */
  background-color: var(--color-foreground);
  border-radius: 50%;
  pointer-events: none;
  z-index: 10000;
  transform: translate(-50%, -50%);
  display: flex;
  align-items: center;
  justify-content: center;
  mix-blend-mode: difference;
  will-change: transform;
  box-shadow: 0 4px 20px rgba(0,0,0,0.15);
}

.cursor-label {
  font-family: var(--font-sans);
  color: #fff;
  font-size: 8px; /* Appears larger due to parent scaling, then inversely scaled */
  font-weight: 700;
  letter-spacing: 0.15em;
  opacity: 0;
  transform: scale(0);
  text-align: center;
  text-transform: uppercase;
  white-space: nowrap;
}
</style>
