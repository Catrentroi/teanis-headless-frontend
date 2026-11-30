<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import { useStoryMotion } from '~/composables/useStoryMotion'
import PhilosophyElementsGrid from './PhilosophyElementsGrid.vue'

if (import.meta.client) gsap.registerPlugin(ScrollTrigger)

interface Props {
  subtitle?: string
  title?: string
  intro?: string
  brandLogo?: string
  storyText?: string
  symbolTitle?: string
  symbolDesc?: string
  symbolIcon?: string
  symbolVideo?: string
  closingText?: string
  bgColor?: string
}

const props = defineProps<Props>()

// Hỗ trợ WYSIWYG Editor: Tự động xử lý HTML từ WordPress Editor
const formattedStoryHtml = computed(() => {
  if (!props.storyText) return ''
  // Nếu đã chứa các thẻ HTML (do WYSIWYG sinh ra)
  if (/<(p|br|div|h[1-6]|strong|b)/i.test(props.storyText)) {
    return props.storyText
  }
  // Dự phòng trường hợp là text thuần: tự bọc từng dòng vào thẻ <p>
  return props.storyText
    .split(/\r?\n/)
    .map(line => line.trim())
    .filter(Boolean)
    .map(line => `<p>${line}</p>`)
    .join('')
})

const titleWords = computed(() => (props.title ?? '').trim().split(/\s+/).filter(Boolean))

const sectionRef = ref<HTMLElement | null>(null)
let ctx: gsap.Context | null = null
const { getHeaderOffset, prefersReducedMotion } = useStoryMotion()

const unionShapes = [
  { src: '/images/philosophy/Union.svg', pos: 'left-[calc(50%-860px)] bottom-[950px] lg:bottom-[1050px]' },
  { src: '/images/philosophy/Union-1.svg', pos: 'left-[calc(50%-588px)] bottom-[1100px] lg:bottom-[1200px]' },
  { src: '/images/philosophy/Union-2.svg', pos: 'left-[calc(50%+208px)] bottom-[820px] lg:bottom-[900px]' },
  { src: '/images/philosophy/Union-3.svg', pos: 'left-[calc(50%+480px)] bottom-[980px] lg:bottom-[1060px]' }
]

onMounted(() => {
  if (!sectionRef.value) return
  ctx = gsap.context(() => {
    const { revealMaskedLines } = useStoryMotion()
    // Story & closing text reveal individually when each enters viewport
    sectionRef.value?.querySelectorAll('.philosophy-story-reveal').forEach((el) => {
      revealMaskedLines(el, {
        trigger: el,
        start: 'top 85%'
      })
    })

    // Monogram card & text entrance when scrolling to #monogram-block
    const monogramCard = sectionRef.value?.querySelector('.monogram-card')
    if (monogramCard && !prefersReducedMotion()) {
      gsap.fromTo(
        monogramCard,
        { x: -36, opacity: 0, scale: 0.95 },
        {
          x: 0,
          opacity: 1,
          scale: 1,
          duration: 0.9,
          ease: 'power3.out',
          clearProps: 'transform',
          scrollTrigger: {
            trigger: '#monogram-block',
            start: 'top 80%',
            once: true
          }
        }
      )
    }
    revealMaskedLines('.monogram-text-reveal', {
      trigger: '#monogram-block',
      start: 'top 76%'
    })

    // 1. Water Drop + 3-Step Header Storytelling (80% Subtitle -> Splash & Quote Title -> Final Layout + Description)
    const stageEl = sectionRef.value?.querySelector('.philosophy-intro-stage') as HTMLElement | null
    const subEl = sectionRef.value?.querySelector('.philosophy-subtitle-zoom')
    const titleBoxEl = sectionRef.value?.querySelector('.philosophy-title-quote')
    const wordEls = sectionRef.value?.querySelectorAll('.philosophy-title-word')
    const quoteMarks = sectionRef.value?.querySelectorAll('.philosophy-quote-mark')
    const introEl = sectionRef.value?.querySelector('.philosophy-intro-reveal')
    const impactY = typeof window !== 'undefined' && window.innerWidth < 1024 ? 360 : 480

    gsap.set('.philosophy-cup-bg', {
      transformOrigin: '50% 0%',
      clipPath: 'circle(0% at 50% 0%)',
      scale: 0.96,
      opacity: 0
    })
    gsap.set(['.water-ripple-1', '.water-ripple-2', '.water-ripple-3', '.water-splash-glow'], {
      scale: 0.1,
      opacity: 0
    })

    let hasFlashedColor = false
    const runColorFlashOnce = () => {
      if (hasFlashedColor || !wordEls?.length) return
      hasFlashedColor = true
      gsap.timeline()
        .to(wordEls, { color: '#00d1bc', duration: 0.32, stagger: 0.035, ease: 'sine.inOut' }, 0)
        .to(wordEls, { color: '#0709a2', duration: 0.32, stagger: 0.035, ease: 'sine.inOut' }, 0.28)
        .to(wordEls, { color: '#f97c00', duration: 0.32, stagger: 0.035, ease: 'sine.inOut' }, 0.56)
        .to(wordEls, { color: '#141414', duration: 0.42, stagger: 0.035, ease: 'sine.out', clearProps: 'color' }, 0.86)
    }

    const mm = gsap.matchMedia()

    // Tablet & Desktop (>= 768px): Continuous water-drop entry + Pin stage (zero tween conflict with Lenis)
    mm.add('(min-width: 768px)', () => {
      gsap.set('.water-drop-item', { y: 0, opacity: 1, scale: 1 })

      const entryAnchorEl = stageEl?.parentElement || sectionRef.value
      gsap.fromTo(
        '.water-drop-entry',
        { y: -24, opacity: 0, scale: 0.55 },
        {
          y: 0,
          opacity: 1,
          scale: 1,
          ease: 'none',
          scrollTrigger: {
            trigger: entryAnchorEl,
            start: 'top 72%',
            end: () => `top ${getHeaderOffset(12)}px`,
            scrub: 0.35,
            invalidateOnRefresh: true
          }
        }
      )

      if (!prefersReducedMotion()) {
        if (subEl) gsap.set(subEl, { scale: 2.1, y: 120, opacity: 0 })
        if (titleBoxEl) gsap.set(titleBoxEl, { y: 20 })
        if (wordEls?.length) gsap.set(wordEls, { y: 18, opacity: 0 })
        if (quoteMarks?.length) gsap.set(quoteMarks, { opacity: 0, scale: 0.85 })
        if (introEl) gsap.set(introEl, { y: 24, opacity: 0 })
      }

      const waterTl = gsap.timeline({
        scrollTrigger: {
          trigger: stageEl || sectionRef.value,
          start: () => `top ${getHeaderOffset(12)}px`,
          end: '+=1650',
          pin: stageEl || false,
          pinSpacing: true,
          scrub: 0.35,
          anticipatePin: 1,
          invalidateOnRefresh: true,
          onUpdate: (self) => {
            if (self.progress >= 0.52) runColorFlashOnce()
          }
        }
      })

      // Step 1 (0 -> 0.44): Giọt nước tiếp nối liên tục từ .water-drop-entry; Subtitle ẩn -> hiện to ở giữa
      waterTl.to('.water-drop-item', { y: impactY, duration: 0.44, ease: 'none' }, 0)
      if (subEl && !prefersReducedMotion()) {
        waterTl.to(subEl, { opacity: 1, duration: 0.16, ease: 'power2.out' }, 0.04)
      }

      // Step 2 (0.44 -> 0.76): Giọt nước chạm & tỏa sóng + nền ly loang; Subtitle lùi về trên, Title hiện dạng Quote
      waterTl.to('.water-drop-item', { scaleX: 2.2, scaleY: 0.15, opacity: 0, duration: 0.07, ease: 'power1.out' }, 0.44)
      waterTl.fromTo('.water-splash-glow', { scale: 0.15, opacity: 0.95 }, { scale: 2.4, opacity: 0, duration: 0.25, ease: 'power2.out', immediateRender: false }, 0.43)
      waterTl.fromTo('.water-ripple-1', { scale: 0.1, opacity: 0.85, borderWidth: '2px' }, { scale: 2.6, opacity: 0, borderWidth: '0.5px', duration: 0.3, ease: 'power2.out', immediateRender: false }, 0.44)
      waterTl.fromTo('.water-ripple-2', { scale: 0.1, opacity: 0.65 }, { scale: 3.4, opacity: 0, duration: 0.34, ease: 'power2.out', immediateRender: false }, 0.47)
      waterTl.fromTo('.water-ripple-3', { scale: 0.1, opacity: 0.45 }, { scale: 4.3, opacity: 0, duration: 0.38, ease: 'power2.out', immediateRender: false }, 0.5)
      waterTl.to('.philosophy-cup-bg', { clipPath: 'circle(160% at 50% 0%)', scale: 1, opacity: 1, duration: 0.44, ease: 'power3.inOut' }, 0.46)

      if (!prefersReducedMotion()) {
        if (subEl) waterTl.to(subEl, { scale: 1, y: 0, duration: 0.26, ease: 'power2.inOut' }, 0.44)
        if (quoteMarks?.length) waterTl.to(quoteMarks, { opacity: 0.25, scale: 1, duration: 0.16, ease: 'power2.out' }, 0.46)
        if (wordEls?.length) {
          waterTl.to(wordEls, { y: 0, opacity: 1, duration: 0.16, stagger: 0.01, ease: 'sine.out' }, 0.46)
        }

        // Step 3 (0.72 -> 1.08): Description hiện lên hẳn xong rồi dấu Quote mới mờ dần đi
        if (titleBoxEl) waterTl.to(titleBoxEl, { y: 0, duration: 0.16, ease: 'power2.out' }, 0.72)
        if (introEl) waterTl.to(introEl, { y: 0, opacity: 1, duration: 0.2, ease: 'power2.out' }, 0.76)
        if (quoteMarks?.length) waterTl.to(quoteMarks, { opacity: 0, duration: 0.14, ease: 'power1.out' }, 0.94)
      }
    })

    // Mobile (< 768px): Unpinned smooth sequence
    mm.add('(max-width: 767px)', () => {
      gsap.set('.water-drop-item', { y: 20, opacity: 0, scale: 0.75 })
      const mobileTl = gsap.timeline({
        scrollTrigger: {
          trigger: stageEl || sectionRef.value,
          start: 'top 75%',
          end: '+=650',
          scrub: 1
        }
      })
      mobileTl.to('.water-drop-item', { opacity: 1, scale: 1, duration: 0.12 }, 0)
      mobileTl.to('.water-drop-item', { y: impactY, duration: 0.45, ease: 'none' }, 0)
      mobileTl.to('.water-drop-item', { opacity: 0, duration: 0.08 }, 0.45)
      mobileTl.fromTo('.water-ripple-1', { scale: 0.1, opacity: 0.85 }, { scale: 2.2, opacity: 0, duration: 0.35, immediateRender: false }, 0.45)
      mobileTl.to('.philosophy-cup-bg', { clipPath: 'circle(160% at 50% 0%)', scale: 1, opacity: 1, duration: 0.45 }, 0.48)

      if (!prefersReducedMotion()) {
        if (subEl) gsap.set(subEl, { scale: 1.35, opacity: 0 })
        if (wordEls?.length) gsap.set(wordEls, { y: 16, opacity: 0 })
        if (introEl) gsap.set(introEl, { y: 16, opacity: 0 })

        const mobileHeaderTl = gsap.timeline({
          scrollTrigger: { trigger: stageEl, start: 'top 65%', once: true }
        })
        if (subEl) mobileHeaderTl.to(subEl, { scale: 1, opacity: 1, duration: 0.75, ease: 'power3.out' })
        if (wordEls?.length) {
          mobileHeaderTl.to(wordEls, { y: 0, opacity: 1, duration: 0.55, stagger: 0.04, ease: 'sine.out', onStart: runColorFlashOnce }, '-=0.2')
        }
        if (introEl) mobileHeaderTl.to(introEl, { y: 0, opacity: 1, duration: 0.7, ease: 'power2.out' }, '+=0.15')
      }
    })

    // 2. Monogram background shapes fade in and float along scroll centered in viewport
    const unionEls = sectionRef.value?.querySelectorAll('.monogram-union-shape')
    if (unionEls && unionEls.length > 0) {
      const unionTl = gsap.timeline({
        scrollTrigger: {
          trigger: '#monogram-block',
          start: 'top bottom',
          end: 'bottom 100%',
          scrub: 1.5
        }
      })
      unionEls.forEach((shape, idx) => {
        const yDist = idx % 2 === 0 ? 50 : 35
        unionTl.fromTo(
          shape,
          { opacity: 0, y: yDist, scale: 0.85 },
          { opacity: 1, y: 0, scale: 1, ease: 'power1.inOut', duration: 0.7 },
          idx * 0.1
        )
      })

      if (!prefersReducedMotion()) {
        unionEls.forEach((shape, idx) => {
          gsap.to(shape, {
            y: idx % 2 === 0 ? -25 : -45,
            ease: 'none',
            immediateRender: false,
            scrollTrigger: {
              trigger: '#monogram-block',
              start: 'bottom 30%',
              end: 'bottom top',
              scrub: 1
            }
          })
        })

        // Gentle continuous floating/shake on union shapes & monogram visual after reveal
        const floatTweens: gsap.core.Tween[] = []
        sectionRef.value?.querySelectorAll('.monogram-union-shape img').forEach((img, idx) => {
          floatTweens.push(
            gsap.to(img, {
              x: idx % 2 === 0 ? 5 : -5,
              y: idx % 2 === 0 ? -8 : 8,
              rotation: idx % 2 === 0 ? 2.2 : -2.2,
              duration: 2.6 + idx * 0.35,
              repeat: -1,
              yoyo: true,
              ease: 'sine.inOut',
              paused: true
            })
          )
        })

        const monogramMedia = sectionRef.value?.querySelectorAll('#monogram-block video, #monogram-block img')
        if (monogramMedia && monogramMedia.length > 0) {
          floatTweens.push(
            gsap.to(monogramMedia, {
              y: -7,
              rotation: 0.8,
              duration: 3.1,
              repeat: -1,
              yoyo: true,
              ease: 'sine.inOut',
              paused: true
            })
          )
        }

        const monogramVideo = sectionRef.value?.querySelector('#monogram-block video') as HTMLVideoElement | null
        if (floatTweens.length > 0 || monogramVideo) {
          ScrollTrigger.create({
            trigger: '#monogram-block',
            start: 'top bottom',
            end: 'bottom top',
            onEnter: () => {
              floatTweens.forEach(t => t.play())
              monogramVideo?.play().catch(() => {})
            },
            onEnterBack: () => {
              floatTweens.forEach(t => t.play())
              monogramVideo?.play().catch(() => {})
            },
            onLeave: () => {
              floatTweens.forEach(t => t.pause())
              monogramVideo?.pause()
            },
            onLeaveBack: () => {
              floatTweens.forEach(t => t.pause())
              monogramVideo?.pause()
            }
          })
        }
      }
    }

    // 3. Frame.svg with union shapes fades in smoothly as monogram scrolls past center screen
    const bottomFrame = sectionRef.value?.querySelector('.philosophy-bottom-frame')
    if (bottomFrame) {
      gsap.fromTo(
        bottomFrame,
        { opacity: 0, y: 60 },
        {
          scrollTrigger: {
            trigger: '#monogram-block',
            start: 'top center',
            end: 'bottom 25%',
            scrub: 1.5
          },
          opacity: 1,
          y: 0,
          ease: 'power1.inOut'
        }
      )
    }

    // 4. Vector.svg: protruding root tips sprout in random order when centered in viewport
    const vectorRoot = sectionRef.value?.querySelector('.philosophy-vector-root')
    const tipReveals = sectionRef.value?.querySelectorAll('.vector-tip-reveal')
    if (vectorRoot && tipReveals && tipReveals.length > 0 && !prefersReducedMotion()) {
      gsap.set(tipReveals, { attr: { height: 0 }, opacity: 0 })
      gsap.to(tipReveals, {
        attr: { height: 260 },
        opacity: 1,
        duration: 0.55,
        ease: 'power2.out',
        stagger: {
          amount: 1.15,
          from: 'random'
        },
        scrollTrigger: {
          trigger: vectorRoot,
          start: 'center center',
          refreshPriority: -1,
          once: true
        }
      })
    }

    ScrollTrigger.refresh()
  }, sectionRef.value)
})

onUnmounted(() => {
  ctx?.revert()
})
</script>

<template>
  <section
    id="brand-philosophy"
    ref="sectionRef"
    class="py-12 lg:pt-8 lg:pb-[60px] relative overflow-visible transition-colors duration-300"
    :style="{ backgroundColor: bgColor }"
  >
    <!-- Background Layers (Thứ tự Figma: Frame1 -> Vector -> Union -> Frame) -->
    <div class="philosophy-bg-layers absolute inset-0 z-0 pointer-events-none select-none overflow-hidden">
      <div class="philosophy-cup-bg absolute inset-x-0 top-0 md:top-[1400px] bottom-0 pointer-events-none will-change-[clip-path,transform]">
        <!-- 1. Frame1: Top luminosity texture / wave (1920x1339) with soft top fade -->
        <div
          class="absolute top-0 left-1/2 -translate-x-1/2 w-[1920px] max-w-none h-[1339px] pointer-events-none"
          style="-webkit-mask-image: linear-gradient(to bottom, transparent 0%, black 22%, black 100%); mask-image: linear-gradient(to bottom, transparent 0%, black 22%, black 100%);"
        >
          <img
            src="/images/philosophy/Frame1.svg"
            alt="Luminosity wave texture"
            class="grayscale w-full h-full object-cover object-top mix-blend-luminosity"
          />
        </div>

        <!-- 2. Vector: Mid wave curve (1920x1008) -->
        <div class="philosophy-vector-root absolute top-[520px] lg:top-[650px] left-1/2 -translate-x-1/2 w-[1920px] max-w-none h-[1008px] pointer-events-none">
          <svg
            viewBox="0 0 1920 1008"
            class="w-full h-full"
            aria-label="Mid wave decorative background"
            role="img"
          >
            <defs>
              <mask id="vector-root-mask">
                <!-- Phần thân trên giữ nguyên hiển thị -->
                <rect x="0" y="0" width="1920" height="785" fill="white" />
                <!-- Các phần ngọn rễ nhô ra bên dưới mọc ngẫu nhiên -->
                <rect
                  v-for="i in 20"
                  :key="i"
                  class="vector-tip-reveal"
                  :x="(i - 1) * 96"
                  y="750"
                  width="100"
                  height="260"
                  fill="white"
                />
              </mask>
            </defs>
            <image
              href="/images/philosophy/Vector.svg"
              width="1920"
              height="1008"
              mask="url(#vector-root-mask)"
            />
          </svg>
        </div>
      </div>

      <!-- 3. Union: 4 cụm khối bo góc quanh khu vực Monogram -->
      <div
        v-for="(u, idx) in unionShapes"
        :key="idx"
        :class="['monogram-union-shape hidden md:block absolute w-[340px] lg:w-[408px] h-auto pointer-events-none', u.pos]"
      >
        <img :src="u.src" alt="Teanis geometric shape" class="w-full h-auto object-contain" />
      </div>
    </div>

    <!-- Nền đáy Figma (mốc = đáy section): Frame 1:918 từ -1317 đến -75px, gradient 1:938 từ -614 đến +566px (tràn xuống Pre-Footer) -->
    <div
      class="absolute inset-x-0 bottom-[-566px] h-[1883px] z-0 overflow-hidden pointer-events-none select-none"
      aria-hidden="true"
    >
      <img
        src="/images/philosophy/Frame.svg"
        alt=""
        class="philosophy-bottom-frame absolute top-0 left-1/2 -translate-x-1/2 w-[1860px] h-[1242px] max-w-none"
      />
      <img
        src="/images/philosophy/overlay-gradient.png"
        alt=""
        class="absolute top-[703px] left-1/2 -translate-x-1/2 w-[1920px] h-[1180px] max-w-none"
      />
    </div>

    <div class="max-w-[1400px] mx-auto px-[15px] w-full relative z-10">

      <!-- Pinned Intro Stage: Water Drop + 3-Step Storytelling Header -->
      <div class="philosophy-intro-stage relative min-h-[380px] sm:min-h-[460px] lg:min-h-[640px] flex flex-col items-center justify-center mb-8 lg:mb-[100px]">
        <!-- Water Drop & Ripples pinned inside stage -->
        <div
          class="water-drop-effect-wrapper absolute inset-0 z-0 pointer-events-none select-none"
          style="overflow-x: clip; overflow-y: visible;"
          aria-hidden="true"
        >
          <div class="absolute inset-x-0 top-0 flex justify-center pointer-events-none">
            <div class="water-drop-entry pointer-events-none will-change-transform">
              <div class="water-drop-item pointer-events-none will-change-transform">
                <svg width="40" height="56" viewBox="0 0 40 56" fill="none" xmlns="http://www.w3.org/2000/svg" class="drop-shadow-[0_4px_16px_rgba(113,113,122,0.35)]">
                  <path d="M20 0C20 0 0 28 0 38C0 47.941 8.954 56 20 56C31.046 56 40 47.941 40 38C40 28 20 0 20 0Z" fill="url(#water_drop_grad)" stroke="rgba(255, 255, 255, 0.7)" stroke-width="0.8" />
                  <ellipse cx="14" cy="34" rx="4.5" ry="8" fill="white" fill-opacity="0.65" transform="rotate(-18 14 34)" />
                  <defs>
                    <linearGradient id="water_drop_grad" x1="20" y1="0" x2="20" y2="56" gradientUnits="userSpaceOnUse">
                      <stop stop-color="#FFFFFF" stop-opacity="0.95" />
                      <stop offset="0.4" stop-color="#E4E4E7" stop-opacity="0.9" />
                      <stop offset="0.85" stop-color="#A1A1AA" stop-opacity="0.85" />
                      <stop offset="1" stop-color="#71717A" stop-opacity="0.95" />
                    </linearGradient>
                  </defs>
                </svg>
              </div>
            </div>
          </div>
          <div class="water-ripples-container absolute top-[360px] lg:top-[480px] left-1/2 -translate-x-1/2 -translate-y-1/2 flex items-center justify-center">
            <div
              class="water-splash-glow absolute w-64 h-32 rounded-[100%]"
              style="background: radial-gradient(ellipse, rgba(255,255,255,0.9) 0%, rgba(161,161,170,0.28) 45%, transparent 72%);"
            ></div>
            <div class="water-ripple water-ripple-1 absolute w-[360px] h-[120px] rounded-[100%] border-2 border-[#71717A]/75"></div>
            <div class="water-ripple water-ripple-2 absolute w-[540px] h-[180px] rounded-[100%] border border-[#A1A1AA]/55"></div>
            <div class="water-ripple water-ripple-3 absolute w-[720px] h-[240px] rounded-[100%] border border-[#D4D4D8]/40"></div>
          </div>
        </div>

        <!-- Header: Subtitle (80% center -> top) + Title (Quote -> h2) + Intro -->
        <div class="philosophy-header relative z-10 flex flex-col items-center text-center w-full">
          <div v-if="subtitle || title" class="philosophy-subtitle-zoom flex items-center justify-center gap-2.5 mb-5 lg:mb-[80px] origin-center">
            <img
              src="/images/philosophy/dot-shape.svg"
              alt="Icon"
              class="w-6 h-6.5 object-contain shrink-0"
            />
            <span class="text-ds-20 sm:text-ds-24 font-bold text-[#141414] tracking-tight">
              {{ subtitle || title }}
            </span>
          </div>

          <div v-if="title && subtitle" class="philosophy-title-quote relative w-[92%] sm:w-[90%] mx-auto mb-6 lg:mb-10">
            <span aria-hidden="true" class="philosophy-quote-mark hidden md:block absolute -left-8 -top-6 text-7xl font-serif text-[#00d1bc] leading-none select-none opacity-0">“</span>
            <h2 class="text-2xl sm:text-3xl lg:text-ds-36 font-semibold text-[#141414] leading-[1.45]">
              <span
                v-for="(word, idx) in titleWords"
                :key="idx"
                class="philosophy-title-word inline-block mr-[0.26em] last:mr-0"
              >
                {{ word }}
              </span>
            </h2>
            <span aria-hidden="true" class="philosophy-quote-mark hidden md:block absolute -right-8 -bottom-10 text-7xl font-serif text-[#00d1bc] leading-none select-none opacity-0">”</span>
          </div>

          <p
            v-if="intro"
            class="philosophy-intro-reveal text-[#141414] text-ds-16 lg:text-ds-18 font-normal max-w-full mx-auto whitespace-pre-line text-center"
          >
            {{ intro }}
          </p>
        </div>
      </div>

      <!-- 4 Thẻ Nguyên Tố (Local SVG Cards + GSAP Interactive Animation) -->
      <PhilosophyElementsGrid />



      <!-- Logo Teanis lớn ở giữa -->
      <div v-if="brandLogo" class="w-full flex items-center justify-center my-[5rem] sm:mb-12 lg:mb-[260px]">
        <img
          :src="brandLogo"
          alt="Teanis Brand Logo"
          class="w-full max-w-[500px] sm:max-w-[700px] lg:max-w-[888px] h-auto object-contain select-none pointer-events-none"
          @error="(e: any) => { e.target.src = '/images/philosophy/teanis-brand-logo.svg' }"
        />
      </div>

      <!-- Câu chuyện diễn giải (Figma 1:1005 — 20px/34px, chữ nhấn mạnh màu #0709a2) -->
      <div
        v-if="formattedStoryHtml"
        class="philosophy-story-reveal max-w-full mx-auto text-[#141414] text-ds-16 sm:text-[20px] sm:leading-[34px] font-normal mb-5 text-left [&_p]:mb-5 [&_p:last-child]:mb-0 [&_strong]:font-semibold [&_b]:font-semibold [&_strong]:text-[#0709a2] [&_b]:text-[#0709a2] [&_h3]:text-[#0709a2] [&_h3]:text-ds-24 [&_h3]:font-semibold [&_h4]:text-[#0709a2] [&_h4]:text-ds-24 [&_h4]:font-semibold"
        v-html="formattedStoryHtml"
      />

      <!-- Khối Monogram & Hệ giá trị (Figma 1:1006 — p: 100px, gap: 116px) -->
      <div
        v-if="symbolVideo || symbolIcon || symbolTitle || symbolDesc"
        id="monogram-block"
        class="w-full mx-auto flex flex-col lg:flex-row gap-8 lg:gap-16 xl:gap-[116px] items-center justify-between py-8 lg:p-[100px] lg:mb-[20px]"
      >
        <!-- Khối hộp icon Monogram (Trái) -->
        <div
          v-if="symbolVideo || symbolIcon"
          class="monogram-card bg-[#b0f3eb] rounded-[32px] sm:rounded-[40px] size-[280px] sm:size-[380px] lg:size-[460px] xl:size-[500px] shrink-0 flex items-center justify-center p-8 select-none overflow-hidden"
        >
          <video
            v-if="symbolVideo"
            :src="symbolVideo"
            :poster="symbolIcon || undefined"
            class="w-full h-full max-w-[300px] max-h-[444px] object-contain"
            autoplay
            loop
            muted
            playsinline
            disablepictureinpicture
          />
          <img
            v-else
            :src="symbolIcon"
            alt="Monogram Symbol"
            class="w-full h-full max-w-[300px] max-h-[444px] object-contain"
            @error="(e: any) => { e.target.src = '/images/philosophy/monogram-symbol.svg' }"
          />
        </div>

        <!-- Text Monogram (Phải — Figma 1:1010: gap 16px) -->
        <div class="flex-1 flex flex-col gap-4 text-left">
          <h3
            v-if="symbolTitle"
            class="monogram-text-reveal text-2xl sm:text-3xl lg:text-ds-36 font-semibold text-[#141414]"
          >
            {{ symbolTitle }}
          </h3>
          <p
            v-if="symbolDesc"
            class="monogram-text-reveal text-[#141414] text-ds-16 lg:text-ds-18 font-normal"
          >
            {{ symbolDesc }}
          </p>
        </div>
      </div>

      <!-- Đoạn text kết luận (Dưới khối Monogram) -->
      <div v-if="closingText" class="philosophy-story-reveal max-w-full mx-auto text-center">
        <p class="text-[#141414] text-ds-16 lg:text-ds-18 font-normal">
          {{ closingText }}
        </p>
      </div>

      <!-- Slogan kết luận cố định bằng code từ local (Figma 1:1015 — py: 60px) -->
      <div class="py-12 pb-6 lg:py-[60px] text-center select-none lg:pb-[100px]">
        <p class="text-3xl sm:text-5xl lg:text-ds-82 font-normal uppercase">
          <span class="text-[#141414]">SHAPE UP FOR <span class="text-[#00D1BC]">GROWTH</span></span>
        </p>
      </div>

    </div>
  </section>
</template>
