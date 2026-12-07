<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Helper functions for data sanitization
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const res = value.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Zayyan Medical and Dental Care')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental & Medical Clinic')
const bizPhone = computed(() => cleanString(b.value?.phone))
const bizAddress = computed(() => cleanString(b.value?.address))

const cityStateCountry = computed(() => {
  const addr = b.value?.complete_address
  if (!addr || typeof addr !== 'object') return 'Karachi, Pakistan'
  const parts = [addr.city, addr.country].filter(Boolean)
  return parts.length ? parts.join(', ') : 'Karachi, Pakistan'
})

const fullAddressStr = computed(() => {
  const addr = b.value?.complete_address
  if (!addr || typeof addr !== 'object') return bizAddress.value
  const parts = [addr.street, addr.borough, addr.city, addr.country].filter(Boolean)
  return parts.length ? parts.join(', ') : bizAddress.value
})

const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)

const openHoursObj = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return null
  return oh as Record<string, string[]>
})

const allReviews = computed(() => {
  const userRev = safeArray(b.value?.user_reviews)
  const extRev = safeArray(b.value?.user_reviews_extended)
  const combined = [...userRev, ...extRev]
  const map = new Map()
  for (const r of combined) {
    if (r && typeof r === 'object') {
      const id = (r as any).review_id || (r as any).Name + (r as any).Description
      if (!map.has(id)) {
        map.set(id, r)
      }
    }
  }
  return Array.from(map.values())
})

const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images)
  const thumb = cleanString(b.value?.thumbnail)
  const list = [...imgs]
  if (thumb && !list.includes(thumb)) {
    list.unshift(thumb)
  }
  return list.filter(Boolean)
})

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapsEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
  }
  if (fullAddressStr.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddressStr.value)}&z=15&output=embed`
  }
  return ''
})

const mapsExternalUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link) return link
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  if (fullAddressStr.value) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddressStr.value)}`
  }
  return 'https://maps.google.com'
})

// SEO & Meta
useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in Karachi`,
  description: `Professional healthcare and dental care services at ${bizTitle.value}. Read patient reviews, check opening hours, and book your appointment today.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value}`,
  ogDescription: `Professional healthcare and dental care services at ${bizTitle.value}. Clean, safe, and professional medical attention.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value}`,
  twitterDescription: `Professional healthcare and dental care services at ${bizTitle.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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

// Mobile Menu State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  // Honeypot check
  if (contactForm.value.website.trim() !== '') {
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened. If it did not, contact us directly.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields (Name, Email, Message).'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'One or more fields exceed maximum character limits.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = 'info@zayyanmedical.example' // fallback dummy if no email in b, though data has no emails
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened with your message ready to send.'
  } catch (err) {
    formStatus.value = 'error'
    formMessage.value = 'Could not open email application automatically. Please reach out via phone.'
  }
}

// Today Highlighting
const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()]
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-teal-500 selection:text-white antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-neutral-900 block leading-tight">{{ bizTitle }}</span>
            <span class="text-xs text-neutral-500 font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-700 bg-neutral-100 hover:bg-neutral-200 px-4 py-2 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-5 py-2.5 rounded-xl shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 rounded-xl text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-neutral-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a href="#about" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Services</a>
        <a href="#gallery" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Gallery</a>
        <a href="#reviews" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-neutral-700 bg-neutral-100 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="flex items-center justify-center text-sm font-semibold text-white bg-(--brand) py-3 rounded-xl">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 bg-white/80 border border-teal-100 px-3.5 py-1.5 rounded-full text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Verified Professional Care in {{ cityStateCountry }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ bizTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-pretty font-normal max-w-2xl">
                Providing exceptional {{ bizCategory.toLowerCase() }} services with a focus on hygiene, patient comfort, and reliable medical care.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) px-8 py-3.5 rounded-xl shadow-sm transition-all hover:scale-[1.02]">
                  Book Consultation
                </a>
                <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2 text-base font-semibold text-neutral-800 bg-white hover:bg-neutral-50 border border-neutral-200 px-6 py-3.5 rounded-xl transition-all">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call Now</span>
                </a>
              </div>

              <!-- Rating badge snippet -->
              <div v-if="reviewRating" class="pt-6 flex items-center gap-4 border-t border-teal-100/60">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div>
                  <div class="text-sm font-bold text-neutral-900">
                    {{ reviewRating }} out of 5 stars
                  </div>
                  <div class="text-xs text-neutral-500">
                    Based on verified patient reviews ({{ reviewCount }} total)
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl bg-white border-4 border-white">
                  <img 
                    v-if="galleryImages[0]" 
                    :src="galleryImages[0]" 
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-teal-50 text-teal-800 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-(--brand) mb-4" />
                    <span class="font-bold text-lg">{{ bizTitle }}</span>
                    <span class="text-xs text-neutral-500 mt-1">{{ bizCategory }}</span>
                  </div>
                </div>
                <!-- Floating Card Accent -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-neutral-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-heart-pulse" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-neutral-400 uppercase tracking-wider">Quality Care</div>
                    <div class="text-sm font-bold text-neutral-900">High standards of hygiene</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Facts Bar -->
      <section class="border-y border-neutral-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Category</div>
              <div class="text-sm md:text-base font-bold text-neutral-900">{{ bizCategory }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Location</div>
              <div class="text-sm md:text-base font-bold text-neutral-900 truncate px-2">{{ cityStateCountry }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Patient Rating</div>
              <div class="text-sm md:text-base font-bold text-neutral-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                <span>{{ reviewRating }} / 5.0</span>
              </div>
            </div>
            <div class="space-y-1">
              <div class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Direct Contact</div>
              <div class="text-sm md:text-base font-bold text-neutral-900">{{ bizPhone || 'Available via form' }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Committed to your health, comfort, and wellbeing.
              </h2>
              <p class="text-neutral-600 leading-relaxed text-base">
                {{ cleanString(b?.description) || `${bizTitle} is a trusted ${bizCategory.toLowerCase()} providing professional healthcare services to patients in ${cityStateCountry}. We pride ourselves on maintaining clean facilities, reasonable pricing, and dedicated attention to every patient.` }}
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-neutral-700">Strict adherence to medical hygiene and sanitization standards</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-neutral-700">Transparent and reasonable pricing structure for quality care</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-50 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-neutral-700">Dedicated professionals focused on patient wellbeing</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-neutral-100">
                    <img 
                      v-if="galleryImages[1]" 
                      :src="galleryImages[1]" 
                      alt="Clinic interior or equipment"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                      <UIcon name="i-lucide-image" class="size-10" />
                    </div>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-neutral-100">
                    <img 
                      v-if="galleryImages[2]" 
                      :src="galleryImages[2]" 
                      alt="Healthcare service"
                      class="w-full h-full object-cover"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="w-full h-full flex items-center justify-center text-neutral-400">
                      <UIcon name="i-lucide-image" class="size-10" />
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Our Expertise
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Specialized Care & Treatments
            </h2>
            <p class="text-neutral-600 text-base">
              Dedicated professional services tailored to your health and dental requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-neutral-200 hover:border-teal-300 transition-colors space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">General Consultation</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Comprehensive medical evaluations and health assessments delivered with professional care.
              </p>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-neutral-200 hover:border-teal-300 transition-colors space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Dental Care & Hygiene</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Expert dental procedures, routine checkups, and hygiene maintenance ensuring optimal oral health.
              </p>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-neutral-200 hover:border-teal-300 transition-colors space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Patient Support</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Personalized guidance and continuous care support throughout your treatment journey.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Visual Tour
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Clinic Gallery
            </h2>
            <p class="text-neutral-600 text-base">
              A glimpse inside our clean and welcoming environment.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages.slice(0, 9)" 
              :key="idx"
              class="aspect-4/3 rounded-2xl overflow-hidden shadow-md bg-neutral-100 group"
            >
              <img 
                :src="img" 
                :alt="`${bizTitle} photo ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-400">
                Why Patients Trust Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white text-balance">
                Quality care backed by patient satisfaction.
              </h2>
              <p class="text-neutral-300 text-base leading-relaxed">
                Patients consistently highlight our commitment to hygiene, reasonable pricing, and professional medical attention.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center justify-center text-sm font-semibold text-neutral-900 bg-white hover:bg-neutral-100 px-6 py-3.5 rounded-xl transition-colors">
                  Schedule Your Visit
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-neutral-800/80 border border-neutral-700/80 p-8 rounded-3xl space-y-3">
                <div class="size-10 rounded-xl bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-badge-percent" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Reasonable Prices</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  Transparent and accessible healthcare pricing without compromising quality.
                </p>
              </div>

              <div class="bg-neutral-800/80 border border-neutral-700/80 p-8 rounded-3xl space-y-3">
                <div class="size-10 rounded-xl bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Excellent Hygiene</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  Immaculate sanitation and cleanliness standards across all facilities and instruments.
                </p>
              </div>

              <div class="bg-neutral-800/80 border border-neutral-700/80 p-8 rounded-3xl space-y-3">
                <div class="size-10 rounded-xl bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Expert Medical Care</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  Attentive professionals dedicated to thorough diagnostics and effective treatment.
                </p>
              </div>

              <div class="bg-neutral-800/80 border border-neutral-700/80 p-8 rounded-3xl space-y-3">
                <div class="size-10 rounded-xl bg-teal-500/10 text-teal-400 flex items-center justify-center">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">5-Star Rated</h3>
                <p class="text-sm text-neutral-400 leading-relaxed">
                  Praised by patients for delivering a consistently great healthcare experience.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h2>
            <p class="text-neutral-600 text-base">
              Read what our patients say about their experience with us.
            </p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="idx"
              class="bg-neutral-50 border border-neutral-200 p-8 rounded-3xl flex flex-col justify-between space-y-6 shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.published_at ? new Date(rev.published_at).toLocaleDateString() : rev.When }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ rev.text_original || rev.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-neutral-200">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                  {{ (rev.Name || 'Patient').charAt(0) }}
                </div>
                <div>
                  <div class="text-sm font-bold text-neutral-900">{{ rev.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-neutral-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-neutral-500">
            <p>No reviews available at the moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Opening Hours
            </h2>
            <p class="text-neutral-600 text-base">
              Plan your visit according to our weekly schedule.
            </p>
          </div>

          <div v-if="openHoursObj" class="bg-white rounded-3xl shadow-sm border border-neutral-200 overflow-hidden">
            <div class="divide-y divide-neutral-100">
              <div 
                v-for="(times, day) in openHoursObj" 
                :key="day"
                class="flex items-center justify-between px-6 sm:px-8 py-4 transition-colors"
                :class="{ 'bg-teal-50/60 font-semibold text-(--brand-ink)': day === todayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-neutral-900 font-medium">{{ day }}</span>
                  <span v-if="day === todayName" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <div class="text-sm text-neutral-600">
                  <span v-for="(t, i) in times" :key="i">{{ t }}</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500">
            <p>Contact us directly to confirm availability and appointment times.</p>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="fullAddressStr" id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Visit Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Our Location
            </h2>
            <p class="text-neutral-600 text-base">
              {{ fullAddressStr }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-neutral-50 p-8 rounded-3xl border border-neutral-200">
              <h3 class="text-xl font-bold text-neutral-900">Contact & Directions</h3>
              <div class="space-y-4 text-sm text-neutral-600">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <span>{{ fullAddressStr }}</span>
                </div>
                <div v-if="bizPhone" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                  <a :href="`tel:${bizPhone}`" class="font-semibold text-neutral-900 hover:text-(--brand)">{{ bizPhone }}</a>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapsExternalUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-3.5 px-6 rounded-xl transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-neutral-200 bg-neutral-100">
                <iframe
                  v-if="mapsEmbedUrl"
                  :src="mapsEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Find reliable answers regarding our clinic services and operating times.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-neutral-900 text-base">
                What are your opening hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                We are open Monday through Saturday from 10 AM to 5 PM, and Sunday from 10 AM to 5 PM. We remain closed on Fridays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-neutral-900 text-base">
                How can I book an appointment or consultation?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                You can easily contact us via our direct phone line or fill out the enquiry form on this page to prepare your appointment request.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-neutral-900 text-base">
                Where is the clinic located?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Our clinic is located at {{ fullAddressStr }}. You can view the exact map coordinates on our location section above.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-neutral-200 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-neutral-900 text-base">
                Are your services affordably priced?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-neutral-600 leading-relaxed">
                Yes, our patients frequently note our reasonable pricing structure alongside high standards of hygiene and medical care.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand)">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Contact Our Team
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Have questions or want to schedule an appointment? Reach out via phone or send us a message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="bizPhone" class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400 font-semibold uppercase">Phone</div>
                    <a :href="`tel:${bizPhone}`" class="text-base font-bold text-neutral-900 hover:text-(--brand)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-neutral-400 font-semibold uppercase">Address</div>
                    <div class="text-sm font-medium text-neutral-900">{{ fullAddressStr }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input type="text" id="website-input" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="John Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-neutral-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full bg-white border border-neutral-300 rounded-xl px-4 py-3 text-neutral-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full flex items-center justify-center font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) py-4 px-8 rounded-xl transition-colors shadow-xs disabled:opacity-50 cursor-pointer"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}</span>
                  </button>
                  <p class="text-xs text-neutral-500 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm font-medium" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-teal-50 text-teal-800 border border-teal-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <span class="text-white font-bold text-lg block">{{ bizTitle }}</span>
            <p class="text-sm text-neutral-400 leading-relaxed">
              Professional {{ bizCategory.toLowerCase() }} services committed to health, safety, and patient comfort in {{ cityStateCountry }}.
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</span>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li><span>{{ fullAddressStr }}</span></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-white font-semibold text-sm uppercase tracking-wider">Schedule</span>
            <p class="text-sm">Monday – Sunday: 10 AM – 5 PM</p>
            <p class="text-sm">Friday: Closed</p>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-neutral-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-neutral-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <a 
        v-if="bizPhone" 
        :href="`tel:${bizPhone}`" 
        class="flex-1 flex items-center justify-center gap-2 font-semibold text-sm text-neutral-800 bg-neutral-100 py-3 rounded-xl"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 font-semibold text-sm text-white bg-(--brand) py-3 rounded-xl shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>
  </div>
</template>
