<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useSeoMeta({
  title: `${b.value?.title || 'Business'} | ${b.value?.category || 'Company'} in ${b.value?.complete_address?.city || 'the area'}`,
  description: b.value?.description || `Professional construction company located in ${b.value?.complete_address?.city || 'the area'}. Providing quality services for your building needs.`,
  ogTitle: `${b.value?.title || 'Business'} | ${b.value?.category || 'Company'}`,
  ogDescription: b.value?.description || 'Quality construction services.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Business'}`,
  twitterDescription: b.value?.description || 'Quality construction services.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const isMenuOpen = ref(false)
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  return value.trim().replace(/\s+/g, ' ')
}

function submitEnquiry() {
  if (form.website) return // Honeypot triggered
  
  status.value = 'sending'
  
  const name = cleanString(form.name)
  const email = cleanString(form.email)
  const phone = cleanString(form.phone)
  const message = cleanString(form.message)
  
  if (!name || !email || !message) {
    status.value = 'error'
    return
  }
  
  const recipient = b.value?.emails?.[0] || ''
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'N/A'}\n\nMessage:\n${message}`)
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  status.value = 'success'
}

const reviews = computed(() => {
  const all = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return all
    .filter(r => r.Description || r.text_original)
    .slice(0, 6)
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #881337;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight">{{ b?.title || 'Business' }}</a>
        
        <div class="hidden md:flex items-center gap-6">
          <a href="#about" class="text-sm hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm hover:text-(--brand)">Contact</a>
          <a :href="`tel:${b?.phone}`" class="text-sm font-medium">{{ b?.phone }}</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMenuOpen" class="md:hidden border-t p-4 flex flex-col gap-4 bg-white">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main>
      <section id="hero" class="py-20 px-4 max-w-7xl mx-auto text-center">
        <h1 class="text-5xl md:text-7xl font-extrabold mb-6 tracking-tighter">{{ b?.title || 'Professional Services' }}</h1>
        <p class="text-xl md:text-2xl text-gray-600 mb-8 max-w-2xl mx-auto">{{ b?.category || 'Construction' }} serving {{ b?.complete_address?.city || 'the area' }}</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" label="Get in Touch" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)" />
          <UButton v-if="b?.phone" :href="`tel:${b.phone}`" label="Call Now" variant="outline" size="xl" />
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft)">
        <div class="max-w-5xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">About Us</h2>
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <p class="text-lg leading-relaxed text-gray-700">
              {{ b?.description || 'Dedicated to providing high-quality construction services to our community. We pride ourselves on reliability, expertise, and a commitment to excellence in every project we undertake.' }}
            </p>
            <div class="bg-white p-6 rounded-xl border border-gray-100">
              <h3 class="font-bold mb-4">Why Choose Us</h3>
              <ul class="space-y-3">
                <li v-for="attr in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="text-(--brand)" />
                  {{ attr.name }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 px-4 max-w-7xl mx-auto">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="review in reviews" :key="review.review_id" class="p-6 bg-white border border-gray-100 rounded-xl shadow-sm">
            <div class="flex items-center gap-3 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-bold">{{ review.Name }}</p>
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'text-yellow-400' : 'text-gray-200'" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-sm text-gray-600 line-clamp-4">{{ review.text_original || review.Description }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 bg-gray-50">
        <div class="max-w-5xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</p>
            </div>
          </div>
          
          <form @submit.prevent="submitEnquiry" class="bg-white p-8 rounded-xl shadow-xs border border-gray-100">
            <input type="text" name="website" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off">
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required maxlength="100" class="w-full p-2 border rounded-md" autocomplete="name">
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required maxlength="254" class="w-full p-2 border rounded-md" autocomplete="email">
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required maxlength="2000" rows="4" class="w-full p-2 border rounded-md"></textarea>
              </div>
              <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white py-3 rounded-md font-bold hover:bg-(--brand-dark)">
                {{ status === 'sending' ? 'Opening email...' : 'Send Enquiry' }}
              </button>
              <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 px-4 text-center text-sm text-gray-500">
      &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Business' }}. All rights reserved.
    </footer>
    
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :href="`tel:${b?.phone}`" label="Call" class="grow bg-(--brand)" block />
      <UButton href="#contact" label="Message" variant="outline" class="grow" block />
    </div>
  </div>
</template>
