<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData && typeof rawData === 'object' ? rawData : {}))

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Ali Gouri Dental Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 310 6209678')
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))

const addressObj = computed(() => b.value?.complete_address || {})
const street = computed(() => cleanString(addressObj.value?.street))
const city = computed(() => cleanString(addressObj.value?.city) || 'Karachi')
const borough = computed(() => cleanString(addressObj.value?.borough))
const country = computed(() => cleanString(addressObj.value?.country) || 'PK')
const fullAddressStr = computed(() => cleanString(b.value?.address) || 'Al Syed Center Rd, Landhi Bin Qasim Town, Karachi')

const latitude = computed(() => safeNumber(b.value?.latitude) ?? 24.8565325)
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 67.2097749)

const openHours = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object' && !Array.isArray(oh)) {
    return oh as Record<string, string[]>
  }
  return {
    Monday: ['10 AM–11 PM'],
    Tuesday: ['10 AM–11 PM'],
    Wednesday: ['10 AM–11 PM'],
    Thursday: ['10 AM–11 PM'],
    Friday: ['10 AM–11 PM'],
    Saturday: ['10 AM–11 PM'],
    Sunday: ['10 AM–11 PM']
  }
})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const currentDayName = ref<string>('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()] || ''
  }
})

const mobileMenuOpen = ref(false)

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
  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened. If it did not, contact us directly.'
    return
  }

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields: Name, Email, and Message.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'One or more fields exceed maximum allowed character lengths.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const targetEmail = 'info@dentalclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  try {
    window.location.href = `mailto:${targetEmail}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened with your message prepared.'
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Could not launch your email application. Please contact us by phone or direct email.'
  }
}

const mapEmbedUrl = computed(() => {
  const lat = latitude.value
  const lon = longitude.value
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const q = encodeURIComponent(fullAddressStr.value)
  return `https://maps.google.com/maps?q=${q}&z=15&output=embed`
})

const mapExternalUrl = computed(() => {
  const lat = latitude.value
  const lon = longitude.value
  if (lat && lon) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lon}`
  }
  const q = encodeURIComponent(fullAddressStr.value)
  return `https://www.google.com/maps/search/?api=1&query=${q}`
})

const currentYear = new Date().getFullYear()

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${city.value}`,
  description: `Professional ${bizCategory.value.toLowerCase()} located in ${borough.value || city.value}, ${city.value}. Providing dedicated dental care and professional treatments.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value}`,
  ogDescription: `Professional ${bizCategory.value.toLowerCase()} in ${city.value}. Get in touch for high quality dental care and expert treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value}`,
  twitterDescription: `Professional ${bizCategory.value.toLowerCase()} in ${city.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header / Navbar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 text-stone-900 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg border border-teal-200">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="block font-semibold text-lg tracking-tight leading-tight">{{ bizTitle }}</span>
            <span class="block text-xs text-stone-500 font-medium">{{ bizCategory }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand-dark) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-dark) transition-colors">Services</a>
          <a href="#hours" class="hover:text-(--brand-dark) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-dark) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-dark) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand-dark) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-3">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand-soft) text-(--brand-ink) hover:bg-teal-100 font-medium text-sm transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors">
            <span>Book Consultation</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-stone-600 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-stone-700 font-medium hover:text-teal-700" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-stone-700 font-medium hover:text-teal-700" @click="mobileMenuOpen = false">Services</a>
        <a href="#hours" class="block py-2 text-stone-700 font-medium hover:text-teal-700" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-stone-700 font-medium hover:text-teal-700" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-stone-700 font-medium hover:text-teal-700" @click="mobileMenuOpen = false">FAQ</a>
        <a href="#contact" class="block py-2 text-stone-700 font-medium hover:text-teal-700" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 flex flex-col gap-2">
          <a :href="`tel:${bizPhone}`" class="w-full py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-medium text-center flex items-center justify-center gap-2">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ bizPhone }}</span>
          </a>
          <a href="#contact" class="w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-center shadow-xs" @click="mobileMenuOpen = false">
            Book Consultation
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-28 bg-linear-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-100/70 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional Healthcare Provider</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ bizTitle }}
              </h1>
              
              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Welcome to our professional {{ bizCategory.toLowerCase() }} situated in {{ borough ? borough + ', ' : '' }}{{ city }}. We are dedicated to providing attentive, reliable, and professional care tailored to your needs.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="w-full sm:w-auto px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-center shadow-sm transition-colors flex items-center justify-center gap-2">
                  <span>Get in Touch</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto px-6 py-3.5 rounded-xl bg-white hover:bg-stone-50 text-stone-700 font-medium border border-stone-300 text-center transition-colors flex items-center justify-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-stone-500" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Facts Pill Bar -->
              <div class="pt-6 border-t border-stone-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-stone-600 text-sm">
                <div class="flex items-center gap-2 justify-center lg:justify-start">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-600 shrink-0" />
                  <span class="truncate">{{ city }}</span>
                </div>
                <div class="flex items-center gap-2 justify-center lg:justify-start">
                  <UIcon name="i-lucide-clock" class="size-4 text-teal-600 shrink-0" />
                  <span>Open Daily</span>
                </div>
                <div class="col-span-2 sm:col-span-1 flex items-center gap-2 justify-center lg:justify-start">
                  <UIcon name="i-lucide-phone-call" class="size-4 text-teal-600 shrink-0" />
                  <span class="truncate">{{ bizPhone }}</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-xl bg-stone-100 border border-stone-200 relative">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-teal-50 text-teal-800 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-3 text-teal-600" />
                    <span class="font-semibold text-lg">{{ bizTitle }}</span>
                    <span class="text-sm text-stone-500 mt-1">{{ bizCategory }}</span>
                  </div>
                </div>

                <!-- Floating Badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-lg border border-stone-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center font-bold">
                    <UIcon name="i-lucide-heart-pulse" class="size-6" />
                  </div>
                  <div>
                    <span class="block font-semibold text-stone-900">Dedicated Care</span>
                    <span class="block text-xs text-stone-500">Professional dental services</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="bg-white p-6 rounded-2xl shadow-xs border border-stone-200/60">
              <div class="inline-flex size-10 rounded-xl bg-teal-50 text-teal-700 items-center justify-center mb-3">
                <UIcon name="i-lucide-bookmark" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-stone-500">Category</h3>
              <p class="mt-1 text-lg font-semibold text-stone-900">{{ bizCategory }}</p>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-stone-200/60">
              <div class="inline-flex size-10 rounded-xl bg-teal-50 text-teal-700 items-center justify-center mb-3">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-stone-500">Location</h3>
              <p class="mt-1 text-lg font-semibold text-stone-900 truncate" :title="city">{{ borough || city }}</p>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-stone-200/60">
              <div class="inline-flex size-10 rounded-xl bg-teal-50 text-teal-700 items-center justify-center mb-3">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-stone-500">Schedule</h3>
              <p class="mt-1 text-lg font-semibold text-stone-900">Open Daily</p>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-stone-200/60">
              <div class="inline-flex size-10 rounded-xl bg-teal-50 text-teal-700 items-center justify-center mb-3">
                <UIcon name="i-lucide-phone" class="size-5" />
              </div>
              <h3 class="text-sm font-medium text-stone-500">Direct Line</h3>
              <p class="mt-1 text-base font-semibold text-stone-900 truncate">{{ bizPhone }}</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                Located conveniently in {{ borough ? borough + ', ' : '' }}{{ city }}, {{ bizTitle }} provides dependable dental care services in a clean and welcoming environment. Whether you require a routine check-up or specialized dental attention, our practice is equipped to support your oral health needs.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Professional Dental Services</h3>
                    <p class="text-sm text-stone-600">Focused on clinical hygiene, patient comfort, and reliable care.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Convenient Operating Hours</h3>
                    <p class="text-sm text-stone-600">Open 7 days a week to accommodate your busy schedule.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Accessible Location</h3>
                    <p class="text-sm text-stone-600">Easily reachable in {{ city }} with clear directions available.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-teal-900 text-white p-8 sm:p-10 rounded-3xl shadow-xl relative overflow-hidden">
                <div class="absolute -right-10 -bottom-10 size-60 rounded-full bg-teal-800/40 blur-2xl pointer-events-none"></div>
                <h3 class="text-2xl font-bold tracking-tight mb-4">Practice Information</h3>
                <ul class="space-y-4 text-teal-100 text-sm sm:text-base">
                  <li class="flex items-center gap-3 pb-3 border-b border-teal-800">
                    <UIcon name="i-lucide-bookmark" class="size-5 text-teal-300 shrink-0" />
                    <span><strong>Category:</strong> {{ bizCategory }}</span>
                  </li>
                  <li class="flex items-center gap-3 pb-3 border-b border-teal-800">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-teal-300 shrink-0" />
                    <span><strong>Address:</strong> {{ fullAddressStr }}</span>
                  </li>
                  <li class="flex items-center gap-3 pb-3 border-b border-teal-800">
                    <UIcon name="i-lucide-phone" class="size-5 text-teal-300 shrink-0" />
                    <span><strong>Phone:</strong> {{ bizPhone }}</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-teal-300 shrink-0" />
                    <span><strong>Hours:</strong> Open daily 10 AM – 11 PM</span>
                  </li>
                </ul>
                <div class="mt-8">
                  <a href="#contact" class="inline-flex items-center justify-center w-full py-3 px-4 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 transition-colors">
                    Schedule an Appointment
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mt-3">Professional Dental Care Services</h2>
            <p class="text-stone-600 mt-3">Comprehensive oral health solutions delivered with professional expertise.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200/80 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-2">General Dentistry</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Routine check-ups, dental examinations, cleanings, and preventative care to maintain your lifelong oral health.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700">Available Daily</span>
                <a href="#contact" class="text-sm font-medium text-teal-700 hover:text-teal-900 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200/80 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-2">Restorative Treatments</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Professional restorative procedures designed to repair damaged teeth, restore function, and improve your dental confidence.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700">Consultation Required</span>
                <a href="#contact" class="text-sm font-medium text-teal-700 hover:text-teal-900 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200/80 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-shield-plus" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900 mb-2">Oral Hygiene & Consultation</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Expert advice and guidance on daily dental hygiene habits, gum health, and personalized preventative care routines.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700">Professional Advice</span>
                <a href="#contact" class="text-sm font-medium text-teal-700 hover:text-teal-900 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">Availability</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mt-3">Opening Hours</h2>
            <p class="text-stone-600 mt-3">Visit our clinic during our regular operating hours.</p>
          </div>

          <div class="bg-white rounded-3xl shadow-xs border border-stone-200 overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div 
                v-for="day in daysOfWeek" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 sm:px-8 transition-colors"
                :class="{ 'bg-teal-50/60 font-semibold text-teal-900': currentDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <div class="size-2 rounded-full" :class="currentDayName === day ? 'bg-teal-600' : 'bg-stone-300'"></div>
                  <span :class="currentDayName === day ? 'text-teal-900 font-semibold' : 'text-stone-800'">
                    {{ day }}
                    <span v-if="currentDayName === day" class="ml-2 text-xs py-0.5 px-2 rounded-full bg-teal-200/60 text-teal-800 font-medium">Today</span>
                  </span>
                </div>
                <div class="text-stone-600 font-medium text-sm sm:text-base">
                  <template v-if="openHours[day] && openHours[day].length > 0">
                    {{ openHours[day].join(', ') }}
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </div>
              </div>
            </div>
            <div class="bg-stone-50 px-6 py-4 sm:px-8 border-t border-stone-200 text-center text-xs text-stone-500">
              Hours are displayed in local time (Asia/Karachi). Feel free to call us to confirm availability before visiting.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Convenient Location in Karachi</h2>
              <p class="text-stone-600 leading-relaxed">
                Our clinic is situated in {{ borough ? borough + ', ' : '' }}{{ city }}. Plan your visit or get direct navigation through Google Maps.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Address</h3>
                    <p class="text-sm text-stone-600">{{ fullAddressStr }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Phone</h3>
                    <p class="text-sm text-stone-600">{{ bizPhone }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-stone-200 bg-white aspect-16/10">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps location of Ali Gouri Dental Clinic"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 mt-3">Frequently Asked Questions</h2>
            <p class="text-stone-600 mt-3">Find answers to common inquiries about our dental clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>What are your opening hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-3 text-stone-600 text-sm leading-relaxed">
                We are open every day of the week (Monday through Sunday) from 10 AM to 11 PM.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-3 text-stone-600 text-sm leading-relaxed">
                Our clinic is located at {{ fullAddressStr }}. You can view the exact location in our map section above or get direct navigation via Google Maps.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I contact the clinic?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-3 text-stone-600 text-sm leading-relaxed">
                You can reach us directly by phone at {{ bizPhone }} or by sending us a message using the contact form on this page.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 border border-stone-200 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Do I need to schedule an appointment in advance?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-3 text-stone-600 text-sm leading-relaxed">
                Scheduling an appointment beforehand helps ensure prompt service and reduces wait times. Please call us or submit an enquiry to arrange your visit.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">We are here to help</h2>
              <p class="text-stone-600 leading-relaxed">
                Have questions or want to schedule a consultation? Reach out to us through phone or send a message using our contact form.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-stone-500 font-medium">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="text-stone-900 font-semibold hover:text-teal-700">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-stone-500 font-medium">Location</span>
                    <span class="text-stone-900 font-semibold">{{ fullAddressStr }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-stone-500 font-medium">Hours</span>
                    <span class="text-stone-900 font-semibold">Monday – Sunday: 10 AM – 11 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-stone-200">
                <h3 class="text-2xl font-bold tracking-tight text-stone-900 mb-2">Send us a message</h3>
                <p class="text-stone-600 text-sm mb-6">Fill out the form below to prepare your enquiry.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="name" class="block text-sm font-medium text-stone-700 mb-1.5">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                        placeholder="John Doe"
                      />
                    </div>
                    <div>
                      <label for="email" class="block text-sm font-medium text-stone-700 mb-1.5">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="phone" class="block text-sm font-medium text-stone-700 mb-1.5">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-medium text-stone-700 mb-1.5">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm resize-y"
                      placeholder="Please let us know how we can help you..."
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm flex items-center gap-3" aria-live="polite">
                    <UIcon name="i-lucide-alert-circle" class="size-5 shrink-0" />
                    <span>{{ formMessage }}</span>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm flex items-center gap-3" aria-live="polite">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 shrink-0" />
                    <span>{{ formMessage }}</span>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-xs transition-colors flex items-center justify-center gap-2"
                      :disabled="formStatus === 'sending'"
                    >
                      <span>Send Message via Email App</span>
                      <UIcon name="i-lucide-send" class="size-4" />
                    </button>
                    <p class="mt-2 text-xs text-stone-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-10 pb-12 border-b border-stone-800">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3 text-white">
              <div class="size-10 rounded-xl bg-teal-900 text-teal-300 flex items-center justify-center font-bold text-lg border border-teal-700">
                {{ bizTitle.charAt(0) }}
              </div>
              <span class="font-bold text-lg tracking-tight">{{ bizTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Professional {{ bizCategory.toLowerCase() }} dedicated to delivering reliable healthcare and dental services in {{ city }}.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-3">
            <h4 class="text-white font-semibold text-sm">Contact Information</h4>
            <ul class="space-y-2 text-sm">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-1" />
                <span>{{ fullAddressStr }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-400 shrink-0" />
                <span>{{ bizPhone }}</span>
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-teal-400 shrink-0" />
                <span>Daily: 10 AM – 11 PM</span>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ currentYear }} {{ bizTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-stone-400 transition-colors">Privacy Policy</a>
            <a href="#about" class="hover:text-stone-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 flex items-center justify-between gap-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <a :href="`tel:${bizPhone}`" class="flex-1 py-3 px-4 rounded-xl bg-stone-100 text-stone-900 font-semibold text-center text-sm flex items-center justify-center gap-2">
        <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-center text-sm shadow-xs flex items-center justify-center gap-2">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
