<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'

const dotRef = ref<HTMLElement | null>(null)
const ringRef = ref<HTMLElement | null>(null)

let ctx: gsap.Context | null = null
let cleanupEvents: (() => void) | null = null

const INTERACTIVE_SELECTOR = 'a, button, [role="button"], .cursor-pointer, summary, label[for], h1, h2'
const HIDDEN_SELECTOR = 'input, textarea, select, [contenteditable="true"], iframe'

onMounted(() => {
  if (!import.meta.client || !dotRef.value || !ringRef.value) return

  const dot = dotRef.value
  const ring = ringRef.value
  const hasMouseLikePointer = window.matchMedia('(any-pointer: fine)').matches
  if (hasMouseLikePointer) {
    document.documentElement.classList.add('has-custom-cursor')
  }

  let isVisible = false
  let isHovered = false
  let isSuppressed = false

  ctx = gsap.context(() => {
    gsap.set(dot, { xPercent: -50, yPercent: -50, opacity: 0, scale: 0.35 })
    gsap.set(ring, { xPercent: -50, yPercent: -50, opacity: 0, scale: 0.7 })

    const dotX = gsap.quickTo(dot, 'x', { duration: 0.08, ease: 'power3.out' })
    const dotY = gsap.quickTo(dot, 'y', { duration: 0.08, ease: 'power3.out' })
    const ringX = gsap.quickTo(ring, 'x', { duration: 0.45, ease: 'power3.out' })
    const ringY = gsap.quickTo(ring, 'y', { duration: 0.45, ease: 'power3.out' })

    const applyVisualState = (pressed = false) => {
      if (!isVisible || isSuppressed) {
        gsap.to([dot, ring], { opacity: 0, duration: 0.18, ease: 'power2.out', overwrite: 'auto' })
        return
      }
      const ringScale = pressed ? (isHovered ? 0.82 : 0.58) : (isHovered ? 0.97 : 0.7)
      const dotScale = pressed ? (isHovered ? 0.8 : 0.28) : (isHovered ? 0.95 : 0.35)

      gsap.to(ring, {
        opacity: 1,
        scale: ringScale,
        duration: pressed ? 0.12 : 0.25,
        ease: 'power2.out',
        overwrite: 'auto'
      })
      gsap.to(dot, {
        opacity: 1,
        scale: dotScale,
        duration: pressed ? 0.12 : 0.25,
        ease: 'power2.out',
        overwrite: 'auto'
      })
    }

    const syncTarget = (target: EventTarget | null, force = false) => {
      const el = target instanceof Element ? target : null
      const nextSuppressed = Boolean(el?.closest(HIDDEN_SELECTOR))
      const nextHovered = !nextSuppressed && Boolean(el?.closest(INTERACTIVE_SELECTOR))

      if (!force && nextSuppressed === isSuppressed && nextHovered === isHovered) {
        return
      }
      isSuppressed = nextSuppressed
      isHovered = nextHovered
      applyVisualState(false)
    }

    const onPointerMove = (e: PointerEvent) => {
      if (e.pointerType === 'touch') {
        document.documentElement.classList.remove('has-custom-cursor')
        if (isVisible) {
          isVisible = false
          applyVisualState(false)
        }
        return
      }

      document.documentElement.classList.add('has-custom-cursor')

      const firstMove = !isVisible
      if (firstMove) {
        isVisible = true
        gsap.set([dot, ring], { x: e.clientX, y: e.clientY })
      } else {
        dotX(e.clientX)
        dotY(e.clientY)
        ringX(e.clientX)
        ringY(e.clientY)
      }
      syncTarget(e.target, firstMove)
    }

    const onPointerDown = () => {
      if (isVisible && !isSuppressed) applyVisualState(true)
    }
    const onPointerUp = () => {
      if (isVisible && !isSuppressed) applyVisualState(false)
    }
    const onMouseLeave = () => {
      isVisible = false
      applyVisualState(false)
    }

    window.addEventListener('pointermove', onPointerMove, { passive: true })
    window.addEventListener('pointerdown', onPointerDown, { passive: true })
    window.addEventListener('pointerup', onPointerUp, { passive: true })
    document.addEventListener('mouseleave', onMouseLeave)

    cleanupEvents = () => {
      window.removeEventListener('pointermove', onPointerMove)
      window.removeEventListener('pointerdown', onPointerDown)
      window.removeEventListener('pointerup', onPointerUp)
      document.removeEventListener('mouseleave', onMouseLeave)
    }
  })
})

onUnmounted(() => {
  cleanupEvents?.()
  ctx?.revert()
  if (import.meta.client) {
    document.documentElement.classList.remove('has-custom-cursor')
  }
})
</script>

<template>
  <svg
    ref="ringRef"
    viewBox="0 0 60 60"
    shape-rendering="geometricPrecision"
    class="fixed top-0 left-0 z-[10000] pointer-events-none w-[60px] h-[60px] mix-blend-difference will-change-transform opacity-0"
    aria-hidden="true"
  >
    <circle cx="30" cy="30" r="28" fill="none" stroke="#FF2E43" stroke-width="1.5" />
  </svg>
  <svg
    ref="dotRef"
    viewBox="0 0 40 40"
    shape-rendering="geometricPrecision"
    class="fixed top-0 left-0 z-[10000] pointer-events-none w-[40px] h-[40px] mix-blend-difference will-change-transform opacity-0"
    aria-hidden="true"
  >
    <circle cx="20" cy="20" r="19" fill="#FF2E43" />
  </svg>
</template>
