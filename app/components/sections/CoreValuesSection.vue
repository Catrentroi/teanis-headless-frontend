<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import { useStoryMotion } from '~/composables/useStoryMotion'

interface ValueCard {
  symbol?: string
  title: string
  desc: string
}

interface Props {
  subtitle?: string
  title?: string
  values?: ValueCard[]
  bgColor?: string
}

const props = defineProps<Props>()

const sectionRef = ref<HTMLElement | null>(null)
const isInteractive = ref(false)
let ctx: gsap.Context | null = null
let wheelTween: gsap.core.Tween | null = null
let audioCtx: AudioContext | null = null
let lastTickTime = 0
let lastTickStep = -1

const playDialTick = () => {
  if (!import.meta.client) return
  try {
    const AudioCtx = window.AudioContext || (window as unknown as { webkitAudioContext: typeof AudioContext }).webkitAudioContext
    if (!AudioCtx) return
    if (!audioCtx) audioCtx = new AudioCtx()
    if (audioCtx.state === 'suspended') {
      audioCtx.resume().catch(() => {})
      return
    }
    const now = audioCtx.currentTime
    const osc = audioCtx.createOscillator()
    const gain = audioCtx.createGain()
    osc.type = 'triangle'
    osc.frequency.setValueAtTime(1450, now)
    osc.frequency.exponentialRampToValueAtTime(320, now + 0.016)
    gain.gain.setValueAtTime(0.075, now)
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.016)
    osc.connect(gain)
    gain.connect(audioCtx.destination)
    osc.start(now)
    osc.stop(now + 0.018)
  } catch {
    // Ignore audio errors when browser blocks autoplay
  }
}

const onCardMove = (e: MouseEvent) => {
  if (!isInteractive.value) return
  const card = e.currentTarget as HTMLElement | null
  if (!card) return
  const rect = card.getBoundingClientRect()
  const nx = (e.clientX - rect.left) / rect.width - 0.5
  const ny = (e.clientY - rect.top) / rect.height - 0.5
  gsap.to(card, {
    transformPerspective: 1200,
    rotateY: nx * 8,
    rotateX: -ny * 8,
    duration: 0.3,
    ease: 'power2.out',
    overwrite: 'auto'
  })
}

const onCardLeave = (e: MouseEvent) => {
  const card = e.currentTarget as HTMLElement | null
  if (!card) return
  gsap.to(card, {
    rotateX: 0,
    rotateY: 0,
    duration: 0.45,
    ease: 'power2.out',
    overwrite: 'auto'
  })
}
const { getHeaderOffset, prefersReducedMotion, revealMaskedLines } = useStoryMotion()

const visualConfigs = [
  { symbol: 'S', bg: '/images/values/card-s.webp', hoverBg: '/images/values/card-s-hover.svg', pad: 'pt-8 xl:pt-16 pl-5 pr-[32%] sm:pl-8 sm:pr-[34%] xl:pl-[40px] xl:pr-[200px] w-full', isDarkHover: true },
  { symbol: 'F', bg: '/images/values/card-f.webp', hoverBg: '/images/values/card-f-hover.svg', pad: 'pt-8 xl:pt-16 pl-[38%] pr-5 sm:pl-[38%] sm:pr-6 xl:pl-[277px] xl:pr-10 w-full', isDarkHover: true },
  { symbol: 'P', bg: '/images/values/card-p.webp', hoverBg: '/images/values/card-p-hover.svg', pad: 'pl-5 pr-[32%] sm:pl-8 sm:pr-[34%] xl:pl-[40px] xl:pr-[200px] w-full', isDarkHover: true },
  { symbol: 'B', bg: '/images/values/card-b.webp', hoverBg: '/images/values/card-b-hover.svg', pad: 'pl-[38%] pr-5 sm:pl-[38%] sm:pr-6 xl:pl-[277px] xl:pr-10 w-full', isDarkHover: false }
]

const cards = computed(() => {
  const list = props.values
  if (!list?.length) return []
  return visualConfigs
    .map((cfg, idx) => {
      const data = list.find(v => v.symbol?.toUpperCase() === cfg.symbol) || list[idx]
      return data ? { ...cfg, ...data } : null
    })
    .filter((c): c is NonNullable<typeof c> => Boolean(c))
})

onMounted(() => {
  if (!sectionRef.value) return
  gsap.registerPlugin(ScrollTrigger)
  ctx = gsap.context(() => {
    revealMaskedLines('.core-values-title', {
      trigger: sectionRef.value,
      start: 'top 82%'
    })

    const wheel = sectionRef.value?.querySelector('.center-arrows-wheel')
    if (wheel) {
      wheelTween = gsap.to(wheel, {
        rotation: 360,
        transformOrigin: '50% 50%',
        repeat: -1,
        duration: 24,
        ease: 'none',
        paused: true
      })
    }

    if (prefersReducedMotion()) {
      isInteractive.value = true
      gsap.set('.center-arrows-wrapper', { scale: 1, opacity: 0.65 })
      return
    }

    const mm = gsap.matchMedia()

    // Mobile & Tablet (< 1024px): Storytelling dẫn dắt Title -> Desc nhẹ nhàng (không Pin)
    mm.add('(max-width: 1023px)', () => {
      isInteractive.value = true
      gsap.set('.core-values-title', { y: 20, opacity: 0 })
      gsap.set('.center-arrows-wrapper', { scale: 0.75, opacity: 0.25 })
      gsap.set('.core-energy-glow', { scale: 0.65, opacity: 0.2 })
      const cardEls = sectionRef.value?.querySelectorAll('.value-card')
      const titleEls = sectionRef.value?.querySelectorAll('.value-card .card-title')
      const descEls = sectionRef.value?.querySelectorAll('.value-card .card-desc')
      if (!cardEls?.length) return

      gsap.set(cardEls, { y: 36, scale: 0.96, opacity: 0 })
      if (titleEls?.length) gsap.set(titleEls, { y: 12, opacity: 0 })
      if (descEls?.length) gsap.set(descEls, { y: 16, opacity: 0 })

      const mobileTl = gsap.timeline({
        scrollTrigger: {
          trigger: '.core-values-stage',
          start: 'top 78%',
          once: true
        }
      })
      mobileTl
        .to('.core-values-title', { y: 0, opacity: 1, duration: 0.5, ease: 'power2.out' }, 0)
        .to('.core-energy-glow', { scale: 0.85, opacity: 0.45, duration: 0.7, ease: 'power2.out' }, 0)
        .to('.center-arrows-wrapper', { scale: 1, opacity: 0.55, duration: 0.75, ease: 'power2.out' }, 0)
        .to(cardEls, { y: 0, scale: 1, opacity: 1, duration: 0.7, stagger: 0.14, ease: 'power2.out', clearProps: 'transform' }, 0.05)
      if (titleEls?.length) {
        mobileTl.to(titleEls, { y: 0, opacity: 1, duration: 0.45, stagger: 0.14, ease: 'power2.out' }, 0.2)
      }
      if (descEls?.length) {
        mobileTl.to(descEls, { y: 0, opacity: 1, duration: 0.5, stagger: 0.14, ease: 'power2.out' }, 0.36)
      }
      wheelTween?.play()
    })

    // Desktop (>= 1024px): Cinematic Depth Tunnel -> Fly-Past -> 2x2 Grand Reveal -> Vortex Exit
    mm.add('(min-width: 1024px)', () => {
      isInteractive.value = false
      const chapters = [
        { sel: '.value-card-s', cx: 52, cy: 54, vx: 175, vy: 90, vrY: 55, vrX: -26 },
        { sel: '.value-card-f', cx: -52, cy: 54, vx: -175, vy: 90, vrY: -55, vrX: -26 },
        { sel: '.value-card-p', cx: 52, cy: -54, vx: 175, vy: -90, vrY: 55, vrX: 26 },
        { sel: '.value-card-b', cx: -52, cy: -54, vx: -175, vy: -90, vrY: -55, vrX: 26 }
      ] as const

      gsap.set('.core-values-title', { y: 20, opacity: 0 })
      gsap.set('.center-arrows-wrapper', { x: '50vw', scale: 1.35, opacity: 0, rotation: -30 })
      gsap.set('.core-energy-glow', { x: '50vw', scale: 0.9, opacity: 0 })
      gsap.set('.core-shockwave-ring', { scale: 0.2, opacity: 0 })
      gsap.set('.value-card .card-title', { y: 10, opacity: 1 })
      gsap.set('.value-card .card-desc', { y: 14, opacity: 1 })
      gsap.set('.value-card-s', { xPercent: 32, yPercent: 105, scale: 0.88, rotation: -4, opacity: 0, zIndex: 20 })
      gsap.set('.value-card-p', { xPercent: 34, yPercent: 18, scale: 0.86, rotation: -5, opacity: 0, zIndex: 19 })
      gsap.set('.value-card-f', { xPercent: -32, yPercent: 105, scale: 0.88, rotation: 4, opacity: 0, zIndex: 18 })
      gsap.set('.value-card-b', { xPercent: -34, yPercent: 18, scale: 0.86, rotation: 5, opacity: 0, zIndex: 17 })

      const tl = gsap.timeline({
        scrollTrigger: {
          trigger: sectionRef.value,
          start: () => `top ${getHeaderOffset(-50)}px`,
          end: '+=4600',
          invalidateOnRefresh: true,
          pin: true,
          pinSpacing: true,
          scrub: 1.5,
          anticipatePin: 1,
          onUpdate: (self) => {
            const p = self.progress
            const inDialTickZone = (p >= 0.18 && p <= 0.28) || (p >= 0.50 && p <= 0.60)
            if (inDialTickZone) {
              const step = Math.floor(p * 110)
              const nowMs = Date.now()
              if (step !== lastTickStep && nowMs - lastTickTime >= 75) {
                lastTickStep = step
                lastTickTime = nowMs
                playDialTick()
              }
            }
            const inRestZone = p >= 0.81 && p < 0.905
            if (inRestZone !== isInteractive.value) {
              isInteractive.value = inRestZone
              if (inRestZone) {
                wheelTween?.play()
                gsap.set('.value-card .card-hover-bg, .value-card .card-title, .value-card .card-desc', {
                  clearProps: 'opacity,color'
                })
              } else {
                wheelTween?.pause()
                gsap.set('.value-card', { rotateX: 0, rotateY: 0 })
              }
            }
          }
        }
      })

      // Phase 1: Nửa vòng xoay 1.5x mép PHẢI -> S vào sát vòng -> S trượt cong lên & fade mượt -> P đẩy lên
      tl.to('.core-values-title', { y: 0, opacity: 1, duration: 0.5, ease: 'power2.out' }, 0)
        .to('.center-arrows-wrapper', { opacity: 0.78, scale: 1.45, rotation: -12, duration: 0.75, ease: 'power2.out' }, 0.05)
        .to('.core-energy-glow', { opacity: 0.5, scale: 1.2, duration: 0.75, ease: 'power2.out' }, 0.05)
        .to('.value-card-s', { xPercent: 22, yPercent: 54, scale: 1.02, rotation: 0, opacity: 1, duration: 0.85, ease: 'power3.out' }, 0.75)
        .to('.value-card-s .card-title, .value-card-s .card-desc', { y: 0, duration: 0.6, ease: 'power2.out' }, 0.85)
        .to('.center-arrows-wrapper', { rotation: 48, duration: 1.2, ease: 'power2.inOut' }, 2.20)
        .to('.value-card-s', { xPercent: 34, yPercent: -30, scale: 0.78, rotation: 5, opacity: 0, duration: 0.8, ease: 'power2.inOut' }, 2.20)
        .to('.value-card-p', { xPercent: 22, yPercent: -54, scale: 1.02, rotation: 0, opacity: 1, duration: 0.9, ease: 'power3.out' }, 2.70)
        .to('.value-card-p .card-title, .value-card-p .card-desc', { y: 0, duration: 0.6, ease: 'power2.out' }, 2.80)

      // Phase 2: P trượt cong lên thoát -> Vòng xoay nhảy sang mép TRÁI -> F -> F trượt cong lên & fade -> B đẩy lên
      tl.to('.value-card-p', { xPercent: 34, yPercent: -120, scale: 0.78, rotation: 5, opacity: 0, duration: 0.7, ease: 'power2.inOut' }, 4.10)
        .to('.center-arrows-wrapper', { x: '-50vw', rotation: -12, duration: 0.8, ease: 'power3.inOut' }, 4.25)
        .to('.core-energy-glow', { x: '-50vw', duration: 0.8, ease: 'power3.inOut' }, 4.25)
        .to('.value-card-f', { xPercent: -22, yPercent: 54, scale: 1.02, rotation: 0, opacity: 1, duration: 0.85, ease: 'power3.out' }, 4.95)
        .to('.value-card-f .card-title, .value-card-f .card-desc', { y: 0, duration: 0.6, ease: 'power2.out' }, 5.05)
        .to('.center-arrows-wrapper', { rotation: -72, duration: 1.2, ease: 'power2.inOut' }, 6.35)
        .to('.value-card-f', { xPercent: -34, yPercent: -30, scale: 0.78, rotation: -5, opacity: 0, duration: 0.8, ease: 'power2.inOut' }, 6.35)
        .to('.value-card-b', { xPercent: -22, yPercent: -54, scale: 1.02, rotation: 0, opacity: 1, duration: 0.9, ease: 'power3.out' }, 6.85)
        .to('.value-card-b .card-title, .value-card-b .card-desc', { y: 0, duration: 0.6, ease: 'power2.out' }, 6.95)

      // Phase 3: Tụ vào trung tâm & thu nhỏ -> Nổ bung thành Grid 2x2
      tl.to('.value-card-b', { xPercent: -34, yPercent: -120, scale: 0.72, rotation: -5, opacity: 0, duration: 0.65, ease: 'power2.inOut' }, 8.15)
        .to('.center-arrows-wrapper', { x: 0, scale: 0.24, rotation: 110, opacity: 0.95, duration: 0.95, ease: 'power2.inOut' }, 8.25)
        .to('.core-energy-glow', { x: 0, scale: 0.35, opacity: 0.85, duration: 0.95, ease: 'power2.inOut' }, 8.25)
      chapters.forEach(c => {
        tl.set(c.sel, { xPercent: c.cx, yPercent: c.cy, scale: 0.18, rotation: 0, opacity: 0 }, 9.15)
      })
      tl.set('.value-card .card-title, .value-card .card-desc', { y: 0, opacity: 1 }, 9.15)
        .fromTo('.core-shockwave-ring', { scale: 0.2, opacity: 0 }, { scale: 1.85, keyframes: { opacity: [0, 0.8, 0] }, duration: 0.75, ease: 'power2.out' }, 9.25)
        .to('.center-arrows-wrapper', { scale: 1, opacity: 0.78, rotation: 225, duration: 0.9, ease: 'power3.out' }, 9.25)
        .to('.core-energy-glow', { scale: 0.9, opacity: 0.55, duration: 0.9, ease: 'power2.out' }, 9.25)
        .to('.value-card', { xPercent: 0, yPercent: 0, scale: 1, rotation: 0, opacity: 1, duration: 0.95, stagger: 0.06, ease: 'back.out(1.2)' }, 9.30)
        .to({}, { duration: 1.2 }, 10.25)

      // Vortex Implosion nối sang giọt nước (Outro giữ nguyên)
      tl.to('.core-values-title', { opacity: 0, y: -24, scale: 0.94, duration: 0.45, ease: 'power2.in' }, 11.45)
        .to('.core-energy-glow', { scale: 1.25, opacity: 0.9, duration: 0.4, ease: 'power2.out' }, 11.45)
        .to('.core-energy-glow', { scale: 0.34, opacity: 0.92, duration: 0.5, ease: 'power2.inOut' }, 11.85)
        .to('.center-arrows-wrapper', { rotation: '+=320', scale: 0.24, opacity: 0.95, duration: 0.95, ease: 'power2.inOut' }, 11.45)
      chapters.forEach(c => {
        tl.to(c.sel, { x: c.vx, y: c.vy, z: -220, rotateY: c.vrY, rotateX: c.vrX, rotation: 24, scale: 0.2, opacity: 0, duration: 0.95, ease: 'power2.inOut' }, 11.45)
      })
      tl.to('.core-values-stage', { y: 70, duration: 0.45, ease: 'power2.out' }, 12.15)

      // Khi CoreValues unpin và trôi lên, hạt nhân rơi xuống mép dưới nối sang giọt nước
      gsap.fromTo(
        '.core-values-parallax-out',
        { y: 0, opacity: 1 },
        {
          y: 180,
          opacity: 0,
          ease: 'none',
          scrollTrigger: {
            trigger: sectionRef.value,
            start: 'bottom 98%',
            end: 'bottom 35%',
            scrub: 0.35,
            invalidateOnRefresh: true
          }
        }
      )
    })
  }, sectionRef.value)
})

onUnmounted(() => {
  wheelTween?.kill()
  ctx?.revert()
  audioCtx?.close().catch(() => {})
  audioCtx = null
})
</script>

<template>
  <section
    id="core-values"
    ref="sectionRef"
    class="py-12 lg:pt-[56px] lg:pb-10 lg:min-h-[calc(100vh-80px)] flex flex-col justify-center relative overflow-hidden transition-colors duration-300"
    :style="{ backgroundColor: bgColor }"
  >
    <div class="max-w-[1400px] mx-auto px-[15px] w-full relative">

      <!-- Section Title (Figma node 1:862)s -->
      <div v-if="title" class="core-values-title relative z-20 text-center mb-7 sm:mb-8 lg:mb-[20px]">
        <h2 class="text-2xl sm:text-3xl lg:text-ds-36 font-bold text-[#141414] tracking-tight">
          {{ title }}
        </h2>
      </div>

      <!-- Wrapper riêng cho parallax-out khi unpin (không xung đột với timeline stage) -->
      <div class="core-values-parallax-out will-change-transform">
      <!-- Container holding center arrows + 4 Cards (Figma node 1:863) -->
      <div class="core-values-stage relative w-full [perspective:1400px]">

        <!-- Energy Core Glow behind center cycle (pure radial gradient, no costly blur filter) -->
        <div
          class="core-energy-glow pointer-events-none select-none absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 w-[360px] h-[360px] sm:w-[500px] sm:h-[500px] lg:w-[620px] lg:h-[620px] rounded-full z-0 opacity-0 will-change-transform"
          style="background: radial-gradient(circle, rgba(7, 9, 162, 0.24) 0%, rgba(56, 189, 248, 0.12) 38%, transparent 70%);"
        />

        <!-- Shockwave Resonance Ring -->
        <div class="absolute inset-0 flex items-center justify-center pointer-events-none select-none z-[6]">
          <div
            class="core-shockwave-ring w-[320px] h-[320px] sm:w-[460px] sm:h-[460px] lg:w-[560px] lg:h-[560px] rounded-full border-2 border-[#0709A2]/45 opacity-0 will-change-transform"
          />
        </div>

        <!-- Background Circular Arrows Cycle (Figma node 1:864) -->
        <div class="center-arrows-wrapper absolute inset-0 flex items-center justify-center pointer-events-none select-none z-0 will-change-transform">
          <img
            src="/images/values/circle-arrows.webp"
            alt="Core Values Cycle"
            class="center-arrows-wheel w-[340px] sm:w-[520px] md:w-[680px] lg:w-[900px] xl:w-full max-w-none aspect-[672/674] object-contain opacity-65"
          />
        </div>

        <!-- 4 Service Cards Grid (Figma node 1:871) -->
        <!-- Exact gap from Figma: gap-x-[31px] gap-y-[23px] -->
        <div
          v-if="cards.length"
          :class="[
            'core-values-grid relative z-10 grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-6 lg:gap-x-[31px] lg:gap-y-[23px] w-full max-w-[1400px] mx-auto',
            { 'is-interactive': isInteractive }
          ]"
        >

          <div
            v-for="card in cards"
            :key="card.symbol"
            :class="[
              'value-card',
              `value-card-${card.symbol?.toLowerCase()}`,
              'group relative w-full aspect-[684/284] flex items-center cursor-pointer will-change-transform'
            ]"
            @mousemove="onCardMove"
            @mouseleave="onCardLeave"
          >
            <!-- Default BG -->
            <img
              :src="card.bg"
              :alt="card.title"
              class="card-default-bg absolute inset-0 w-full h-full object-fill pointer-events-none select-none z-0"
            />

            <!-- Hover BG -->
            <img
              :src="card.hoverBg"
              :alt="`${card.title} Hover`"
              class="card-hover-bg absolute inset-0 w-full h-full object-fill pointer-events-none select-none z-0 opacity-0"
            />

            <!-- Energy Sweep Beam clipped strictly to card silhouette -->
            <div
              class="card-sweep-mask absolute inset-0 pointer-events-none select-none z-[5] overflow-hidden"
              :style="{
                WebkitMaskImage: `url(${card.bg})`,
                maskImage: `url(${card.bg})`,
                WebkitMaskSize: '100% 100%',
                maskSize: '100% 100%',
                WebkitMaskRepeat: 'no-repeat',
                maskRepeat: 'no-repeat'
              }"
            >
              <div
                class="card-sweep absolute inset-y-0 -left-1/3 w-2/3 opacity-0"
                style="background: linear-gradient(108deg, transparent 15%, rgba(255, 255, 255, 0.78) 50%, transparent 85%); transform: skewX(-18deg);"
              />
            </div>

            <!-- Content -->
            <div :class="['relative z-10 flex flex-col gap-1 sm:gap-2 min-w-0', card.pad]">
              <h3 :class="['card-title text-lg sm:text-xl lg:text-2xl xl:text-ds-36 font-bold text-[#141414]', card.isDarkHover ? 'hover-text-light' : 'hover-text-brand']">
                {{ card.title }}
              </h3>
              <p :class="['card-desc text-sm sm:text-ds-16 xl:text-ds-18 font-normal text-[#141414] leading-snug', card.isDarkHover ? 'hover-desc-light' : 'hover-text-brand']">
                {{ card.desc }}
              </p>
            </div>
          </div>

        </div>

      </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
.is-interactive .card-default-bg,
.is-interactive .card-hover-bg {
  transition: opacity 0.3s ease-out;
}
.is-interactive .card-title,
.is-interactive .card-desc {
  transition: color 0.3s ease-out;
}
.is-interactive .value-card:hover .card-default-bg {
  opacity: 0;
}
.is-interactive .value-card:hover .card-hover-bg {
  opacity: 1;
}
.is-interactive .value-card:hover .hover-text-light {
  color: #ffffff;
}
.is-interactive .value-card:hover .hover-desc-light {
  color: rgba(255, 255, 255, 0.9);
}
.is-interactive .value-card:hover .hover-text-brand {
  color: #0709A2;
}
</style>
