<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import InlineSvg from '~/components/ui/InlineSvg.vue'
import { useStoryMotion } from '~/composables/useStoryMotion'

interface Props {
  illustration?: string
  heading?: string
  subheading?: string
  buttonText?: string
  buttonLink?: string
  bgColor?: string
}

const props = defineProps<Props>()

const PRE_FOOTER_ILLUSTRATION = '/images/footer/cta-frame.svg'
const sectionRef = ref<HTMLElement | null>(null)
const waveFrameRef = ref<HTMLElement | null>(null)
const { prefersReducedMotion } = useStoryMotion()

let ctx: gsap.Context | null = null
let observer: IntersectionObserver | null = null
let cachedSvg: SVGSVGElement | null = null
let isSectionVisible = false
const idleAnims: gsap.core.Animation[] = []

function syncIdlePlayback() {
  const active = isSectionVisible && (typeof document === 'undefined' || !document.hidden)
  idleAnims.forEach(a => (active ? a.resume() : a.pause()))
}

const resolvedIllustration = computed(() => {
  const raw = props.illustration?.trim()
  if (!raw || raw.includes('/images/illustation.svg') || raw.includes('illustrator-layer2.svg')) {
    return PRE_FOOTER_ILLUSTRATION
  }
  return raw
})

const isSvgIllustration = computed(() =>
  resolvedIllustration.value.toLowerCase().split('?')[0]?.endsWith('.svg') ?? false
)

const isWithUsSplit = computed(() => props.heading?.includes('With Us') ?? false)
const headingBeforeWithUs = computed(() => isWithUsSplit.value ? (props.heading ?? '').replace('With Us', '').trim() : (props.heading ?? ''))

const cardBgColor = computed(() => {
  if (
    !props.bgColor ||
    props.bgColor.toLowerCase() === '#f8fafc' ||
    props.bgColor.toLowerCase() === '#ffffff'
  ) {
    return '#20e9d6'
  }
  return props.bgColor
})

function wrapIdsInGroup(svg: SVGSVGElement, groupId: string, ids: string[], anchorId?: string): SVGGElement | null {
  const existing = svg.querySelector(`#${groupId}`) as SVGGElement | null
  if (existing) return existing
  const els = ids.map(id => svg.querySelector(`#${id}`)).filter(Boolean) as Element[]
  if (!els.length) return null
  const anchor = (anchorId ? svg.querySelector(`#${anchorId}`) : null) || els[0]!
  const g = document.createElementNS('http://www.w3.org/2000/svg', 'g')
  g.id = groupId
  anchor.parentNode?.insertBefore(g, anchor)
  els.forEach(el => g.appendChild(el))
  return g
}

function createSvgEl<K extends keyof SVGElementTagNameMap>(
  tag: K,
  attrs: Record<string, string | number>
): SVGElementTagNameMap[K] {
  const el = document.createElementNS('http://www.w3.org/2000/svg', tag)
  Object.entries(attrs).forEach(([k, v]) => el.setAttribute(k, String(v)))
  return el
}

function animateSunRise(svg: SVGSVGElement) {
  const sun = svg.querySelector('#Vector')
  if (!sun || !sectionRef.value) return

  const planetSystem = wrapIdsInGroup(svg, 'cta-planet-system', ['Vector']) || sun
  gsap.fromTo(
    planetSystem,
    { y: 340, scale: 0.92, svgOrigin: '1082 430' },
    {
      y: 0,
      scale: 1,
      ease: 'none',
      scrollTrigger: {
        trigger: sectionRef.value,
        start: 'top 92%',
        end: 'center 58%',
        scrub: 1
      }
    }
  )
}

function setupSaturnDefs(svg: SVGSVGElement) {
  let defs = svg.querySelector('defs')
  if (!defs) {
    defs = createSvgEl('defs', {})
    svg.insertBefore(defs, svg.firstChild)
  }
  if (defs.querySelector('#cta-planet-occluder')) return

  const mask = createSvgEl('mask', { id: 'cta-planet-occluder', maskUnits: 'userSpaceOnUse', x: 0, y: 0, width: 1920, height: 1056.24 })
  mask.appendChild(createSvgEl('rect', { x: 0, y: 0, width: 1920, height: 1056.24, fill: 'white' }))
  mask.appendChild(createSvgEl('circle', { cx: 1082.35, cy: 429.92, r: 331.5, fill: 'black' }))

  const frontClip = createSvgEl('clipPath', { id: 'cta-ring-front-clip' })
  frontClip.appendChild(createSvgEl('rect', { x: 600, y: 219, width: 930, height: 80 }))

  const backClip = createSvgEl('clipPath', { id: 'cta-ring-back-clip' })
  backClip.appendChild(createSvgEl('rect', { x: 600, y: 140, width: 930, height: 79 }))

  defs.append(mask, frontClip, backClip)
}

function createOrbitEllipse(clipId: string) {
  const rot = createSvgEl('g', { transform: 'rotate(-10 1066 219)' })
  const clip = createSvgEl('g', { 'clip-path': `url(#${clipId})` })
  const ellipse = createSvgEl('ellipse', {
    cx: 1066, cy: 219, rx: 432, ry: 42,
    fill: 'none', stroke: '#FFFFFF', 'stroke-width': 5, 'stroke-linecap': 'round', opacity: 0.95
  })
  clip.appendChild(ellipse)
  rot.appendChild(clip)
  return { rot, ellipse }
}

function animateWhiteLines(svg: SVGSVGElement) {
  const orbit = svg.querySelector('#Vector_2')
  const planetSystem = svg.querySelector('#cta-planet-system')
  const sun = svg.querySelector('#Vector')
  if (orbit && planetSystem && sun) {
    setupSaturnDefs(svg)

    // Back arc placed before the planet and masked by its silhouette so it never overlaps the planet face
    const orbitBack = createSvgEl('g', { id: 'cta-orbit-back', mask: 'url(#cta-planet-occluder)' })
    const orbitBackRot = createSvgEl('g', { id: 'cta-orbit-back-rot' })
    const back = createOrbitEllipse('cta-ring-back-clip')
    orbitBackRot.appendChild(back.rot)
    orbitBack.appendChild(orbitBackRot)
    planetSystem.insertBefore(orbitBack, sun)

    // Front arc placed after the planet inside the same planetSystem so both rise together on scroll
    const orbitFront = createSvgEl('g', { id: 'cta-orbit-front' })
    const front = createOrbitEllipse('cta-ring-front-clip')
    orbitFront.append(orbit, front.rot)
    planetSystem.appendChild(orbitFront)

    const orbitLen = front.ellipse.getTotalLength()
    const ellipses = [back.ellipse, front.ellipse]
    gsap.set(ellipses, { strokeDasharray: `${orbitLen * 0.18} ${orbitLen * 0.32}` })
    idleAnims.push(
      gsap.to(ellipses, { strokeDashoffset: -orbitLen, duration: 3.4, repeat: -1, ease: 'none' }),
      gsap.fromTo(
        [orbitBackRot, orbitFront],
        { rotation: -4, y: 8 },
        { rotation: 5, y: -10, svgOrigin: '1082 430', duration: 3.2, repeat: -1, yoyo: true, ease: 'sine.inOut' }
      )
    )
  }

  ;['#Vector_3', '#Vector_4'].forEach((selector, idx) => {
    const line = svg.querySelector(selector) as SVGPathElement | null
    if (!line) return
    gsap.set(line, { opacity: 0.45 })
    const drift = { y: -22, x: idx === 0 ? 16 : -16, duration: 3.0 + idx * 0.3, repeat: -1, yoyo: true, ease: 'sine.inOut' }
    idleAnims.push(gsap.to(line, drift))

    if (typeof line.getTotalLength !== 'function') return
    const pulse = line.cloneNode(true) as SVGPathElement
    pulse.removeAttribute('id')
    pulse.setAttribute('stroke-width', '5.5')
    pulse.setAttribute('stroke-linecap', 'round')
    pulse.setAttribute('opacity', '1')
    line.parentNode?.insertBefore(pulse, line.nextSibling)

    const len = line.getTotalLength()
    const dash = len * 0.34
    gsap.set(pulse, { strokeDasharray: `${dash} ${len * 1.15}`, strokeDashoffset: dash })
    idleAnims.push(
      gsap.to(pulse, { ...drift, strokeDashoffset: -len * 1.05, duration: 2.3 + idx * 0.3 })
    )
  })
}

function animateSparklesAndPlants(svg: SVGSVGElement) {
  const sparkles = ['#Vector_68', '#Vector_69', '#Vector_70', '#Vector_71', '#Vector_72', '#Vector_148']
    .map(sel => svg.querySelector(sel))
    .filter(Boolean) as Element[]
  if (sparkles.length) {
    idleAnims.push(
      gsap.to(sparkles, {
        y: -10,
        scale: 1.22,
        rotation: 18,
        opacity: 0.72,
        transformOrigin: '50% 50%',
        duration: 2.2,
        repeat: -1,
        yoyo: true,
        ease: 'sine.inOut',
        stagger: { each: 0.28, from: 'random' }
      })
    )
  }

  const plants = ['#Vector_65', '#Vector_66', '#Vector_67', '#Group_15', '#Group_17', '#Group_18']
    .map(sel => svg.querySelector(sel))
    .filter(Boolean) as Element[]
  if (plants.length) {
    idleAnims.push(
      gsap.to(plants, {
        rotation: 3.5,
        transformOrigin: '50% 100%',
        duration: 3.2,
        repeat: -1,
        yoyo: true,
        ease: 'sine.inOut',
        stagger: 0.35
      })
    )
  }

  const bubble = svg.querySelector('#Group_11')
  if (bubble) {
    idleAnims.push(
      gsap.to(bubble, {
        y: -8,
        scale: 1.04,
        transformOrigin: '50% 50%',
        duration: 2.4,
        repeat: -1,
        yoyo: true,
        ease: 'sine.inOut'
      })
    )
  }
}

function createLampFlicker(cone: Element | null, bulb: Element | null, onColor: string, delay: number) {
  if (!cone) return
  const targets = [cone, bulb].filter(Boolean) as Element[]
  // ~0.5s power-outage flicker per lamp, staggered so one goes out after the other
  const tl = gsap.timeline({ repeat: -1, repeatDelay: 5.5, delay })
  tl.to(cone, { fill: '#94A3B8', opacity: 0.38, duration: 0.06, ease: 'steps(1)' }, 0)
    .to(targets.slice(1), { fill: '#CBD5E1', duration: 0.06, ease: 'steps(1)' }, 0)
    .to(cone, { fill: onColor, opacity: 0.85, duration: 0.07, ease: 'steps(1)' }, 0.06)
    .to(targets.slice(1), { fill: '#FFFFFF', duration: 0.07, ease: 'steps(1)' }, 0.06)
    .to(cone, { fill: '#94A3B8', opacity: 0.36, duration: 0.06, ease: 'steps(1)' }, 0.13)
    .to(targets.slice(1), { fill: '#CBD5E1', duration: 0.06, ease: 'steps(1)' }, 0.13)
    .to(cone, { fill: onColor, opacity: 1, duration: 0.1, ease: 'power1.out' }, 0.4)
    .to(targets.slice(1), { fill: '#FFFFFF', duration: 0.1, ease: 'power1.out' }, 0.4)
  idleAnims.push(tl)
}

function animateLampOutage(svg: SVGSVGElement) {
  createLampFlicker(svg.querySelector('#Vector_45'), svg.querySelector('#Vector_46'), '#FFA600', 0.8)
  createLampFlicker(svg.querySelector('#Vector_50'), svg.querySelector('#Vector_51'), '#FFBA3B', 3.6)
}

function animatePeople(svg: SVGSVGElement) {
  const parts: Array<{ id: string; ids: string[]; anchorId?: string; rotation: number; y?: number; origin: string; duration: number; delay: number }> = [
    { id: 'cta-p1-upper', ids: ['Vector_170', 'Vector_171', 'Vector_172', 'Vector_173', 'Vector_174', 'Vector_175', 'Vector_176', 'Vector_177'], rotation: 5.5, y: -4, origin: '300 582', duration: 2.4, delay: 0 },
    { id: 'cta-p1-arm', ids: ['Vector_170', 'Vector_171'], rotation: -9, origin: '303 475', duration: 1.8, delay: 0.2 },
    { id: 'cta-p2-upper', ids: ['Vector_152', 'Vector_153', 'Vector_156', 'Vector_157', 'Vector_161', 'Vector_162'], anchorId: 'Vector_161', rotation: -6, y: -3, origin: '618 680', duration: 2.3, delay: 0.4 },
    { id: 'cta-p3-upper', ids: ['Vector_178', 'Vector_179', 'Vector_184', 'Vector_185', 'Vector_186', 'Vector_187', 'Vector_188', 'Vector_189'], anchorId: 'Vector_184', rotation: 5, y: -4, origin: '755 570', duration: 2.5, delay: 0.8 },
    { id: 'cta-p3-arm', ids: ['Vector_178', 'Vector_179'], rotation: 8.5, origin: '742 482', duration: 1.9, delay: 0.3 },
    { id: 'cta-p4-upper', ids: ['Vector_35', 'Vector_37', 'Vector_38', 'Vector_39', 'Vector_40', 'Vector_41', 'Vector_42', 'Vector_43', 'Vector_44'], anchorId: 'Vector_37', rotation: 5.5, y: -3, origin: '1045 612', duration: 2.4, delay: 0.2 },
    { id: 'cta-p4-arm', ids: ['Vector_35', 'Vector_38'], rotation: -10, origin: '1070 548', duration: 1.7, delay: 0.5 },
    { id: 'cta-p5-upper', ids: ['Vector_77', 'Vector_78', 'Vector_79', 'Vector_80', 'Vector_81', 'Vector_82', 'Vector_83', 'Vector_84', 'Vector_85', 'Vector_86'], rotation: -5, y: -4, origin: '1270 560', duration: 2.5, delay: 0.6 },
    { id: 'cta-p5-arm', ids: ['Vector_78', 'Vector_79'], rotation: 10.5, origin: '1258 488', duration: 1.8, delay: 0.1 },
    { id: 'cta-p6-upper', ids: ['Vector_109', 'Vector_110', 'Vector_111', 'Vector_115', 'Vector_116', 'Vector_117'], anchorId: 'Vector_115', rotation: -5, y: -3, origin: '1430 605', duration: 2.6, delay: 1.0 }
  ]

  parts.forEach((p) => {
    const group = wrapIdsInGroup(svg, p.id, p.ids, p.anchorId)
    if (!group) return
    idleAnims.push(
      gsap.to(group, {
        rotation: p.rotation,
        y: p.y ?? 0,
        svgOrigin: p.origin,
        duration: p.duration,
        delay: p.delay,
        repeat: -1,
        yoyo: true,
        ease: 'sine.inOut'
      })
    )
  })
}

function animateSvgPaths(svg: SVGSVGElement) {
  if (prefersReducedMotion()) return
  idleAnims.forEach(a => a.kill())
  idleAnims.length = 0

  animateSunRise(svg)
  animateWhiteLines(svg)
  animateSparklesAndPlants(svg)
  animateLampOutage(svg)
  animatePeople(svg)

  if (waveFrameRef.value) {
    const r = waveFrameRef.value.getBoundingClientRect()
    isSectionVisible = r.bottom > 0 && r.top < window.innerHeight
  }
  syncIdlePlayback()
  ScrollTrigger.refresh()
}

function onSvgLoaded(svg: SVGSVGElement) {
  cachedSvg = svg
  ctx?.add(() => animateSvgPaths(svg))
}

onMounted(() => {
  if (!sectionRef.value) return
  gsap.registerPlugin(ScrollTrigger)
  ctx = gsap.context(() => {
    if (cachedSvg) animateSvgPaths(cachedSvg)
  }, sectionRef.value)

  const targetEl = waveFrameRef.value || sectionRef.value
  if (typeof IntersectionObserver !== 'undefined') {
    observer = new IntersectionObserver(
      ([entry]) => {
        isSectionVisible = Boolean(entry?.isIntersecting)
        syncIdlePlayback()
      },
      { threshold: 0 }
    )
    observer.observe(targetEl)
  } else {
    isSectionVisible = true
  }
  document.addEventListener('visibilitychange', syncIdlePlayback)
})

onUnmounted(() => {
  document.removeEventListener('visibilitychange', syncIdlePlayback)
  observer?.disconnect()
  idleAnims.forEach(a => a.kill())
  idleAnims.length = 0
  ctx?.revert()
})
</script>

<template>
  <section
    id="cta-section"
    ref="sectionRef"
    class="relative z-10 overflow-visible bg-transparent"
  >
    <!-- Figma 1:1018: cta-frame bắt đầu 186px (trên 1920) phía trên đáy Philosophy, đè lên gradient -->
    <div ref="waveFrameRef" class="cta-wave-frame relative w-full overflow-hidden leading-[0] -mt-[5vw] md:-mt-[9.7vw]">
      <div class="w-[135%] -ml-[15.5%] sm:w-[122%] sm:-ml-[10.5%] md:w-full md:ml-0">
        <InlineSvg
          v-if="isSvgIllustration"
          :src="resolvedIllustration"
          alt="Teanis Business Solutions Collaboration"
          class="block h-auto w-full select-none pointer-events-none"
          @loaded="onSvgLoaded"
        />
        <img
          v-else
          :src="resolvedIllustration"
          alt="Teanis Business Solutions Collaboration"
          class="block h-auto w-full select-none object-cover object-bottom pointer-events-none"
          @error="(e: any) => { e.target.src = PRE_FOOTER_ILLUSTRATION }"
        />
      </div>
    </div>

    <!-- CTA card: trên mobile nằm dưới ảnh (không đè lên người/tòa nhà), từ md trở lên chồng mép dưới như Figma -->
    <div
      class="relative z-20 -mt-[2px] md:mt-0 px-[15px] pt-4 pb-0 bg-[linear-gradient(to_bottom,#00D1BC_50%,#0709a2_50%)] md:bg-none md:py-0 md:pointer-events-none md:absolute md:bottom-0 md:left-0 md:right-0 md:translate-y-1/2"
    >
      <div
        class="cta-card-box pointer-events-auto relative mx-auto flex max-w-[1400px] flex-col items-start justify-between gap-8 overflow-hidden rounded-[24px] px-6 py-8 shadow-2xl transition-colors duration-300 sm:flex-row sm:items-center sm:rounded-[32px] sm:px-12 sm:py-12 lg:gap-[56px] lg:px-[100px] lg:py-[72px] md:flex-row md:items-center"
        :style="{ backgroundColor: cardBgColor }"
      >
        <div
          class="pointer-events-none absolute inset-0 overflow-hidden select-none"
          aria-hidden="true"
        >
          <img
            src="/images/footer/cta-frame-overlay.svg"
            alt=""
            class="pointer-events-none absolute bottom-0 right-0 h-full w-full -scale-y-100 rotate-180 object-cover object-right-bottom opacity-70 sm:opacity-100"
          />
        </div>

        <div v-if="heading" class="relative z-10 max-w-3xl">
          <h2 class="text-3xl font-medium tracking-tight text-[#141414] sm:text-4xl lg:text-ds-48">
            <template v-if="isWithUsSplit">
              <span class="block sm:inline">{{ headingBeforeWithUs }}</span>
              <span class="font-medium text-white whitespace-nowrap sm:ml-2">With Us</span>
            </template>
            <template v-else>
              {{ heading }}
            </template>
          </h2>
        </div>

        <div v-if="buttonText && buttonLink" class="relative z-10 shrink-0 self-start">
          <NuxtLink
            :to="buttonLink"
            class="group inline-flex h-[50px] shrink-0 select-none items-center gap-3 rounded-[8px] bg-[#0709a2] py-1 pl-5 pr-1 text-white shadow-md transition-all hover:scale-105 hover:bg-[#050780] active:scale-95 sm:gap-5"
          >
            <span class="text-ds-18 font-normal sm:text-ds-20">{{ buttonText }}</span>
            <span class="flex size-[42px] shrink-0 items-center justify-center rounded-[4px]">
              <img
                src="/images/footer/arrow-up-right.svg"
                alt=""
                class="size-6 transition-transform group-hover:translate-x-0.5 group-hover:-translate-y-0.5"
              />
            </span>
          </NuxtLink>
        </div>
      </div>
    </div>
  </section>
</template>