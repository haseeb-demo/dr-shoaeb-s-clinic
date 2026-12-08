<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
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

// Static business fallback data
const staticBusinessData = {
  longitude: 67.0665005,
  latitude: 24.8327198,
  link: "https://www.google.com/maps/place/Dr+Shoaeb%27s+Clinic/data=!4m7!3m6!1s0x3eb33c409d098c63:0xb5ab49e91f988bac!8m2!3d24.8327198!4d67.0665005!16s%2Fg%2F11fy_gb8c9!19sChIJY4wJnUA8sz4RrIuYH-lJq7U?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  title: "Dr Shoaeb's Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "R3M8+3JJ Dr Shoaeb's Clinic, D.H.A Phase II Extension Phase 2 Commercial Area Defence Housing Authority, Karachi, 75500, Pakistan",
  open_hours: {
    Friday: ["Closed"],
    Monday: ["10:30 AM–1 PM"],
    Saturday: ["10:30 AM–1 PM"],
    Sunday: ["Closed"],
    Thursday: ["10:30 AM–1 PM"],
    Tuesday: ["10:30 AM–1 PM"],
    Wednesday: ["10:30 AM–1 PM"]
  },
  phone: "+92 311 1580020",
  web_site: "",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: { "5": 1 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLco7Gv9dXtGd6irbH44A0iY06BBjiJjb06h7uVEt7kRtpfrVw_g_sqTA6mplLp5N6cK_VxiG-rJGg62UYXMdFm7Qk_2BLwPPH1wWf11nwvPjzrwoy8MLJLw3xr8tbGjRWD4Kdg=w426-h240-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "D.H.A Phase II Extension Phase 2 Commercial Area Defence Housing Authority",
    street: "R3M8+3JJ",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Jawad Taj",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVcj6Ig8UgDP-_CsU2D_AjQxiPbODlb3uEuvmOuDYEpytLJGB28Vg=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Great primary dental care clinic",
      Images: null,
      When: "9 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNBamZuNkNnEAE",
      published_at: "2017-09-24T08:01:38.707Z",
      text_original: "Great primary dental care clinic",
      author_url: "https://www.google.com/maps/contrib/103213640121100594889/reviews?hl=en-US"
    }
  ]
}

// Single data source architecture
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
}).catch(() => ({ data: ref(null) }))

const b = computed(() => live.value || staticBusinessData)

// Normalized properties
const businessTitle = computed(() => cleanString(b.value?.title) || "Dr Shoaeb's Clinic")
const businessCategory = computed(() => cleanString(b.value?.category) || cleanString(b.value?.categories?.[0]) || "Dental Clinic")
const businessPhone = computed(() => cleanString(b.value?.phone) || "+92 311 1580020")
const rawPhoneUrl = computed(() => businessPhone.value ? `tel:${businessPhone.value.replace(/\s+/g, '')}` : '')
const businessAddress = computed(() => cleanString(b.value?.address) || "D.H.A Phase II Extension, Karachi, Pakistan")
const city = computed(() => cleanString(b.value?.complete_address?.city) || "Karachi")
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || "D.H.A Phase II Extension")
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 1)
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + businessAddress.value)}`)
const rawEmails = computed(() => safeArray<string>(b.value?.emails).map(cleanString).filter(Boolean))
const primaryEmail = computed(() => rawEmails.value[0] || '')

// Coordinates
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// Embed Google Maps iframe URL
const embedMapUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&hl=en&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(businessAddress.value)}&hl=en&z=16&output=embed`
})

// Images handling & deduplication
const imageErrors = ref<Record<string, boolean>>({})
function handleImageError(key: string) {
  imageErrors.value[key] = true
}

const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))
const rawImagesList = computed(() => safeArray<string>(b.value?.images).map(cleanString).filter(Boolean))
const validGalleryImages = computed(() => {
  const list: { id: string; url: string; alt: string; source: string }[] = []
  if (thumbnailImg.value && !imageErrors.value['thumb']) {
    list.push({ id: 'thumb', url: thumbnailImg.value, alt: `${businessTitle.value} premises`, source: 'Official' })
  }
  rawImagesList.value.forEach((img, idx) => {
    const key = `raw-${idx}`
    if (!imageErrors.value[key] && img !== thumbnailImg.value) {
      list.push({ id: key, url: img, alt: `${businessTitle.value} photo ${idx + 1}`, source: 'Gallery' })
    }
  })
  return list
})

// Reviews processing
const validReviews = computed(() => {
  const rawList = [
    ...safeArray<any>(b.value?.user_reviews),
    ...safeArray<any>(b.value?.user_reviews_extended)
  ]
  const seen = new Set<string>()
  const result: Array<{
    id: string
    name: string
    rating: number
    text: string
    date: string
    avatar: string
    authorUrl: string
  }> = []

  for (const item of rawList) {
    if (!item) continue
    const id = cleanString(item.review_id) || cleanString(item.Name) + cleanString(item.published_at)
    if (!id || seen.has(id)) continue
    seen.add(id)

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    if (!text) continue

    const name = cleanString(item.Name) || 'Patient'
    const itemRating = safeNumber(item.Rating) || safeNumber(item.rating_float) || 5
    const avatar = cleanString(item.ProfilePicture)
    const authorUrl = cleanString(item.author_url) || mapsUrl.value
    
    let dateStr = ''
    if (item.published_at) {
      try {
        dateStr = new Date(item.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
      } catch {
        dateStr = cleanString(item.When)
      }
    } else {
      dateStr = cleanString(item.When)
    }

    result.push({
      id,
      name,
      rating: itemRating,
      text,
      date: dateStr,
      avatar,
      authorUrl
    })
  }

  return result.slice(0, 6)
})

// Opening Hours Processing
const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'] as const
const hoursData = computed(() => {
  const rawHours = b.value?.open_hours || {}
  const parsed: Array<{ day: string; hoursText: string; isClosed: boolean; isToday: boolean }> = []

  weekDays.forEach((day) => {
    const dayVal = rawHours[day]
    let hoursText = 'Closed'
    let isClosed = true

    if (Array.isArray(dayVal) && dayVal.length > 0) {
      const cleanVals = dayVal.map(cleanString).filter(Boolean)
      if (cleanVals.length > 0 && cleanVals[0].toLowerCase() !== 'closed') {
        hoursText = cleanVals.join(', ')
        isClosed = false
      }
    }

    parsed.push({
      day,
      hoursText,
      isClosed,
      isToday: currentDayName.value === day
    })
  })

  return parsed
})

// Client side Today's weekday determination
const currentDayName = ref<string>('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const today = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: tz })
    currentDayName.value = today
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()]
  }
})

const todayHoursObj = computed(() => hoursData.value.find((h) => h.day === currentDayName.value))

// Navigation & Mobile Menu State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

// Contact Form State & Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  honeypot: ''
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleFormSubmit() {
  formErrorMessage.value = ''

  // Honeypot check
  if (formState.value.honeypot) {
    formStatus.value = 'success'
    return
  }

  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const phoneVal = formState.value.phone.trim()
  const msgVal = formState.value.message.trim()

  if (!nameVal) {
    formErrorMessage.value = 'Please enter your full name.'
    return
  }
  if (!emailVal || !emailVal.includes('@') || !emailVal.includes('.')) {
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }
  if (!msgVal) {
    formErrorMessage.value = 'Please write a message detailing your enquiry.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = primaryEmail.value || 'info@drshoaebsclinic.example'
  const subject = encodeURIComponent(`Dental Appointment Enquiry from ${nameVal}`)
  const bodyText = `Name: ${nameVal}\nEmail: ${emailVal}${phoneVal ? `\nPhone: ${phoneVal}` : ''}\n\nMessage:\n${msgVal}`
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Could not automatically open your email application. Please reach us directly via phone or address below.'
  }
}

// Frequently Asked Questions
const faqList = computed(() => [
  {
    q: `What dental services are offered at ${businessTitle.value}?`,
    a: `${businessTitle.value} provides primary dental care, comprehensive consultations, oral health evaluations, and preventive treatments for patients in ${borough.value}, ${city.value}.`
  },
  {
    q: 'What are the operating hours for appointments?',
    a: `${businessTitle.value} is open Monday through Thursday and Saturday from 10:30 AM to 1:00 PM. The clinic is closed on Fridays and Sundays.`
  },
  {
    q: 'Where is the clinic located?',
    a: `The clinic is located at ${businessAddress.value}. It is easily accessible within the D.H.A Phase II Extension commercial area in Karachi.`
  },
  {
    q: 'How can I schedule a consultation or appointment?',
    a: `You can reach the clinic directly by calling ${businessPhone.value} during operating hours, or by visiting us directly at our Karachi location.`
  }
])

// Structured Data & SEO setup
const seoTitle = `${businessTitle.value} | ${businessCategory.value} in ${borough.value}, ${city.value}`
const seoDescription = `${businessTitle.value} provides quality primary dental care and consultations in ${borough.value}, ${city.value}. Rated 5.0 stars. Call ${businessPhone.value} for details.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

// Mandatory Open Graph declarations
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

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    description: seoDescription,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || 'R3M8+3JJ',
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code || '75500',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: lat.value !== null && lng.value !== null ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    url: mapsUrl.value,
    image: thumbnailImg.value || undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value.toString(),
      reviewCount: reviewCount.value.toString()
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased font-sans selection:bg-sky-100 selection:text-sky-900"
    style="
      --brand: #0284c7;
      --brand-dark: #0369a1;
      --brand-soft: #f0f9ff;
      --brand-ink: #075985;
    "
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-lg focus:bg-sky-700 focus:px-4 focus:py-2 focus:text-white focus:outline-hidden focus:ring-2 focus:ring-sky-500"
    >
      Skip to main content
    </a>

    <!-- Top Info Bar -->
    <div class="bg-sky-900 text-sky-100 text-xs py-2 px-4 sm:px-6 lg:px-8">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
        <div class="flex items-center gap-4 flex-wrap justify-center sm:justify-start">
          <span class="inline-flex items-center gap-1.5">
            <UIcon name="i-lucide-map-pin" class="size-3.5 text-sky-300" />
            <span>{{ borough }}, {{ city }}</span>
          </span>
          <span class="hidden sm:inline text-sky-700">•</span>
          <span class="inline-flex items-center gap-1.5">
            <UIcon name="i-lucide-clock" class="size-3.5 text-sky-300" />
            <span>Mon–Thu & Sat: 10:30 AM–1:00 PM</span>
          </span>
        </div>
        <div class="flex items-center gap-3">
          <a
            :href="rawPhoneUrl"
            class="inline-flex items-center gap-1.5 font-medium hover:text-white transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-3.5 text-sky-300" />
            <span>{{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-16">
          <!-- Logo / Business Name -->
          <a href="#" class="flex items-center gap-2.5 group">
            <div class="size-10 rounded-xl bg-sky-600 flex items-center justify-center text-white shadow-sm group-hover:bg-sky-700 transition-colors">
              <UIcon name="i-lucide-stethoscope" class="size-5" />
            </div>
            <div>
              <span class="block font-bold text-lg text-slate-900 leading-tight group-hover:text-sky-700 transition-colors">
                {{ businessTitle }}
              </span>
              <span class="block text-xs font-medium text-sky-700 uppercase tracking-wider">
                {{ businessCategory }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
            <a href="#about" class="hover:text-sky-700 transition-colors">About</a>
            <a href="#services" class="hover:text-sky-700 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-sky-700 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-sky-700 transition-colors">Hours</a>
            <a href="#location" class="hover:text-sky-700 transition-colors">Location</a>
            <a href="#faq" class="hover:text-sky-700 transition-colors">FAQ</a>
            <a href="#contact" class="hover:text-sky-700 transition-colors">Contact</a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a
              :href="rawPhoneUrl"
              class="inline-flex items-center justify-center gap-2 px-4 py-2 rounded-lg bg-sky-600 hover:bg-sky-700 text-white text-sm font-semibold shadow-xs hover:shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" />
              <span>Call Clinic</span>
            </a>
          </div>

          <!-- Mobile menu toggle -->
          <button
            type="button"
            class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle Navigation Menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="mobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700"
          @click="closeMobileMenu"
        >About Clinic</a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700"
          @click="closeMobileMenu"
        >Dental Care</a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700"
          @click="closeMobileMenu"
        >Patient Feedback</a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700"
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700"
          @click="closeMobileMenu"
        >Location & Directions</a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700"
          @click="closeMobileMenu"
        >FAQ</a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-sky-50 hover:text-sky-700"
          @click="closeMobileMenu"
        >Contact Us</a>

        <div class="pt-2">
          <a
            :href="rawPhoneUrl"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-sky-600 text-white font-semibold shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-gradient-to-b from-sky-50 via-white to-slate-50 border-b border-slate-200/60 overflow-hidden py-16 sm:py-24">
        <div class="absolute inset-0 bg-[radial-gradient(#0284c7_1px,transparent_1px)] [background-size:24px_24px] opacity-15 pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              
              <!-- Badges -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-2.5">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
                  <UIcon name="i-lucide-shield-check" class="size-3.5 text-sky-600" />
                  Primary Dental Care
                </span>
                <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-amber-50 text-amber-800 text-xs font-semibold border border-amber-200">
                  <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" />
                  <span>5.0 Rating</span>
                </span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-none">
                {{ businessTitle }}
              </h1>

              <!-- Subtitle -->
              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                Dedicated primary dental care in {{ borough }}, {{ city }}. Providing gentle consultations, oral health check-ups, and trusted primary care for patients.
              </p>

              <!-- Action Buttons -->
              <div class="pt-2 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a
                  :href="rawPhoneUrl"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-base shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ businessPhone }}</span>
                </a>

                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-700 font-semibold text-base border border-slate-300 shadow-xs hover:border-slate-400 transition-all"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 text-sky-600" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Key Highlights snippet -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-left">
                <div class="p-3 rounded-lg bg-white/80 border border-slate-200/60 shadow-2xs">
                  <span class="block text-xs font-semibold text-slate-500 uppercase">Location</span>
                  <span class="block text-sm font-bold text-slate-800 truncate">{{ borough }}</span>
                </div>
                <div class="p-3 rounded-lg bg-white/80 border border-slate-200/60 shadow-2xs">
                  <span class="block text-xs font-semibold text-slate-500 uppercase">City</span>
                  <span class="block text-sm font-bold text-slate-800">{{ city }}</span>
                </div>
                <div class="col-span-2 sm:col-span-1 p-3 rounded-lg bg-white/80 border border-slate-200/60 shadow-2xs">
                  <span class="block text-xs font-semibold text-slate-500 uppercase">Today's Hours</span>
                  <span class="block text-sm font-bold text-sky-700">
                    {{ todayHoursObj ? todayHoursObj.hoursText : '10:30 AM – 1:00 PM' }}
                  </span>
                </div>
              </div>

            </div>

            <!-- Right Visual Card -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="w-full max-w-md bg-white rounded-2xl shadow-xl border border-slate-200/80 overflow-hidden relative group">
                <!-- Thumbnail if available -->
                <div v-if="thumbnailImg && !imageErrors['hero']" class="relative aspect-video sm:aspect-4/3 bg-slate-100 overflow-hidden">
                  <img
                    :src="thumbnailImg"
                    :alt="`${businessTitle} Dental Clinic`"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                    @error="handleImageError('hero')"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-slate-900/60 via-transparent to-transparent"></div>
                  <div class="absolute bottom-3 left-3 right-3 text-white">
                    <span class="inline-block px-2.5 py-0.5 rounded-md bg-sky-600/90 text-xs font-semibold uppercase tracking-wider backdrop-blur-xs">
                      Clinic View
                    </span>
                  </div>
                </div>

                <!-- Fallback illustration card if image missing -->
                <div v-else class="p-8 bg-gradient-to-br from-sky-500 to-sky-700 text-white text-center flex flex-col items-center justify-center min-h-[260px]">
                  <div class="size-16 rounded-full bg-white/20 flex items-center justify-center mb-4 backdrop-blur-xs">
                    <UIcon name="i-lucide-hospital" class="size-8 text-white" />
                  </div>
                  <h3 class="text-xl font-bold">{{ businessTitle }}</h3>
                  <p class="text-sky-100 text-sm mt-1">{{ businessCategory }} in {{ city }}</p>
                </div>

                <!-- Clinic Details Summary -->
                <div class="p-6 space-y-4">
                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-sky-50 text-sky-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div class="text-sm">
                      <span class="font-semibold text-slate-900 block">Address</span>
                      <span class="text-slate-600 line-clamp-2">{{ businessAddress }}</span>
                    </div>
                  </div>

                  <div class="flex items-center gap-3">
                    <div class="p-2 rounded-lg bg-sky-50 text-sky-700 shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div class="text-sm">
                      <span class="font-semibold text-slate-900 block">Phone</span>
                      <a :href="rawPhoneUrl" class="text-sky-700 font-medium hover:underline">{{ businessPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-center gap-3">
                    <div class="p-2 rounded-lg bg-sky-50 text-sky-700 shrink-0">
                      <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                    </div>
                    <div class="text-sm">
                      <span class="font-semibold text-slate-900 block">Patient Review</span>
                      <span class="text-slate-600">5.0 / 5.0 Rating</span>
                    </div>
                  </div>

                  <a
                    :href="rawPhoneUrl"
                    class="mt-2 w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm transition-colors"
                  >
                    <UIcon name="i-lucide-calendar" class="size-4 text-sky-400" />
                    <span>Inquire for Appointment</span>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Clinic Highlights Section -->
      <section class="py-12 bg-white border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center mx-auto mb-2">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <div class="text-2xl font-black text-slate-900">5.0 / 5.0</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-0.5">Top Rated Patient Care</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center mx-auto mb-2">
                <UIcon name="i-lucide-check-circle" class="size-5" />
              </div>
              <div class="text-2xl font-black text-slate-900">Primary Care</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-0.5">Dental Consultations</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center mx-auto mb-2">
                <UIcon name="i-lucide-building-2" class="size-5" />
              </div>
              <div class="text-2xl font-black text-slate-900">D.H.A Phase II</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-0.5">Karachi Location</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center mx-auto mb-2">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div class="text-2xl font-black text-slate-900">6 Days / Wk</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-0.5">Morning Sessions</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="size-3.5" />
                About Our Dental Practice
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Quality Dental Care in D.H.A Karachi
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                <strong class="text-slate-900">{{ businessTitle }}</strong> is a established primary dental care clinic situated in the commercial area of D.H.A Phase II Extension, Karachi.
              </p>

              <p class="text-base text-slate-600 leading-relaxed">
                We focus on providing patient-centered dental consultations and essential oral health maintenance in a clean, professional environment. Whether you require routine oral check-ups or primary dental care advice, our clinic serves residents and families across the Defence Housing Authority area.
              </p>

              <div class="pt-2 space-y-3">
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-emerald-100 text-emerald-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Primary Oral Health Care</h3>
                    <p class="text-xs text-slate-500">Focused check-ups and diagnostic dental consultations.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-emerald-100 text-emerald-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Convenient D.H.A Location</h3>
                    <p class="text-xs text-slate-500">Located in Phase 2 Commercial Area, easily reachable across Karachi.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-emerald-100 text-emerald-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Patient-Reviewed Service</h3>
                    <p class="text-xs text-slate-500">Recognized by patients for attentive and dependable care.</p>
                  </div>
                </div>
              </div>

            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-md space-y-6">
                <div class="border-b border-slate-100 pb-4">
                  <h3 class="text-xl font-bold text-slate-900">Clinic Summary</h3>
                  <p class="text-xs text-slate-500">Essential facts and contact parameters</p>
                </div>

                <dl class="space-y-4 text-sm">
                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">Practice Category</dt>
                    <dd class="font-bold text-slate-900">{{ businessCategory }}</dd>
                  </div>

                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">Borough / Area</dt>
                    <dd class="font-semibold text-slate-800 text-right max-w-[220px]">{{ borough }}</dd>
                  </div>

                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">City & Country</dt>
                    <dd class="font-semibold text-slate-800">{{ city }}, Pakistan</dd>
                  </div>

                  <div class="flex justify-between py-2 border-b border-slate-100">
                    <dt class="text-slate-500 font-medium">Direct Phone</dt>
                    <dd class="font-bold text-sky-700">
                      <a :href="rawPhoneUrl" class="hover:underline">{{ businessPhone }}</a>
                    </dd>
                  </div>

                  <div class="flex justify-between py-2">
                    <dt class="text-slate-500 font-medium">Clinic Rating</dt>
                    <dd class="font-bold text-amber-600 flex items-center gap-1">
                      <span>5.0 Stars</span>
                      <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                    </dd>
                  </div>
                </dl>

                <div class="pt-2">
                  <a
                    :href="rawPhoneUrl"
                    class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-sm shadow-xs transition-colors"
                  >
                    <UIcon name="i-lucide-phone" class="size-4" />
                    <span>Call for Info: {{ businessPhone }}</span>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 sm:py-24 bg-white scroll-mt-20 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-activity" class="size-3.5" />
              Services Offered
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Primary Dental Care Offerings
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Essential dental healthcare services focused on maintaining your oral health and wellbeing.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Consultations</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Comprehensive oral health assessments, initial consultations, and diagnostic reviews for routine or specific dental concerns.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-shield" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Primary Oral Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Fundamental dental care maintenance aimed at preserving tooth health, addressing general discomfort, and preventing issues.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-sky-600 text-white flex items-center justify-center shadow-xs">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Preventive Guidance</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Professional advice on oral hygiene routines, diet considerations, and long-term tooth preservation techniques.
              </p>
            </div>

          </div>

          <!-- Mid-page Call to Action Band -->
          <div class="mt-16 bg-gradient-to-r from-sky-900 to-sky-800 rounded-3xl p-8 sm:p-12 text-white shadow-lg relative overflow-hidden">
            <div class="relative z-10 flex flex-col md:flex-row items-center justify-between gap-8">
              <div class="space-y-2 text-center md:text-left">
                <h3 class="text-2xl sm:text-3xl font-extrabold">Need a Dental Check-Up?</h3>
                <p class="text-sky-200 text-sm sm:text-base max-w-xl">
                  Contact {{ businessTitle }} directly to inquire about clinic timings or schedule a consultation.
                </p>
              </div>
              <a
                :href="rawPhoneUrl"
                class="shrink-0 px-8 py-4 rounded-xl bg-white hover:bg-sky-50 text-sky-900 font-bold text-base shadow-md transition-all hover:scale-105"
              >
                Call {{ businessPhone }}
              </a>
            </div>
          </div>

        </div>
      </section>

      <!-- Gallery Section (if valid images exist) -->
      <section v-if="validGalleryImages.length > 0" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-2xl mx-auto space-y-3">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-image" class="size-3.5" />
              Clinic Visuals
            </span>
            <h2 class="text-3xl font-extrabold text-slate-900">Gallery</h2>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="img in validGalleryImages"
              :key="img.id"
              class="group relative aspect-4/3 rounded-2xl overflow-hidden bg-slate-200 border border-slate-300 shadow-xs"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError(img.id)"
              />
              <div class="absolute inset-0 bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-medium text-white bg-slate-900/80 px-2.5 py-1 rounded-md backdrop-blur-xs">
                  {{ img.source }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-white scroll-mt-20 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-heart" class="size-3.5" />
              Patient Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-slate-600 text-base">
              Verified feedback from patients who have visited {{ businessTitle }}.
            </p>
          </div>

          <!-- Overall Rating Bar -->
          <div class="max-w-md mx-auto p-6 rounded-2xl bg-sky-50 border border-sky-100 text-center space-y-2">
            <div class="text-4xl font-black text-slate-900">5.0</div>
            <div class="flex items-center justify-center gap-1">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
            </div>
            <div class="text-xs font-medium text-slate-600">
              Based on Google patient feedback
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 max-w-5xl mx-auto">
            <div
              v-for="rev in validReviews"
              :key="rev.id"
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 flex flex-col justify-between space-y-6 shadow-2xs hover:shadow-md transition-shadow"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1">
                    <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.date }}</span>
                </div>

                <p class="text-slate-800 text-base italic leading-relaxed">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-200/60">
                <div v-if="rev.avatar" class="size-10 rounded-full overflow-hidden bg-slate-200 shrink-0">
                  <img
                    :src="rev.avatar"
                    :alt="rev.name"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                  />
                </div>
                <div v-else class="size-10 rounded-full bg-sky-700 text-white font-bold flex items-center justify-center text-sm shrink-0">
                  {{ rev.name.charAt(0) }}
                </div>

                <div class="overflow-hidden">
                  <a
                    :href="rev.authorUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="font-bold text-sm text-slate-900 hover:text-sky-700 transition-colors block truncate"
                  >
                    {{ rev.name }}
                  </a>
                  <span class="text-xs text-slate-500 block">Verified Patient</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto bg-white rounded-3xl p-8 sm:p-12 border border-slate-200/80 shadow-md space-y-8">
            
            <div class="text-center space-y-2">
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-clock" class="size-3.5" />
                Timings
              </span>
              <h2 class="text-3xl font-extrabold text-slate-900">Clinic Opening Hours</h2>
              <p class="text-sm text-slate-500">Timezone: {{ b?.timezone || 'Asia/Karachi' }}</p>
            </div>

            <div class="divide-y divide-slate-100">
              <div
                v-for="h in hoursData"
                :key="h.day"
                class="py-3.5 flex items-center justify-between text-sm sm:text-base px-3 rounded-lg transition-colors"
                :class="{ 'bg-sky-50 font-bold text-sky-900': h.isToday }"
              >
                <div class="flex items-center gap-2">
                  <span class="font-semibold text-slate-900">{{ h.day }}</span>
                  <span v-if="h.isToday" class="px-2 py-0.5 rounded-full bg-sky-600 text-white text-xs font-medium">
                    Today
                  </span>
                </div>

                <div>
                  <span v-if="h.isClosed" class="text-rose-600 font-semibold text-xs uppercase tracking-wider px-2.5 py-1 bg-rose-50 rounded-md">
                    Closed
                  </span>
                  <span v-else class="text-slate-700 font-medium">
                    {{ h.hoursText }}
                  </span>
                </div>
              </div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/60 text-xs text-slate-600 text-center space-y-1">
              <p class="font-semibold text-slate-800">Please Note:</p>
              <p>For urgent dental inquiries outside regular morning hours, please telephone the clinic directly.</p>
            </div>

          </div>
        </div>
      </section>

      <!-- Location & Directions Section -->
      <section id="location" class="py-16 sm:py-24 bg-white scroll-mt-20 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="size-3.5" />
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Clinic Location</h2>
            <p class="text-slate-600 text-base">
              Conveniently situated in Defence Housing Authority, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address details -->
            <div class="lg:col-span-5 space-y-6 bg-slate-50 p-8 rounded-3xl border border-slate-200/80">
              <div class="space-y-3">
                <h3 class="text-xl font-bold text-slate-900">Clinic Address</h3>
                <p class="text-slate-700 text-sm leading-relaxed">
                  {{ businessAddress }}
                </p>
              </div>

              <div class="space-y-3 pt-4 border-t border-slate-200">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <span class="block text-xs font-semibold text-slate-500 uppercase">Telephone</span>
                    <a :href="rawPhoneUrl" class="text-base font-bold text-slate-900 hover:text-sky-700">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-navigation" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <span class="block text-xs font-semibold text-slate-500 uppercase">Landmark / Zone</span>
                    <span class="text-sm text-slate-800 font-medium">D.H.A Phase 2 Commercial Area, Karachi</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 py-3.5 px-6 rounded-xl bg-sky-600 hover:bg-sky-700 text-white font-bold text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Interactive Map Embed -->
            <div class="lg:col-span-7 rounded-3xl overflow-hidden border border-slate-200/80 shadow-md h-[400px] bg-slate-100">
              <iframe
                title="Google Maps Location for Dr Shoaeb's Clinic"
                :src="embedMapUrl"
                width="100%"
                height="100%"
                style="border: 0"
                allowfullscreen="false"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20 border-t border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-3">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-3.5" />
              Information
            </span>
            <h2 class="text-3xl font-extrabold text-slate-900">Frequently Asked Questions</h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-white rounded-2xl border border-slate-200/80 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex cursor-pointer items-center justify-between gap-1.5 text-slate-900 font-bold text-base sm:text-lg">
                <span>{{ item.q }}</span>
                <span class="shrink-0 transition duration-300 group-open:-rotate-180 text-sky-600">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600 text-sm sm:text-base border-t border-slate-100 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-16 sm:py-24 bg-white scroll-mt-20 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-semibold uppercase tracking-wider">
              <UIcon name="i-lucide-mail" class="size-3.5" />
              Get In Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Contact {{ businessTitle }}</h2>
            <p class="text-slate-600 text-base">
              Have a question or require information regarding dental consultations? Reach out to us below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Column 1: Direct Contact Info -->
            <div class="lg:col-span-5 space-y-8 bg-slate-50 p-8 rounded-3xl border border-slate-200/80">
              <h3 class="text-2xl font-bold text-slate-900">Direct Contact Methods</h3>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-sky-600 text-white shrink-0 shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-500 uppercase">Phone</span>
                    <a :href="rawPhoneUrl" class="text-lg font-bold text-slate-900 hover:text-sky-700 block">
                      {{ businessPhone }}
                    </a>
                    <span class="text-xs text-slate-500">Available during morning clinic hours</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-sky-600 text-white shrink-0 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-500 uppercase">Clinic Location</span>
                    <span class="text-sm font-semibold text-slate-900 block leading-snug">
                      {{ businessAddress }}
                    </span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="p-3 rounded-xl bg-sky-600 text-white shrink-0 shadow-xs">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-500 uppercase">Operating Hours</span>
                    <span class="text-sm font-semibold text-slate-900 block">
                      Mon–Thu & Sat: 10:30 AM – 1:00 PM
                    </span>
                    <span class="text-xs text-rose-600 font-medium">Closed Friday & Sunday</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="rawPhoneUrl"
                  class="w-full inline-flex items-center justify-center gap-2 py-3.5 px-6 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-bold text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-phone-call" class="size-4 text-sky-400" />
                  <span>Call Us Directly</span>
                </a>
              </div>
            </div>

            <!-- Column 2: Email Inquiry Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-slate-200/80 shadow-md">
              <div class="space-y-2 mb-6">
                <h3 class="text-2xl font-bold text-slate-900">Send an Enquiry</h3>
                <p class="text-sm text-slate-600">
                  Fill in your details below. This form opens your email client with your message ready to send.
                </p>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                <!-- Honeypot Input -->
                <input
                  type="text"
                  name="website"
                  v-model="formState.honeypot"
                  tabindex="-1"
                  autocomplete="off"
                  aria-hidden="true"
                  class="hidden"
                />

                <div class="space-y-1.5">
                  <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase">
                    Full Name <span class="text-rose-500">*</span>
                  </label>
                  <input
                    id="contact-name"
                    type="text"
                    v-model="formState.name"
                    maxlength="100"
                    required
                    autocomplete="name"
                    placeholder="e.g. Ali Ahmed"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div class="space-y-1.5">
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      type="email"
                      v-model="formState.email"
                      maxlength="254"
                      required
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase">
                    Message / Dental Query <span class="text-rose-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    rows="4"
                    v-model="formState.message"
                    maxlength="2000"
                    required
                    placeholder="Describe your inquiry..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                  ></textarea>
                </div>

                <!-- Error alert -->
                <div v-if="formErrorMessage" aria-live="polite" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-xs font-medium">
                  {{ formErrorMessage }}
                </div>

                <!-- Success message -->
                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-medium space-y-1">
                  <p class="font-bold">Your email app should have opened.</p>
                  <p>If it did not, please call us directly at <a :href="rawPhoneUrl" class="underline font-bold">{{ businessPhone }}</a>.</p>
                </div>

                <div class="pt-2">
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full inline-flex items-center justify-center gap-2 py-3.5 px-6 rounded-xl bg-sky-600 hover:bg-sky-700 disabled:bg-slate-300 text-white font-bold text-sm shadow-md transition-all cursor-pointer min-h-[44px]"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Email Message' }}</span>
                  </button>
                </div>

                <p class="text-xs text-slate-500 text-center">
                  This form opens your default email client with your message prepared.
                </p>
              </form>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2.5">
              <div class="size-8 rounded-lg bg-sky-600 flex items-center justify-center text-white">
                <UIcon name="i-lucide-stethoscope" class="size-4" />
              </div>
              <span class="font-bold text-xl text-white">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Providing patient-centered primary dental care and consultations in {{ borough }}, {{ city }}, Pakistan.
            </p>
            <p class="text-xs text-slate-500">
              Address: {{ businessAddress }}
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-bold text-slate-200 uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Timings</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Clinic Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-bold text-slate-200 uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-sm text-slate-400">
              <li>
                <a :href="rawPhoneUrl" class="hover:text-white font-medium text-sky-400 transition-colors">
                  {{ businessPhone }}
                </a>
              </li>
              <li class="text-xs text-slate-500">
                Mon–Thu & Sat: 10:30 AM–1:00 PM
              </li>
              <li>
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white text-xs underline">
                  View on Google Maps
                </a>
              </li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Primary Dental Care • {{ city }}, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Fixed Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200/80 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="rawPhoneUrl"
          class="inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-sky-600 text-white font-bold text-sm shadow-xs active:bg-sky-700 min-h-[44px]"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>

        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs active:bg-slate-800 min-h-[44px]"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-sky-400" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
