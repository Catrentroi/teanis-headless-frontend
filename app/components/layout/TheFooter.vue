<script setup lang="ts">
interface FooterLink {
  label: string
  href: string
  isExternal?: boolean
}

interface WpMenuNode {
  slug?: string
  locations?: string[]
  menuItems?: { nodes?: Array<{ label?: string; url?: string; target?: string }> }
}

const mapMenuItems = (
  nodes: Array<{ label?: string; url?: string; target?: string }> | undefined
): FooterLink[] => {
  if (!nodes?.length) return []
  return nodes
    .filter((n): n is { label: string; url: string; target?: string } => Boolean(n?.label && n?.url))
    .map((n) => {
      const href = n.url.trim()
      const isExternal = n.target === '_blank' || (/^https?:\/\//i.test(href) && !href.includes('headless-landing.local'))
      return {
        label: n.label,
        href: isExternal ? href : (href.replace(/^https?:\/\/[^/]+/, '') || '/'),
        isExternal
      }
    })
}

const { query } = useWpApi()
const { data: footerMenus } = await useAsyncData('footer-menus', () =>
  query<{ menus?: { nodes?: WpMenuNode[] } }>(`
    query GetFooterMenus {
      menus(first: 20) {
        nodes {
          slug
          locations
          menuItems(first: 20) {
            nodes { label url target }
          }
        }
      }
    }
  `).catch(() => ({ menus: { nodes: [] } }))
)

const findMenu = (slug: string, location: string) =>
  footerMenus.value?.menus?.nodes?.find(
    m => m.slug === slug || m.locations?.includes(location)
  )

const companyLinks = computed(() =>
  mapMenuItems(findMenu('footer-company', 'FOOTER_COMPANY')?.menuItems?.nodes)
)

const serviceLinks = computed(() =>
  mapMenuItems(findMenu('footer-services', 'FOOTER_SERVICES')?.menuItems?.nodes)
)

const socialMetaMap = [
  { key: 'facebook', icon: '/images/footer/facebook.svg', iconClass: 'w-[14px] h-auto' },
  { key: 'linkedin', icon: '/images/footer/linkedin.svg', iconClass: 'w-[22px] h-auto' },
  { key: 'youtube', icon: '/images/footer/youtube.svg', iconClass: 'w-[26px] h-auto' }
]

const socialLinks = computed(() => {
  const nodes = findMenu('footer-social', 'FOOTER_SOCIAL')?.menuItems?.nodes
  if (!nodes?.length) return []
  return nodes
    .filter((n): n is { label: string; url: string } => Boolean(n?.label && n?.url))
    .map((n) => {
      const hay = `${n.label} ${n.url}`.toLowerCase()
      const meta = socialMetaMap.find(m => hay.includes(m.key))
      return meta
        ? { name: n.label, href: n.url.trim(), icon: meta.icon, iconClass: meta.iconClass }
        : null
    })
    .filter((item): item is NonNullable<typeof item> => Boolean(item))
})
</script>

<template>
  <footer
    id="site-footer"
    class="relative bg-[#0709a2] text-white pt-12 sm:pt-14 md:pt-48 lg:pt-[200px] pb-12 sm:pb-16 lg:pb-[28px] overflow-hidden"
  >
    <!-- Background overlay / watermark (horizontal_02) -->
    <div
      class="absolute h-[240px] sm:h-[300px] lg:h-[328px] left-0 mix-blend-overlay opacity-25 overflow-hidden top-[200px] sm:top-[250px] lg:top-[294px] w-full pointer-events-none select-none z-0"
      aria-hidden="true"
    >
      <img
        src="/images/footer/horizontal_02.svg"
        alt="Footer watermark background pattern"
        class="w-full h-full object-cover object-left max-w-none"
      />
    </div>

    <!-- Main Footer Container -->
    <div
      class="max-w-[1400px] mx-auto px-[15px] flex flex-col gap-14 sm:gap-20 lg:gap-[91px] relative z-10"
    >
      <!-- Top Section -->
      <div
        class="flex flex-col lg:flex-row justify-between items-start gap-12 sm:gap-16 lg:gap-20 xl:gap-[300px]"
      >
        <!-- Left: Brand, Description & Socials -->
        <div class="flex flex-col items-start max-w-[480px]">
          <!-- Logo -->
          <NuxtLink to="/" class="inline-block" aria-label="Teanis Homepage">
            <img
              src="/images/footer/logo-white.svg"
              alt="Teanis"
              class="h-[36px] w-[140px] object-contain"
            />
          </NuxtLink>

          <!-- Short Description -->
          <p class="mt-3 text-white text-ds-16 font-normal">
            Dẫn đầu trong việc mang đến giải pháp công nghệ đổi mới, bền vững cho khách hàng trên toàn cầu.
          </p>

          <!-- Socials -->
          <div v-if="socialLinks.length" class="mt-8 lg:mt-[40px] flex items-center gap-5 sm:gap-[41px]">
            <a
              v-for="social in socialLinks"
              :key="social.name"
              :href="social.href"
              target="_blank"
              rel="noopener noreferrer"
              :aria-label="social.name"
              class="size-[60px] rounded-[10px] bg-white/20 hover:bg-[#00d1bc] hover:scale-105 active:scale-95 transition-all duration-300 flex items-center justify-center shrink-0 shadow-sm"
            >
              <img
                :src="social.icon"
                :alt="social.name"
                :class="social.iconClass"
              />
            </a>
          </div>
        </div>

        <!-- Right: Navigation Columns (Figma: w: 508px, justify-between) -->
        <div
          class="flex flex-row flex-wrap sm:flex-nowrap items-start justify-between gap-12 sm:gap-20 lg:gap-0 lg:w-[508px] w-full shrink-0"
        >
          <!-- Cột Công ty -->
          <div v-if="companyLinks.length" class="flex flex-col items-start min-w-[130px]">
            <h3 class="text-ds-24 text-[#00d1bc] font-normal mb-2">
              Công ty
            </h3>
            <div class="w-[30px] h-[2px] bg-white/50 rounded-full mb-5"></div>
            <ul class="flex flex-col gap-4">
              <li v-for="item in companyLinks" :key="item.label">
                <a
                  v-if="item.isExternal"
                  :href="item.href"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-ds-18 text-white hover:text-[#00d1bc] transition-colors duration-200"
                >
                  {{ item.label }}
                </a>
                <NuxtLink
                  v-else
                  :to="item.href"
                  class="text-ds-18 text-white hover:text-[#00d1bc] transition-colors duration-200"
                >
                  {{ item.label }}
                </NuxtLink>
              </li>
            </ul>
          </div>

          <!-- Cột Dịch vụ -->
          <div v-if="serviceLinks.length" class="flex flex-col items-start min-w-[180px]">
            <h3 class="text-ds-24 text-[#00d1bc] font-normal mb-2">
              Dịch vụ
            </h3>
            <div class="w-[30px] h-[2px] bg-white/50 rounded-full mb-5"></div>
            <ul class="flex flex-col gap-5">
              <li v-for="item in serviceLinks" :key="item.label">
                <a
                  v-if="item.isExternal"
                  :href="item.href"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-ds-18 text-white hover:text-[#00d1bc] transition-colors duration-200"
                >
                  {{ item.label }}
                </a>
                <NuxtLink
                  v-else
                  :to="item.href"
                  class="text-ds-18 text-white hover:text-[#00d1bc] transition-colors duration-200"
                >
                  {{ item.label }}
                </NuxtLink>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Bottom Bar (Figma: gap 91px from Main Container, no extra top padding) -->
      <div
        class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 text-white text-ds-16 sm:text-ds-18 font-normal"
      >
        <p>
          © 2025. All rights reserved.
        </p>

        <div class="flex items-center gap-8 sm:gap-[55px]">
          <a
            href="#"
            class="hover:text-[#00d1bc] transition-colors duration-200"
          >
            Privacy Policy
          </a>
          <a
            href="#"
            class="hover:text-[#00d1bc] transition-colors duration-200"
          >
            Terms of Service
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>
