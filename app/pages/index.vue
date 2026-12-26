<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  defineLocalBusiness, 
  useSchemaOrg, 
  defineWebPage, 
  defineWebSite,
  defineQuestion,
  defineAnswer
} from '#imports'

/**
 * BRAND CONFIGURATION
 * Industry: Roofing & Solar Construction
 * Palette: Trustworthy Professional Blue
 */
const brand = {
  primary: '#0284c7', // Sky 600
  dark: '#0369a1',    // Sky 700
  soft: '#f0f9ff',    // Sky 50
  ink: '#075985',     // Sky 800
}

// 1. DATA FETCHING
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive normalization helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Single data source with computed normalization
const b = computed(() => {
  const d = live.value || {}
  return {
    title: cleanString(d.title) || 'Petersen Dean Inc.',
    category: cleanString(d.category) || 'Construction Company',
    categories: safeArray<string>(d.categories),
    description: cleanString(d.description),
    phone: cleanString(d.phone),
    website: cleanString(d.web_site),
    address: cleanString(d.address),
    complete_address: d.complete_address || {},
    latitude: safeNumber(d.latitude),
    longitude: safeNumber(d.longitude ?? d.longtitude),
    rating: safeNumber(d.review_rating),
    reviewCount: safeNumber(d.review_count),
    reviews: safeArray<any>(d.user_reviews),
    images: safeArray<string>(d.images),
    thumbnail: cleanString(d.thumbnail),
    hours: d.open_hours || {},
    timezone: cleanString(d.timezone) || 'America/Los_Angeles',
    about: safeArray<any>(d.about),
  }
})

// 2. SEO & META
const pageTitle = computed(() => {
  const city = cleanString(b.value.complete_address?.city)
  return city ? `${b.value.title} | ${b.value.category} in ${city}` : `${b.value.title} | ${b.value.category}`
})

const pageDesc = computed(() => {
  const city = cleanString(b.value.complete_address?.city)
  const services = 'roofing, solar panel installation, and battery storage solutions'
  return b.value.description || `Professional ${b.value.category} serving ${city || 'the local area'}. Specializing in ${services}. View reviews and contact us today.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// 3. STRUCTURED DATA
useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: b.value.title }),
  defineLocalBusiness({
    '@type': 'HomeAndConstructionBusiness',
    name: b.value.title,
    image: b.value.thumbnail || 'https://images.unsplash.com/photo-1613665813446-82a78c468a1d?auto=format&fit=crop&q=80&w=1200',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressRegion: b.value.complete_address?.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country || 'US',
    },
    geo: b.value.latitude && b.value.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude,
    } : undefined,
    telephone: b.value.phone,
    url: b.value.website,
    priceRange: '$$$',
    aggregateRating: b.value.rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount,
    } : undefined,
  })
])

// 4. UI STATE
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '', // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const date = new Date()
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone })
    todayDay.value = formatter.format(date)
  } catch {
    todayDay.value = days[new Date().getDay()]
  }
})

// 5. ACTIONS
const handleContact = () => {
  if (form.value.website) {
    contactStatus.value = 'success'
    return
  }
  
  if (!form.value.name || !form.value.email || !form.value.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const mailtoUrl = `mailto:?to=&subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 1000)
}

const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' },
]

const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  // Deduplicate and filter
  const unique = Array.from(new Set(imgs)).filter(i => i && typeof i === 'string')
  return unique.slice(0, 9)
})

const featuredReview = computed(() => {
  // Find the highest rated review if available
  return b.value.reviews.find(r => r.Rating >= 4) || b.value.reviews[0]
})

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink) scroll-smooth"
    :style="{
      '--brand': brand.primary,
      '--brand-dark': brand.dark,
      '--brand-soft': brand.soft,
      '--brand-ink': brand.ink,
    }"
  >
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 sm:h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <span class="text-xl sm:text-2xl font-bold tracking-tight text-slate-900">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.name }}
          </a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            size="lg" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 shadow-sm shadow-(--brand)/20"
          >
            Call Us
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-lg">
          <div class="px-4 py-6 flex flex-col gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              class="text-lg font-medium py-2 border-b border-slate-50"
              @click="isMenuOpen = false"
            >
              {{ link.name }}
            </a>
            <div class="pt-4 flex flex-col gap-3">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" block size="xl" class="bg-(--brand) text-white">
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden pt-12 pb-20 sm:pt-24 sm:pb-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-center lg:text-left">
            <UBadge variant="soft" class="mb-6 px-3 py-1 text-sm font-semibold bg-(--brand-soft) text-(--brand-ink) rounded-full">
              {{ b.category }} in {{ b.complete_address?.city || 'California' }}
            </UBadge>
            <h1 class="text-4xl sm:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
              Quality Roofing & Solar Solutions for Your Home
            </h1>
            <p class="mt-6 text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty max-w-2xl mx-auto lg:mx-0">
              Petersen Dean Inc. provides expert residential and commercial roofing, solar energy integration, and battery storage installations. We are dedicated to building sustainable, energy-efficient structures.
            </p>
            <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phone}`" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl text-lg font-bold shadow-lg shadow-(--brand)/20"
              >
                Get a Quote
              </UButton>
              <UButton 
                href="#services" 
                variant="outline" 
                size="xl" 
                class="border-slate-200 text-slate-700 bg-white px-8 py-4 rounded-xl text-lg font-bold hover:bg-slate-50"
              >
                Our Services
              </UButton>
            </div>
            
            <div v-if="b.rating" class="mt-8 flex items-center justify-center lg:justify-start gap-3">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-5 fill-current" />
              </div>
              <span class="text-slate-600 text-sm font-medium">
                {{ b.rating }} rating from {{ b.reviewCount }} reviews
              </span>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-slate-200">
              <img 
                src="https://images.unsplash.com/photo-1613665813446-82a78c468a1d?auto=format&fit=crop&q=80&w=1200" 
                alt="Solar panels installed on a residential roof" 
                class="w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              />
            </div>
            <!-- Floating Stat -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block">
              <p class="text-3xl font-bold text-(--brand-ink)">Established</p>
              <p class="text-sm text-slate-500 font-medium">Industry Professional</p>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS -->
      <section class="py-12 border-y border-slate-100 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">Service</p>
              <p class="text-lg font-bold text-slate-900">{{ b.category }}</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">Location</p>
              <p class="text-lg font-bold text-slate-900">{{ b.complete_address?.city }}, {{ b.complete_address?.state }}</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">Reviews</p>
              <p class="text-lg font-bold text-slate-900">{{ b.reviewCount || 0 }} Customers</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider mb-1">Access</p>
              <p class="text-lg font-bold text-slate-900">Wheelchair Friendly</p>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">Complete Energy & Shelter Solutions</h2>
            <p class="text-lg text-slate-600">We offer specialized construction services focusing on high-performance roofs and renewable energy systems.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="group p-8 rounded-3xl bg-slate-50 hover:bg-(--brand-soft) transition-colors duration-300">
              <div class="size-14 rounded-2xl bg-(--brand) flex items-center justify-center text-white mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-home" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Professional Roofing</h3>
              <p class="text-slate-600 leading-relaxed">
                Expert installation and replacement of residential and commercial roofing systems using durable materials designed to withstand California's climate.
              </p>
            </div>

            <!-- Service 2 -->
            <div class="group p-8 rounded-3xl bg-slate-50 hover:bg-(--brand-soft) transition-colors duration-300">
              <div class="size-14 rounded-2xl bg-(--brand) flex items-center justify-center text-white mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-sun" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Solar Power Integration</h3>
              <p class="text-slate-600 leading-relaxed">
                Seamless integration of solar panels with your roofing system to generate clean energy and reduce utility costs while increasing property value.
              </p>
            </div>

            <!-- Service 3 -->
            <div class="group p-8 rounded-3xl bg-slate-50 hover:bg-(--brand-soft) transition-colors duration-300">
              <div class="size-14 rounded-2xl bg-(--brand) flex items-center justify-center text-white mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-battery" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Storage & Backup</h3>
              <p class="text-slate-600 leading-relaxed">
                Advanced battery installation services to ensure your property has reliable backup power during outages and peak demand periods.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <div class="aspect-square rounded-3xl overflow-hidden shadow-xl bg-slate-200">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  alt="Petersen Dean Inc. premises" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=1200" 
                  alt="Construction work in progress" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
            <div class="lg:w-1/2">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">About Petersen Dean Inc.</h2>
              <div class="prose prose-slate prose-lg max-w-none">
                <p v-if="b.description">{{ b.description }}</p>
                <p v-else>
                  Based in {{ b.complete_address?.city || 'Fresno' }}, Petersen Dean Inc. is a leading construction company specialized in roofing and solar technology. We focus on providing homeowners with efficient energy solutions and high-quality craftsmanship. Our services encompass the entire lifecycle of your roof and energy systems, from initial consultation to installation and passing inspections.
                </p>
                <p class="mt-4">
                  We are committed to accessibility and provide wheelchair-accessible entrances and parking facilities at our {{ b.complete_address?.city }} location.
                </p>
              </div>
              
              <div class="mt-8 grid sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-slate-700">Licensed Construction Professionals</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-slate-700">Solar & Battery Specialists</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-slate-700">Wheelchair Accessible Site</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 p-1 rounded-full bg-emerald-100 text-emerald-600">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium text-slate-700">Located in {{ b.complete_address?.city || 'California' }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY (Only if images exist) -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Project Gallery</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 sm:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-square rounded-2xl overflow-hidden bg-slate-100 group">
              <img 
                :src="img" 
                :alt="`Business image ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-2">Selected Reviews</h2>
              <p class="text-slate-600">What our customers are saying about our services.</p>
            </div>
            <div v-if="b.rating" class="flex items-center gap-4 bg-white p-4 rounded-2xl shadow-sm border border-slate-100">
              <div class="text-4xl font-black text-slate-900">{{ b.rating }}</div>
              <div>
                <div class="flex text-amber-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-4 fill-current" />
                </div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">{{ b.reviewCount }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(review, idx) in b.reviews.slice(0, 6)" 
              :key="review.review_id || idx"
              class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-slate-100 text-slate-400"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</div>
                  <div class="flex text-amber-400 text-xs">
                    <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 line-clamp-6 text-sm leading-relaxed italic">
                "{{ review.text_original || review.Description || 'No review text provided.' }}"
              </p>
              <div class="mt-6 text-xs font-medium text-slate-400">
                {{ review.When || 'Recently' }}
              </div>
            </div>
          </div>
          
          <div v-if="!b.reviews.length" class="text-center py-12 text-slate-500">
            No reviews available at this time.
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & LOCATION -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Service Hours</h2>
              <div class="bg-slate-50 rounded-3xl p-8 border border-slate-100">
                <div class="space-y-4">
                  <div 
                    v-for="(hours, day) in b.hours" 
                    :key="day"
                    class="flex items-center justify-between py-2 border-b border-slate-100 last:border-0"
                    :class="{ 'text-(--brand-ink) font-bold': day === todayDay }"
                  >
                    <span class="font-medium">{{ day }}</span>
                    <span v-if="day === todayDay" class="ml-2 text-[10px] uppercase tracking-tighter bg-(--brand-soft) px-1.5 py-0.5 rounded">Today</span>
                    <span class="text-slate-600">{{ hours || 'Closed' }}</span>
                  </div>
                  <div v-if="!Object.keys(b.hours).length" class="text-slate-500">
                    Please contact us for our current operating hours.
                  </div>
                </div>
                <div class="mt-8 p-4 bg-white rounded-2xl border border-slate-100 text-sm text-slate-500">
                  <p class="flex items-center gap-2">
                    <UIcon name="i-lucide-info" class="size-4" />
                    All times are in {{ b.timezone.split('/').pop()?.replace('_', ' ') }} time.
                  </p>
                </div>
              </div>
            </div>

            <!-- Map/Location -->
            <div id="location" class="scroll-mt-24">
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Our Location</h2>
              <div class="bg-slate-50 rounded-3xl overflow-hidden border border-slate-100 shadow-sm">
                <div class="p-8">
                  <h3 class="font-bold text-lg text-slate-900 mb-2">{{ b.title }}</h3>
                  <p class="text-slate-600 mb-4">{{ b.address }}</p>
                  <UButton 
                    v-if="b.address"
                    :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
                    target="_blank"
                    icon="i-lucide-navigation"
                    class="bg-white text-slate-700 border-slate-200 hover:bg-slate-50"
                  >
                    Get Directions
                  </UButton>
                </div>
                
                <div class="h-80 w-full bg-slate-200">
                  <iframe
                    v-if="b.latitude && b.longitude"
                    width="100%"
                    height="100%"
                    frameborder="0"
                    style="border:0"
                    :src="`https://www.google.com/maps/embed/v1/place?key=&q=${b.latitude},${b.longitude}`"
                    allowfullscreen
                    loading="lazy"
                  ></iframe>
                  <div v-else class="w-full h-full flex items-center justify-center p-12 text-center text-slate-400">
                    <div class="flex flex-col items-center gap-3">
                      <UIcon name="i-lucide-map-pin" class="size-12" />
                      <p>View our location on Ingram Ave, Fresno.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold mb-6">Let's Discuss Your Project</h2>
              <p class="text-slate-400 text-lg mb-10 text-pretty">
                Ready to upgrade your roof or switch to solar? Our experts are here to help you design the perfect system for your home or business.
              </p>
              
              <div class="space-y-8">
                <div v-if="b.phone" class="flex items-start gap-5">
                  <div class="size-12 rounded-2xl bg-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Call Us</p>
                    <a :href="`tel:${b.phone}`" class="text-2xl font-bold hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b.address" class="flex items-start gap-5">
                  <div class="size-12 rounded-2xl bg-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Our Office</p>
                    <p class="text-lg font-medium text-slate-300 leading-relaxed">{{ b.address }}</p>
                  </div>
                </div>

                <div v-if="b.website" class="flex items-start gap-5">
                  <div class="size-12 rounded-2xl bg-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-globe" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Online</p>
                    <a :href="b.website" target="_blank" rel="noopener noreferrer" class="text-lg font-medium text-slate-300 hover:text-(--brand) transition-colors">Visit Official Website</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white rounded-3xl p-8 sm:p-10 text-slate-900 shadow-2xl">
              <h3 class="text-2xl font-bold mb-6">Send an Enquiry</h3>
              
              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Your Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all"
                    placeholder="(555) 000-0000"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Project Details *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden transition-all resize-none"
                    placeholder="Tell us about your roofing or solar needs..."
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :loading="contactStatus === 'sending'"
                    :disabled="contactStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg"
                  >
                    {{ contactStatus === 'sending' ? 'Opening Email App...' : 'Request Consultation' }}
                  </UButton>
                  <p class="mt-4 text-[10px] text-slate-400 text-center uppercase tracking-widest font-bold">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="contactStatus === 'success'" aria-live="polite" class="mt-4 p-4 bg-emerald-50 text-emerald-700 rounded-xl border border-emerald-100 text-sm font-medium">
                  Your email application should have opened. If it did not, please contact us directly at {{ b.phone || 'our phone number' }}.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION (Derived from data) -->
      <section class="py-24 bg-white border-t border-slate-100">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl border border-slate-100 open:bg-(--brand-soft) transition-colors">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none outline-hidden">
                Where is Petersen Dean Inc. located?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are located at {{ b.address }} in {{ b.complete_address?.city || 'Fresno' }}, California.
              </div>
            </details>

            <details v-if="b.phone" class="group bg-slate-50 rounded-2xl border border-slate-100 open:bg-(--brand-soft) transition-colors">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none outline-hidden">
                How can I get a project estimate?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                You can request an estimate by calling us directly at {{ b.phone }} or by filling out our contact form on this page.
              </div>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-100 open:bg-(--brand-soft) transition-colors">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none outline-hidden">
                Is your site wheelchair accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, our location features a wheelchair-accessible entrance and a wheelchair-accessible parking lot.
              </div>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-100 open:bg-(--brand-soft) transition-colors">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none outline-hidden">
                What services do you provide?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                As a specialized {{ b.category }}, we provide residential and commercial roofing, solar panel installation, and battery storage solutions.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-50 border-t border-slate-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <div class="text-2xl font-bold mb-6">{{ b.title }}</div>
            <p class="text-slate-500 leading-relaxed mb-6">
              Expert roofing and solar energy solutions for residential and commercial properties in {{ b.complete_address?.city || 'California' }}.
            </p>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-600 hover:text-(--brand-ink) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Contact Information</h4>
            <ul class="space-y-4 text-slate-600">
              <li v-if="b.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="`tel:${b.phone}`" class="hover:text-(--brand-ink)">{{ b.phone }}</a>
              </li>
              <li v-if="b.address" class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-1" />
                <span>{{ b.address }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-xs">Hours</h4>
            <p v-if="todayDay && b.hours[todayDay]" class="text-slate-600 mb-2">
              Today: <span class="font-bold text-slate-900">{{ b.hours[todayDay] }}</span>
            </p>
            <a href="#location" class="text-(--brand-ink) font-bold text-sm">View All Hours →</a>
          </div>
        </div>

        <div class="pt-10 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6">
          <div class="text-sm text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] shadow-2xl">
      <div class="flex gap-3">
        <UButton 
          v-if="b.phone" 
          :to="`tel:${b.phone}`" 
          block 
          size="xl" 
          icon="i-lucide-phone"
          class="flex-1 bg-(--brand) text-white font-bold h-14 rounded-2xl"
        >
          Call
        </UButton>
        <UButton 
          v-if="b.address" 
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
          target="_blank"
          block 
          size="xl" 
          variant="outline"
          icon="i-lucide-navigation"
          class="flex-1 border-slate-200 text-slate-700 bg-white font-bold h-14 rounded-2xl"
        >
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth scroll behavior and custom focus states */
.scroll-smooth {
  scroll-behavior: smooth;
}

:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

/* Hide scrollbar on certain elements if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
