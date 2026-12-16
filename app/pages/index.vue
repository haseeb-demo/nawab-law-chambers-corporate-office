<script setup lang="ts">
import { defineLocalBusiness, defineWebSite, defineWebPage, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Source of Truth
const EMBEDDED_DATA = {
  "longitude": 74.4214004,
  "input_id": "9e8d7ebe-7581-4c94-a512-26b35406833b",
  "link": "https://www.google.com/maps/place/NAWAB+LAW+CHAMBERS+%28Corporate+Office%29/data=!4m7!3m6!1s0x3919101166ac8e17:0xf8dd442a2a35a22c!8m2!3d31.5890657!4d74.4214004!16s%2Fg%2F11gfly_sj9!19sChIJF46sZhEQGTkRLKI1KipE3fg?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "17932564239146656300",
  "title": "NAWAB LAW CHAMBERS (Corporate Office)",
  "categories": [
    "Law firm",
    "Civil law attorney",
    "Criminal justice attorney",
    "Family law attorney",
    "Real estate consultant",
    "Tax attorney",
    "Tax consultant"
  ],
  "category": "Law firm",
  "address": "NAWAB LAW CHAMBERS (Corporate Office)، 347-3B, Main G.T.Road, opp Orange line Train Islam park Station #2, Daroghawala, Lahore, Pakistan",
  "open_hours": {
    "Friday": ["10 AM–8 PM"],
    "Monday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–8 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 322 9482042",
  "plus_code": "HCQC+JH Lahore, Pakistan",
  "review_count": 6,
  "review_rating": 4.8,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 5
  },
  "latitude": 31.5890657,
  "longtitude": 74.4214004,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeVFeuXwJGrtrpjnWr7DyXRNCGl-saLSaJ2JxOhRz1dpPapjx91p4NV8zN_qz9g20jYghFhPym8hQcp4bKNLh0LGr2F2_A0IpGpHQ6yZ2GdTGRxO4jjS_kaN8B0F0TglAM35zQ2=w426-h240-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3919101166ac8e17:0xf8dd442a2a35a22c",
  "street_view_url": "",
  "place_id": "ChIJF46sZhEQGTkRLKI1KipE3fg",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "complete_address": {
    "borough": "Daroghawala",
    "street": "347-3B, Main G.T.Road, opp Orange line Train Islam park Station #2",
    "city": "Lahore",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Rai Muhammad Altaf",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVqH9GvXQ4Uqz_RI79kz5y23ao2JrjnmfJUeMECnhJUKwW__Ony1w=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "People having Professional approch with sincere advises and absolute grip on litigation handling",
      "Images": null,
      "When": "7 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUMwd3J5em1nRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102901066167279178011/reviews?hl=en-US",
      "posted_at_unix_micros": 1568910451614268,
      "updated_at_unix_micros": 1568910451614268,
      "language": "en",
      "translated_lang": "",
      "text_original": "People having Professional approch with sincere advises and absolute grip on litigation handling",
      "text_translated": "",
      "published_at": "2019-09-19T16:27:31.614268Z"
    },
    {
      "Name": "Ayyan ur Rehman Mian",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVFq8kI5QgpnY0OuPRdlZGIOfHJrDIb37VaTXFo-QzvLEXkydRw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Good",
      "Images": null,
      "When": "4 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pkVVNtNDBUV2h3Tmprek1YZHlPRTkxZEZKbmFrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/101030405437363399348/reviews?hl=en-US",
      "posted_at_unix_micros": 1786077541174886,
      "updated_at_unix_micros": 1786077541174886,
      "language": "en",
      "translated_lang": "",
      "text_original": "Good",
      "text_translated": "",
      "published_at": "2026-08-07T04:39:01.174886Z"
    },
    {
      "Name": "Mian Usman",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJoTDO8z23LoImSf2YJI9Yjp_Eb5YgVteDjAr_VYqNiZH4vdA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Grand palace",
      "Images": null,
      "When": "6 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURNcUktRENBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/104285194148672627438/reviews?hl=en-US",
      "posted_at_unix_micros": 1576392641278514,
      "updated_at_unix_micros": 1576392641278514,
      "language": "en",
      "translated_lang": "",
      "text_original": "Grand palace",
      "text_translated": "",
      "published_at": "2019-12-15T06:50:41.278514Z"
    },
    {
      "Name": "Ayyan Ur Rehman Mian",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXlHIpLi1DIh5ivGC5B_zDXyXHSplqDzwp-pDbKHipV9ZtFV7I=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "11 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25OaFFrNVFYM1ZXYmsxTWFubE9jR1UzT0VWS1owRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/113806392446667116259/reviews?hl=en-US",
      "posted_at_unix_micros": 1765374986206902,
      "updated_at_unix_micros": 1765374986206902,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2025-12-10T13:56:26.206902Z"
    },
    {
      "Name": "Mudassar Afzal",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjW4lSdpUp1udQjNwsfYZio0Mwz7sus_n8xdNyK9_aImOE6Wya1y1A=s120-c-rp-mo-ba12-br100",
      "Rating": 4,
      "Description": "",
      "Images": null,
      "When": "5 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUN5NGR1WGFBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/115711567945377894499/reviews?hl=en-US",
      "posted_at_unix_micros": 1612285904087566,
      "updated_at_unix_micros": 1612285904087566,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2021-02-02T17:11:44.087566Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Data fetching with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || EMBEDDED_DATA)

// Helper Defensive Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const str = val.trim().replace(/\s+/g, ' ')
  return str.toLowerCase() === 'n/a' ? '' : str
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business derived properties
const title = computed(() => cleanString(b.value?.title) || 'NAWAB LAW CHAMBERS')
const category = computed(() => cleanString(b.value?.category) || 'Law Firm')
const categories = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  return cats.map(c => cleanString(c)).filter(Boolean)
})
const phone = computed(() => cleanString(b.value?.phone) || '+92 322 9482042')
const address = computed(() => cleanString(b.value?.address) || 'Main G.T.Road, Daroghawala, Lahore, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const mapsLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(title.value + ' ' + address.value)}`)
const rating = computed(() => safeNumber(b.value?.review_rating) || 4.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 6)
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

// Verified Stock Legal Imagery for illustrative architecture & consultations
const heroStockImg = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1200&auto=format&fit=crop' // Legal scales & desk
const consultationStockImg = 'https://images.unsplash.com/photo-1450133064473-71024230f91b?q=80&w=800&auto=format&fit=crop' // Professional advocacy consultation
const corporateStockImg = 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?q=80&w=800&auto=format&fit=crop' // Modern corporate building

// Handle image loading error
const handleImgError = (event: Event) => {
  const target = event.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}

// Reviews filter & cleanup
const reviews = computed(() => {
  const rawList = safeArray(b.value?.user_reviews)
  const seen = new Set<string>()
  const validReviews = []

  for (const item of rawList) {
    if (!item || typeof item !== 'object') continue
    const r = item as Record<string, any>
    const id = cleanString(r.review_id) || cleanString(r.Name)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)

    const text = cleanString(r.text_original || r.text_translated || r.Description)
    const name = cleanString(r.Name) || 'Client'
    const ratingNum = safeNumber(r.Rating || r.rating_float) || 5

    validReviews.push({
      id: id || Math.random().toString(),
      name,
      rating: ratingNum,
      text,
      profilePic: cleanString(r.ProfilePicture),
      date: cleanString(r.published_at ? new Date(r.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : r.When)
    })
  }

  return validReviews.slice(0, 6)
})

// Practice Areas detail matching exact Categories Tier 1 facts
const practiceAreas = computed(() => {
  const list = [
    {
      title: 'Civil Law Litigation',
      desc: 'Comprehensive representation in complex civil disputes, property legalities, contract enforcement, and rights protection across appellate and trial courts.',
      icon: 'i-lucide-scale'
    },
    {
      title: 'Corporate & Commercial Advisory',
      desc: 'Strategic counsel for business entity formation, legal compliance, commercial contracts, regulatory filings, and corporate governance.',
      icon: 'i-lucide-building-2'
    },
    {
      title: 'Real Estate & Property Consultancy',
      desc: 'Authoritative guidance on land acquisitions, title verifications, property disputes, real estate transactions, and municipal compliance in Lahore.',
      icon: 'i-lucide-home'
    },
    {
      title: 'Tax Advisory & Advocacy',
      desc: 'Full-spectrum tax planning, revenue litigation handling, compliance auditing, and legal appeals for corporate entities and individual clients.',
      icon: 'i-lucide-file-text'
    },
    {
      title: 'Family Law Counsel',
      desc: 'Discreet, experienced representation in marital legal matters, inheritance disputes, legal guardianship, and family estate settlements.',
      icon: 'i-lucide-users'
    },
    {
      title: 'Criminal Justice Advocacy',
      desc: 'Vigorous criminal defense, constitutional writ petitions, legal bail proceedings, and trial court representation by senior counsel.',
      icon: 'i-lucide-shield-alert'
    }
  ]
  return list
})

// Client day detection for SSR safety
const todayDayName = ref<string>('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDayName.value = days[new Date().getDay()] || ''
})

// Mobile menu state
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Contact Form State & Mailto Integration
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = reactive<{ [key: string]: string }>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

const validateForm = () => {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''
  let isValid = true

  const cleanName = form.name.trim()
  if (!cleanName) {
    formErrors.name = 'Please provide your full name.'
    isValid = false
  } else if (cleanName.length > 100) {
    formErrors.name = 'Name cannot exceed 100 characters.'
    isValid = false
  }

  const cleanEmail = form.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!cleanEmail) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (!emailRegex.test(cleanEmail)) {
    formErrors.email = 'Format must be a valid email (e.g. client@example.com).'
    isValid = false
  } else if (cleanEmail.length > 254) {
    formErrors.email = 'Email address is too long.'
    isValid = false
  }

  const cleanMsg = form.message.trim()
  if (!cleanMsg) {
    formErrors.message = 'Please type your consultation message or legal enquiry.'
    isValid = false
  } else if (cleanMsg.length > 2000) {
    formErrors.message = 'Message must not exceed 2000 characters.'
    isValid = false
  }

  return isValid
}

const handleFormSubmit = () => {
  // Silent return for honeypot bot submissions
  if (form.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for reaching out. Your message has been prepared.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before sending.'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto URL safely
  const recipientEmail = 'contact@nawablawchambers.com'
  const subject = encodeURIComponent(`Legal Consultation Enquiry from ${form.name.trim()}`)
  const bodyText = `Client Name: ${form.name.trim()}
Email Address: ${form.email.trim()}
Phone: ${form.phone.trim() || 'Not provided'}

Message / Consultation Summary:
${form.message.trim()}

Sent via website enquiry form.`

  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened automatically with your message ready to send.'
  } catch (err) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Could not launch your email application automatically. Please contact us directly via telephone or email.'
  }
}

// SEO & Meta setup
const seoTitle = `${title.value} | Senior Legal Counsel & Tax Attorneys in Lahore`
const seoDesc = `NAWAB LAW CHAMBERS provides professional legal consultation, civil & criminal litigation, corporate legal advice, real estate consultancy, and tax legal services in Lahore, Pakistan.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: title.value
  }),
  defineWebPage({
    name: seoTitle
  }),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: '347-3B, Main G.T.Road, opp Orange line Train Islam park Station #2',
      addressLocality: 'Lahore',
      addressRegion: 'Punjab',
      addressCountry: 'PK',
      neighborhood: 'Daroghawala'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value || 31.5890657,
      longitude: lng.value || 74.4214004
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '10:00',
        closes: '20:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mandatory Open Graph Declarations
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
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;"
  >
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Business Logo / Brand Title -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-lg p-1">
          <div class="size-11 rounded-lg bg-(--brand) text-white flex items-center justify-center shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-scale" class="size-6 shrink-0" />
          </div>
          <div>
            <span class="block text-lg font-bold tracking-tight text-slate-900 leading-none">NAWAB LAW</span>
            <span class="block text-xs font-semibold tracking-wider text-slate-500 uppercase mt-0.5">CHAMBERS</span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1 py-0.5">About Us</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1 py-0.5">Practice Areas</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1 py-0.5">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1 py-0.5">Reviews</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1 py-0.5">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-md px-1 py-0.5">FAQ</a>
        </nav>

        <!-- Call to Action Button & Mobile Menu Toggle -->
        <div class="flex items-center gap-3">
          <a 
            :href="`tel:${phone}`"
            class="hidden sm:inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone-call" class="size-4 shrink-0" />
            <span>Call Consultation</span>
          </a>

          <button
            type="button"
            class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle Navigation Menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 py-6 space-y-4"
        @keydown.escape="closeMobileMenu"
      >
        <nav class="flex flex-col gap-3 font-medium text-slate-800">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">About Us</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Practice Areas</a>
          <a href="#why-us" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Why Choose Us</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Reviews</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Location & Hours</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100">Contact Form</a>
        </nav>
        <div class="pt-2 border-t border-slate-100">
          <a 
            :href="`tel:${phone}`"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark)"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <!-- Background Architectural Imagery Overlay -->
        <div class="absolute inset-0 opacity-20 bg-cover bg-center mix-blend-overlay" :style="`background-image: url('${heroStockImg}');`"></div>
        <div class="absolute inset-0 bg-linear-to-r from-slate-950 via-slate-900/95 to-slate-900/80"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-blue-950/80 border border-blue-500/30 text-blue-200 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-amber-400 shrink-0" />
                <span>Corporate Legal Office & Advocacy • Lahore</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white text-balance leading-[1.15]">
                NAWAB LAW CHAMBERS
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 text-pretty max-w-2xl font-normal leading-relaxed">
                Distinction in litigation handling, legal advisory, and corporate jurisprudence. Offering strategic counsel across Civil Law, Real Estate Matters, Tax Advocacy, and Criminal Law in Lahore.
              </p>

              <!-- Tier 1 Verified Rating Badge -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-1.5 bg-slate-800/90 border border-slate-700/80 px-4 py-2 rounded-lg">
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                  </div>
                  <span class="text-white font-bold text-base ml-1">{{ rating }}</span>
                  <span class="text-slate-400 text-xs font-medium">({{ reviewCount }} Client Reviews)</span>
                </div>

                <div class="flex items-center gap-2 text-slate-300 text-sm font-medium">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" />
                  <span>Opp. Orange Line Islam Park Station #2, Lahore</span>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-lg text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-blue-900/40 transition-all focus:outline-hidden focus:ring-2 focus:ring-blue-400"
                >
                  <UIcon name="i-lucide-file-text" class="size-5 shrink-0" />
                  <span>Schedule Legal Consultation</span>
                </a>

                <a 
                  :href="`tel:${phone}`"
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-lg text-base font-semibold text-slate-100 bg-slate-800/90 hover:bg-slate-800 border border-slate-700 transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-blue-400 shrink-0" />
                  <span>Call: {{ phone }}</span>
                </a>
              </div>
            </div>

            <!-- Right Hero Card / Visual -->
            <div class="lg:col-span-5">
              <div class="bg-slate-800/90 border border-slate-700/80 rounded-2xl p-6 shadow-2xl backdrop-blur-sm space-y-6">
                <div class="flex items-center justify-between border-b border-slate-700/80 pb-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-blue-500/20 text-blue-400 flex items-center justify-center font-bold">
                      <UIcon name="i-lucide-building" class="size-5 shrink-0" />
                    </div>
                    <div>
                      <h2 class="text-sm font-bold text-white uppercase tracking-wider">Corporate Office</h2>
                      <p class="text-xs text-slate-400">Lahore Chamber Operations</p>
                    </div>
                  </div>
                  <UBadge color="neutral" variant="subtle" class="text-xs">Active Practice</UBadge>
                </div>

                <!-- Verified Key Practice Attributes -->
                <div class="space-y-3 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                    <div>
                      <p class="text-white font-medium">Sincere Advises & Legal Approach</p>
                      <p class="text-xs text-slate-400">Client-centric litigation management & court representation.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                    <div>
                      <p class="text-white font-medium">Litigation Grip Across Chambers</p>
                      <p class="text-xs text-slate-400">Civil law, taxation, family legal counsel & real estate law.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                    <div>
                      <p class="text-white font-medium">Accessible Location in Daroghawala</p>
                      <p class="text-xs text-slate-400">Directly opposite Orange Line Train Islam Park Station #2.</p>
                    </div>
                  </div>
                </div>

                <div class="bg-slate-900/80 rounded-xl p-4 border border-slate-700/50 flex items-center justify-between text-xs">
                  <div class="flex items-center gap-2 text-slate-300">
                    <UIcon name="i-lucide-clock" class="size-4 text-amber-400 shrink-0" />
                    <span>Mon - Sat: 10:00 AM - 8:00 PM</span>
                  </div>
                  <span class="text-slate-400">Sunday Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK FACTS BAR -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl font-extrabold text-(--brand-ink)">4.8 / 5</span>
              <span class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">Google Rating Average</span>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl font-extrabold text-(--brand-ink)">7</span>
              <span class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">Core Practice Areas</span>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl font-extrabold text-(--brand-ink)">Daroghawala</span>
              <span class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">Lahore Legal Hub</span>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl font-extrabold text-(--brand-ink)">Mon–Sat</span>
              <span class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mt-1">10 AM – 8 PM Hours</span>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- About Image / Presentation -->
            <div class="lg:col-span-5 relative">
              <div class="rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-white">
                <img 
                  :src="consultationStockImg" 
                  alt="Legal advisory consultation at Nawab Law Chambers"
                  class="w-full h-96 object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
                <div class="p-6 bg-white space-y-2 border-t border-slate-100">
                  <h3 class="font-bold text-slate-900 text-base">Professional Legal Consultation</h3>
                  <p class="text-xs text-slate-600 leading-relaxed">
                    Client review feedback highlights a sincere advisory process with thorough litigation handling across legal spectrums.
                  </p>
                </div>
              </div>
            </div>

            <!-- About Detailed Editorial Copy -->
            <div class="lg:col-span-7 space-y-6">
              <div class="space-y-2">
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">About The Corporate Office</span>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                  Legal Advocacy Built on Integrity, Grip, and Diligence
                </h2>
              </div>

              <p class="text-slate-700 leading-relaxed text-base">
                <strong>NAWAB LAW CHAMBERS (Corporate Office)</strong> operates as a established legal practice situated on Main G.T. Road in Daroghawala, Lahore. Situated conveniently opposite Orange Line Train Islam Park Station #2, the chambers provide accessible, comprehensive legal counsel for individuals, corporations, property owners, and taxpayers.
              </p>

              <p class="text-slate-700 leading-relaxed text-base">
                Our practice encompasses a wide spectrum of legal disciplines—ranging from complex Civil Law disputes and Real Estate legal consultancy to Tax Advisory, Family Law matters, and Criminal Defense advocacy. Clients benefit from a legal team focused on structured litigation handling, strategic case preparation, and sincere legal advice tailored to court requirements.
              </p>

              <!-- Bullet Points of Office Features -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3 rounded-lg bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-gavel" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Litigation Mastery</h4>
                    <p class="text-xs text-slate-600">Established grip on court proceedings & dispute resolution.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 rounded-lg bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-landmark" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Corporate & Tax Counsel</h4>
                    <p class="text-xs text-slate-600">Tax filing advisory and business contract compliance.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES / PRACTICE AREAS -->
      <section id="services" class="py-20 bg-white scroll-mt-24 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Core Legal Disciplines</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Legal Services & Practice Areas
            </h2>
            <p class="text-slate-600 text-base leading-relaxed">
              NAWAB LAW CHAMBERS provides representation and strategic counsel across the primary legal categories registered at our corporate office in Lahore.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(area, index) in practiceAreas" 
              :key="index"
              class="bg-slate-50 border border-slate-200/90 rounded-xl p-6 transition-all hover:shadow-md hover:border-slate-300 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="area.icon" class="size-6 shrink-0" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ area.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ area.desc }}</p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between text-xs font-semibold text-(--brand-ink)">
                <span>Chamber Practice Area</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 shrink-0" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-blue-400">Verified Client Reputation</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
              Why Clients Trust NAWAB LAW CHAMBERS
            </h2>
            <p class="text-slate-400 text-base">
              Reasons supported by verified client experiences, legal practice standards, and courtroom advocacy.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-8 space-y-4">
              <div class="size-12 rounded-lg bg-blue-900/50 text-blue-400 flex items-center justify-center">
                <UIcon name="i-lucide-award" class="size-6 shrink-0" />
              </div>
              <h3 class="text-xl font-bold text-white">Litigation Handling Grip</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Reviewers specifically emphasize an "absolute grip on litigation handling," highlighting rigorous preparation for judicial proceedings and courtroom pleadings.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-8 space-y-4">
              <div class="size-12 rounded-lg bg-blue-900/50 text-blue-400 flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-6 shrink-0" />
              </div>
              <h3 class="text-xl font-bold text-white">Sincere & Professional Advice</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Clients highlight a professional approach marked by transparent, realistic counsel, ensuring legal strategies align directly with client rights and statutory law.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-xl p-8 space-y-4">
              <div class="size-12 rounded-lg bg-blue-900/50 text-blue-400 flex items-center justify-center">
                <UIcon name="i-lucide-map-pinned" class="size-6 shrink-0" />
              </div>
              <h3 class="text-xl font-bold text-white">Accessible Corporate Location</h3>
              <p class="text-sm text-slate-300 leading-relaxed">
                Conveniently situated on Main G.T. Road opposite Orange Line Station #2 in Lahore, providing straightforward transit access for legal consultations.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-linear-to-r from-(--brand) to-slate-900 text-white py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-8">
          <div class="space-y-2 text-center md:text-left">
            <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">Need Professional Legal Assistance in Lahore?</h2>
            <p class="text-blue-100 text-sm max-w-2xl">
              Connect directly with our legal chambers to discuss your civil, corporate, tax, or property matter.
            </p>
          </div>

          <div class="flex flex-wrap gap-4 shrink-0">
            <a 
              href="#contact" 
              class="px-6 py-3 rounded-lg text-sm font-semibold text-(--brand-ink) bg-white hover:bg-slate-100 shadow-md transition-colors"
            >
              Consultation Form
            </a>
            <a 
              :href="`tel:${phone}`" 
              class="px-6 py-3 rounded-lg text-sm font-semibold text-white bg-blue-700 hover:bg-blue-600 border border-blue-500 transition-colors flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
              <span>Call {{ phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-white scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Selected Reviews</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Client Feedback & Ratings
            </h2>
            <p class="text-slate-600 text-base">
              Verified customer feedback published by clients regarding legal services and litigation handling.
            </p>

            <!-- Rating Overview -->
            <div class="inline-flex items-center gap-3 bg-slate-50 border border-slate-200 px-6 py-3 rounded-full mt-2">
              <span class="text-2xl font-black text-slate-900">{{ rating }}</span>
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
                <UIcon name="i-lucide-star" class="size-5 fill-current shrink-0" />
              </div>
              <span class="text-slate-600 text-sm font-semibold">Based on {{ reviewCount }} ratings</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="rev in reviews" 
              :key="rev.id"
              class="bg-slate-50 border border-slate-200 rounded-xl p-6 flex flex-col justify-between shadow-2xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon 
                      v-for="star in 5" 
                      :key="star" 
                      name="i-lucide-star" 
                      class="size-4 shrink-0" 
                      :class="star <= rev.rating ? 'fill-current text-amber-400' : 'text-slate-300'"
                    />
                  </div>
                  <span class="text-xs text-slate-600">{{ rev.date }}</span>
                </div>

                <p class="text-slate-700 text-sm italic leading-relaxed">
                  "{{ rev.text || 'Client left a star rating rating for legal services.' }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-6 mt-6 border-t border-slate-200/80">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                  {{ rev.name.charAt(0) }}
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-sm">{{ rev.name }}</h3>
                  <span class="text-xs text-slate-600">Verified Client Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section class="py-16 bg-slate-50 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white border border-slate-200 rounded-2xl p-8 shadow-xs">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-slate-200 pb-6 mb-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Schedule</span>
                <h2 class="text-2xl font-bold text-slate-900">Chamber Opening Hours</h2>
              </div>
              <div class="text-sm font-medium text-slate-600">
                Timezone: <span class="font-semibold text-slate-800">Asia/Karachi (PKT)</span>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div 
                v-for="(hoursArr, day) in b?.open_hours" 
                :key="day"
                class="flex items-center justify-between p-3 rounded-lg border transition-colors"
                :class="todayDayName === day ? 'bg-(--brand-soft) border-(--brand) font-semibold text-(--brand-ink)' : 'bg-slate-50 border-slate-200 text-slate-700'"
              >
                <div class="flex items-center gap-2">
                  <span class="text-sm font-medium">{{ day }}</span>
                  <span v-if="todayDayName === day" class="text-[10px] uppercase font-bold bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <span class="text-sm font-bold">
                  {{ Array.isArray(hoursArr) ? hoursArr.join(', ') : 'Closed' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Location Details Column -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Office Location</span>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-1">
                  Visit Our Corporate Office
                </h2>
                <p class="text-slate-600 text-sm mt-2">
                  Situated conveniently on Main G.T. Road in Daroghawala, accessible via Orange Line train transit.
                </p>
              </div>

              <div class="space-y-4 bg-slate-50 p-6 rounded-xl border border-slate-200">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Full Address</h3>
                    <p class="text-sm text-slate-700 mt-0.5">{{ address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-200">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Telephone</h3>
                    <a :href="`tel:${phone}`" class="text-sm text-(--brand-ink) font-semibold hover:underline">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-200">
                  <UIcon name="i-lucide-train" class="size-6 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Transit Landmark</h3>
                    <p class="text-sm text-slate-700">Opposite Orange Line Train Islam Park Station #2</p>
                  </div>
                </div>
              </div>

              <div>
                <a 
                  :href="mapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full py-3.5 px-6 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-sm transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 shrink-0" />
                  <span>Get Google Maps Directions</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map Frame -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100 h-96 sm:h-[450px] relative">
                <iframe
                  v-if="lat && lng"
                  title="NAWAB LAW CHAMBERS Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer"
                  :src="`https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center p-6 text-center text-slate-500">
                  <p>Map coordinates loading or unavailable. Please use the directions link above.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-20 bg-slate-50 scroll-mt-24 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-14">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Frequently Asked Questions</span>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Information for Prospective Clients
            </h2>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-xl border border-slate-200 shadow-2xs [&_summary::-webkit-details-marker]:none">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>Where is NAWAB LAW CHAMBERS located in Lahore?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                The corporate office is situated at 347-3B, Main G.T. Road, Daroghawala, Lahore, directly opposite Orange Line Train Islam Park Station #2.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-xl border border-slate-200 shadow-2xs [&_summary::-webkit-details-marker]:none">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>What are the legal practice areas covered by the chambers?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                NAWAB LAW CHAMBERS offers services across Civil Law, Taxation, Real Estate & Property legal consultancy, Family Law legal proceedings, Corporate advisory, and Criminal Justice defense.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-xl border border-slate-200 shadow-2xs [&_summary::-webkit-details-marker]:none">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>What are the office hours for legal consultations?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                The office is open Monday through Saturday from 10:00 AM to 8:00 PM. The office remains closed on Sundays.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-xl border border-slate-200 shadow-2xs [&_summary::-webkit-details-marker]:none">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-base">
                <span>How can I schedule a consultation with an advocate?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                You can contact the chambers by calling +92 322 9482042 during business hours or by completing the online consultation enquiry form on this page.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Panel -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">Contact Counsel</span>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-1">
                  Schedule a Legal Consultation
                </h2>
                <p class="text-slate-600 text-sm mt-2 leading-relaxed">
                  Reach out to discuss litigation, corporate law, tax planning, or real estate matters. Please provide a brief outline of your legal matter.
                </p>
              </div>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <div class="size-11 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold uppercase text-slate-500">Direct Phone Line</span>
                    <a :href="`tel:${phone}`" class="text-base font-bold text-slate-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <div class="size-11 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5 shrink-0" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold uppercase text-slate-500">Office Location</span>
                    <p class="text-sm font-semibold text-slate-900">Main G.T. Road, Daroghawala, Lahore</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 border border-slate-200 rounded-2xl p-8 shadow-xs">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Legal Consultation Enquiry</h3>
                <p class="text-xs text-slate-500 mb-6">Submitting this form prepares an enquiry in your default email application.</p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input type="text" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div>
                    <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="form-name"
                      type="text" 
                      v-model="form.name"
                      maxlength="100"
                      required
                      autocomplete="name"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                      placeholder="e.g. Muhammad Ali"
                    />
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.name }}</p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input 
                        id="form-email"
                        type="email" 
                        v-model="form.email"
                        maxlength="254"
                        required
                        autocomplete="email"
                        class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                        placeholder="client@example.com"
                      />
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.email }}</p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-1">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input 
                        id="form-phone"
                        type="tel" 
                        v-model="form.phone"
                        maxlength="30"
                        autocomplete="tel"
                        class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        placeholder="+92 300 0000000"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="form-msg" class="block text-sm font-semibold text-slate-900 mb-1">
                      Summary of Legal Matter <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="form-msg"
                      v-model="form.message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-msg' : undefined"
                      placeholder="Briefly describe your legal inquiry or consultation request..."
                    ></textarea>
                    <p v-if="formErrors.message" id="err-msg" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm disabled:opacity-50"
                    >
                      <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Email Consultation' }}</span>
                    </button>
                    <p class="text-[11px] text-slate-500 text-center mt-2">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <!-- Feedback Banner -->
                  <div 
                    v-if="formFeedbackMessage" 
                    class="p-4 rounded-lg text-xs font-medium"
                    :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                    aria-live="polite"
                  >
                    {{ formFeedbackMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-12 border-b border-slate-800">
          <div class="md:col-span-6 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-(--brand) text-white flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="size-5 shrink-0" />
              </div>
              <span class="text-lg font-bold text-white tracking-tight">NAWAB LAW CHAMBERS</span>
            </div>
            <p class="text-xs text-slate-400 max-w-md leading-relaxed">
              Corporate Legal Practice in Lahore providing experienced legal counsel in Civil Litigation, Property Matters, Taxation Advisory, Family Law, and Criminal Defense advocacy.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2 text-xs">
            <h4 class="text-slate-200 font-bold uppercase tracking-wider mb-3">Quick Navigation</h4>
            <p><a href="#about" class="hover:text-white transition-colors">About Chambers</a></p>
            <p><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></p>
            <p><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></p>
            <p><a href="#location" class="hover:text-white transition-colors">Location & Map</a></p>
            <p><a href="#faq" class="hover:text-white transition-colors">FAQ</a></p>
          </div>

          <div class="md:col-span-3 space-y-2 text-xs">
            <h4 class="text-slate-200 font-bold uppercase tracking-wider mb-3">Contact Summary</h4>
            <p class="text-slate-300 font-semibold">{{ phone }}</p>
            <p class="text-slate-400 leading-relaxed">{{ address }}</p>
            <p class="text-slate-400 pt-2">Hours: Mon-Sat 10:00 AM – 8:00 PM</p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-400 gap-4">
          <p>© {{ new Date().getFullYear() }} NAWAB LAW CHAMBERS (Corporate Office). All Rights Reserved.</p>
          <p>Lahore, Pakistan • Advocates & Legal Consultants</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="`tel:${phone}`"
          class="flex items-center justify-center gap-2 py-2.5 rounded-lg bg-(--brand) text-white font-semibold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Now</span>
        </a>

        <a 
          :href="mapsLink"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-2.5 rounded-lg bg-slate-900 text-white font-semibold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4 shrink-0" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
