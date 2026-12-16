<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * NUXT 4 LANDING PAGE GENERATOR
 * Business: Barrister & solicitor law firm
 * Archetype: Professional Services (Legal)
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Provided business data as fallback/source of truth
const staticData = {
  "longitude": 74.4307657,
  "title": "Barrister & solicitor law firm",
  "category": "Law firm",
  "address": "sattar, Main Grand Trunk Rd, chungi wara Wara Sittar, Lahore, 54000, Pakistan",
  "open_hours": {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["11 AM–7:30 PM"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  "phone": "+92 308 4290619",
  "review_count": 1,
  "review_rating": 5,
  "latitude": 31.5893002,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLezRCDcRXlckKWK-xfKJ3CJG3bLJPEUhlcXwIAnrZBjbEO7VX0BbODUv2KWiMMS4uOQXyu5u-RiShBenMtoxxk5sA4g1Piu9Dhfop-SZvpfCApplsfPd8X6OUkDERbykJG4Dmm8=w408-h725-k-no",
  "timezone": "Asia/Karachi",
  "complete_address": {
    "borough": "chungi wara Wara Sittar",
    "street": "sattar, Main Grand Trunk Rd",
    "city": "Lahore",
    "postal_code": "54000",
    "country": "PK"
  },
  "user_reviews": [
    {
      "Name": "Zeeshan Shafiq",
      "Rating": 5,
      "When": "10 months ago",
      "published_at": "2026-01-16T00:12:18.907955Z"
    }
  ]
}

const b = computed(() => live.value || staticData)

// --- Helpers ---

const cleanStr = (v: unknown) => (typeof v === 'string' ? v.trim() : '')
const hasVal = (v: unknown) => !!cleanStr(v) && cleanStr(v).toLowerCase() !== 'n/a'

const formattedAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.postal_code, addr.country]
    .filter(Boolean)
    .join(', ')
})

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(formattedAddress.value)}`
})

const googleMapsEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  return `https://maps.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&z=15&output=embed`
})

// --- SEO & Meta ---

const pageTitle = `${b.value?.title || 'Barrister & Solicitor'} | ${b.value?.category || 'Law Firm'} in ${b.value?.complete_address?.city || 'Lahore'}`
const pageDesc = `Professional legal representation by ${b.value?.title || 'our law firm'} in ${b.value?.complete_address?.city || 'Lahore'}. Specialists in legal advocacy, available 24/7 for your legal needs.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineWebSite({ name: b.value?.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: times?.[0] === 'Open 24 hours' ? '00:00' : (times?.[0]?.split('–')?.[0] || '09:00'),
      closes: times?.[0] === 'Open 24 hours' ? '23:59' : (times?.[0]?.split('–')?.[1] || '17:00')
    }))
  })
])

// --- State Management ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Inquiry from ${form.name}`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:?to=${encodeURIComponent('legal@example.com')}&subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Content Data ---

const services = [
  { 
    title: 'Litigation & Advocacy', 
    desc: 'Expert representation in civil and criminal courts, ensuring your rights are protected through rigorous advocacy.',
    icon: 'i-lucide-gavel'
  },
  { 
    title: 'Corporate Advisory', 
    desc: 'Providing sound legal frameworks for businesses, from startups to established enterprises in Lahore.',
    icon: 'i-lucide-briefcase'
  },
  { 
    title: 'Civil Lawsuits', 
    desc: 'Specializing in property disputes, contract disagreements, and family law matters with a focus on resolution.',
    icon: 'i-lucide-scale'
  },
  { 
    title: 'Constitutional Law', 
    desc: 'Navigating complex constitutional matters and fundamental rights protection for individuals and organizations.',
    icon: 'i-lucide-shield-check'
  }
]

const galleryImages = [
  { url: b.value?.thumbnail, type: 'business', alt: b.value?.title },
  { url: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1200&auto=format&fit=crop', type: 'stock', alt: 'Law library office' },
  { url: 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=1200&auto=format&fit=crop', type: 'stock', alt: 'Justice scale' },
  { url: 'https://images.unsplash.com/photo-1453723490681-801da14d462b?q=80&w=1200&auto=format&fit=crop', type: 'stock', alt: 'Courtroom building' }
].filter(i => !!i.url)

const highlights = computed(() => [
  { label: 'Rating', value: `${b.value?.review_rating || '5.0'} / 5.0`, icon: 'i-lucide-star' },
  { label: 'Reviews', value: `${b.value?.review_count || 1} Satisfied Clients`, icon: 'i-lucide-users' },
  { label: 'Availability', value: '24/7 Legal Support', icon: 'i-lucide-clock' },
  { label: 'Location', value: b.value?.complete_address?.city || 'Lahore', icon: 'i-lucide-map-pin' }
])

</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
    style="--brand: #1e293b; --brand-dark: #0f172a; --brand-soft: #f1f5f9; --brand-ink: #1e293b;">
    
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
            <UIcon name="i-lucide-scale" class="text-white size-5" />
          </div>
          <span class="font-bold text-lg tracking-tight text-slate-900 line-clamp-1">{{ b?.title }}</span>
        </div>

        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['Services', 'About', 'Reviews', 'Contact']" :key="item" 
            :href="`#${item.toLowerCase()}`" 
            class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ item }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-5">
            Contact Now
          </UButton>
        </div>

        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-slate-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="item in ['Services', 'About', 'Reviews', 'Contact']" :key="item" 
            :href="`#${item.toLowerCase()}`" 
            @click="isMenuOpen = false"
            class="text-lg font-medium text-slate-900 border-b border-slate-50 pb-2">
            {{ item }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block class="bg-(--brand) text-white py-4 text-lg">
            Call {{ b?.phone }}
          </UButton>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge color="neutral" variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink) font-semibold px-3 py-1">
                {{ b?.category }} in {{ b?.complete_address?.city }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
                Professional Legal Advocacy & Solicitor Services
              </h1>
              <p class="text-lg text-slate-600 mb-8 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Welcome to {{ b?.title }}, where legal excellence meets dedicated client care. Based on Main GT Road, Lahore, we provide comprehensive legal counsel and representation 24/7 for individuals and corporate clients.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton :href="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 shadow-lg shadow-slate-200">
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  Free Consultation
                </UButton>
                <UButton href="#services" variant="ghost" size="xl" class="text-slate-700 hover:bg-slate-50 px-8 py-4">
                  Our Expertise
                </UButton>
              </div>
              
              <div class="mt-10 flex items-center justify-center lg:justify-start gap-6 grayscale opacity-70">
                <div v-for="h in highlights" :key="h.label" class="flex items-center gap-2">
                  <UIcon :name="h.icon" class="size-5 text-(--brand-ink)" />
                  <span class="text-xs font-bold uppercase tracking-wider text-slate-500">{{ h.value }}</span>
                </div>
              </div>
            </div>

            <div class="mt-12 lg:mt-0 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl aspect-4/3 lg:aspect-square">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=1000&auto=format&fit=crop'" 
                  alt="Barrister & Solicitor Law Firm Exterior/Interior"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1000&auto=format&fit=crop'"
                >
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 to-transparent flex items-end p-8">
                  <p class="text-white font-medium text-lg leading-relaxed italic">
                    "Law is not just about rules, it is about justice and advocacy for every citizen."
                  </p>
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl hidden sm:block border border-slate-100 max-w-xs">
                <div class="flex items-center gap-3 mb-3">
                  <UIcon name="i-lucide-check-circle" class="text-green-600 size-6" />
                  <span class="font-bold text-slate-900">Verified Practice</span>
                </div>
                <p class="text-xs text-slate-500 leading-normal">
                  Our firm is recognized for its high rating and commitment to legal standards in Pakistan.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Our Legal Expertise</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">
              We offer specialized legal services across multiple disciplines, combining local knowledge with global legal standards.
            </p>
          </div>
          
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="s in services" :key="s.title" class="bg-white p-8 rounded-2xl border border-slate-100 hover:border-(--brand) transition-all group shadow-sm hover:shadow-md">
              <div class="size-12 rounded-lg bg-slate-50 flex items-center justify-center mb-6 group-hover:bg-(--brand-soft) transition-colors">
                <UIcon :name="s.icon" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ s.title }}</h3>
              <p class="text-sm text-slate-500 leading-relaxed">{{ s.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="w-full lg:w-1/2 order-2 lg:order-1">
              <h2 class="text-3xl lg:text-4xl font-bold text-slate-900 mb-6">Advocating for Justice Since our Inception</h2>
              <div class="space-y-4 text-slate-600 leading-relaxed text-pretty">
                <p>
                  {{ b?.title }} is a prominent legal firm based in the historic city of Lahore. We operate with a core philosophy: providing accessible, high-quality legal representation to those in need. Our location on Main Grand Trunk Road serves as a hub for clients across the borough and surrounding areas.
                </p>
                <p>
                  Our practice encompasses the roles of both Barristers and Solicitors, allowing us to handle everything from detailed legal documentation to vigorous courtroom advocacy. We are one of the few firms in the region offering 24-hour availability during the week, reflecting our commitment to being there when legal emergencies strike.
                </p>
                <p>
                  Whether you are seeking advice on property law, dealing with a criminal matter, or navigating complex corporate disputes, our team provides personalized attention to every case. We pride ourselves on the trust our clients place in us, as reflected in our perfect rating from the community.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-2 gap-8">
                <div>
                  <p class="text-4xl font-bold text-(--brand-ink) mb-1">100%</p>
                  <p class="text-sm font-medium text-slate-500">Client Satisfaction</p>
                </div>
                <div>
                  <p class="text-4xl font-bold text-(--brand-ink) mb-1">24/7</p>
                  <p class="text-sm font-medium text-slate-500">Availability (M-F)</p>
                </div>
              </div>
            </div>
            <div class="w-full lg:w-1/2 order-1 lg:order-2 grid grid-cols-2 gap-4">
              <img v-for="img in galleryImages.slice(0, 2)" :key="img.url" 
                :src="img.url" 
                :alt="img.alt"
                class="rounded-xl object-cover w-full aspect-3/4 shadow-lg first:mt-8 last:mb-8"
                loading="lazy"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-2xl font-bold text-slate-900 mb-10 text-center">Inside Our Practice</h2>
          <div class="columns-1 sm:columns-2 lg:columns-3 gap-6 space-y-6">
            <div v-for="img in galleryImages" :key="img.url" class="relative group overflow-hidden rounded-2xl">
              <img :src="img.url" :alt="img.alt" class="w-full h-auto object-cover transition-transform duration-500 group-hover:scale-105" loading="lazy">
              <div v-if="img.type === 'business'" class="absolute top-4 left-4">
                <UBadge color="neutral" variant="solid" size="xs" class="bg-white/80 backdrop-blur-sm text-slate-900 border-none">Official Photo</UBadge>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row justify-between items-end mb-12 gap-6">
            <div class="text-left">
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Client Feedback</h2>
              <p class="text-slate-500">Read about the experiences of those we have represented.</p>
            </div>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 flex items-center gap-6">
              <div class="text-center">
                <p class="text-4xl font-black text-slate-900">{{ b?.review_rating || '5.0' }}</p>
                <div class="flex text-amber-400 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <p class="text-sm font-semibold text-slate-500 uppercase tracking-widest">{{ b?.review_count || 1 }} Total Review</p>
            </div>
          </div>

          <div class="grid lg:grid-cols-2 gap-8">
            <div v-for="review in (b?.user_reviews || [])" :key="review.review_id || review.Name" 
              class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs relative">
              <UIcon name="i-lucide-quote" class="absolute top-8 right-8 text-slate-100 size-12 -z-0" />
              <div class="relative z-10">
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                  <div>
                    <h4 class="font-bold text-slate-900">{{ review.Name }}</h4>
                    <p class="text-xs text-slate-400">{{ review.When || 'Recently' }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400 mb-4">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-slate-600 leading-relaxed italic">
                  {{ review.text_original || review.Description || 'No description provided, but the client left a perfect 5-star rating for our legal services.' }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div>
              <h2 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-(--brand-ink)" />
                Office Hours
              </h2>
              <div class="space-y-3 bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                  class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                  :class="{ 'text-(--brand-ink) font-bold bg-(--brand-soft)/50 -mx-4 px-4 rounded-lg': day === todayDay }"
                >
                  <span class="flex items-center gap-2">
                    {{ day }}
                    <UBadge v-if="day === todayDay" size="xs" color="neutral" variant="solid" class="bg-(--brand-ink) text-white text-[10px]">TODAY</UBadge>
                  </span>
                  <span class="text-slate-600">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                </div>
                <p class="text-xs text-slate-400 mt-6 text-center italic">
                  Note: We offer emergency 24/7 legal support on working days.
                </p>
              </div>
            </div>

            <!-- Map & Address -->
            <div>
              <h2 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                Visit Our Office
              </h2>
              <div class="bg-white rounded-2xl overflow-hidden shadow-sm border border-slate-100">
                <div class="p-6">
                  <p class="font-bold text-slate-900 mb-1">Our Location</p>
                  <p class="text-sm text-slate-500 mb-4">{{ formattedAddress }}</p>
                  <UButton :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" block variant="outline" class="border-slate-200 text-slate-700 hover:bg-slate-50">
                    Get Directions
                  </UButton>
                </div>
                <div class="h-[300px] w-full bg-slate-200">
                  <iframe 
                    v-if="formattedAddress"
                    :src="googleMapsEmbedUrl"
                    width="100%" 
                    height="100%" 
                    style="border:0;" 
                    allowfullscreen="false" 
                    loading="lazy" 
                    referrerpolicy="no-referrer-when-downgrade"
                  ></iframe>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-900 list-none">
                Do you provide 24/7 legal assistance?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, our firm operates 24 hours a day from Monday through Saturday. We understand that legal emergencies can happen at any time and we are committed to being available for our clients when they need us most.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-900 list-none">
                Where is your office located in Lahore?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are conveniently located on the Main Grand Trunk Road in Lahore (Wara Sittar). Our central location makes us accessible to clients from across the city and surrounding districts.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-900 list-none">
                What types of cases do you handle?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                As a firm of Barristers and Solicitors, we handle a wide range of legal matters including criminal defense, civil litigation, property disputes, family law, and corporate advisory services.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-900 list-none">
                How can I book a consultation?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                You can reach us directly via phone at {{ b?.phone }} or use the contact form on this website. Our team will get back to you promptly to schedule an initial consultation.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 lg:py-32 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-3xl lg:text-4xl font-bold mb-6">Contact our Legal Team</h2>
              <p class="text-slate-400 text-lg mb-10 leading-relaxed">
                Need legal advice or representation? Reach out to our firm today. We offer a confidential consultation to discuss the specifics of your case.
              </p>
              
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-slate-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-slate-300" />
                  </div>
                  <div>
                    <p class="text-xs font-bold uppercase tracking-widest text-slate-500 mb-1">Call Us</p>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold hover:text-slate-300 transition-colors">{{ b?.phone }}</a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-slate-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-slate-300" />
                  </div>
                  <div>
                    <p class="text-xs font-bold uppercase tracking-widest text-slate-500 mb-1">Our Office</p>
                    <p class="text-lg text-slate-300">{{ formattedAddress }}</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-slate-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="text-slate-300" />
                  </div>
                  <div>
                    <p class="text-xs font-bold uppercase tracking-widest text-slate-500 mb-1">Email Us</p>
                    <p class="text-lg text-slate-300">legal@example.com</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 lg:p-10 text-slate-900 shadow-2xl">
              <h3 class="text-2xl font-bold mb-6">Send an Enquiry</h3>
              
              <div v-if="formStatus === 'success'" class="bg-green-50 text-green-800 p-6 rounded-2xl border border-green-100 animate-in fade-in slide-in-from-bottom-2" aria-live="polite">
                <p class="font-bold mb-2 flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" />
                  Message Ready!
                </p>
                <p class="text-sm">Your email application should have opened with your inquiry details. If it did not, please send your message directly to <strong>legal@example.com</strong>.</p>
                <button @click="formStatus = 'idle'" class="mt-4 text-xs font-bold underline">Send another message</button>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-5">
                <input type="text" v-model="form.website" class="hidden" aria-hidden="true" tabindex="-1">
                
                <div>
                  <label for="name" class="block text-sm font-bold text-slate-700 mb-1">Full Name *</label>
                  <input type="text" id="name" v-model="form.name" required maxlength="100" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="Enter your full name">
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-1">Email Address *</label>
                    <input type="email" id="email" v-model="form.email" required maxlength="254" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="your@email.com">
                  </div>
                  <div>
                    <label for="phone" class="block text-sm font-bold text-slate-700 mb-1">Phone Number</label>
                    <input type="tel" id="phone" v-model="form.phone" maxlength="30" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" placeholder="+92 ...">
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-1">Legal Inquiry / Message *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none" placeholder="Briefly describe your legal needs..."></textarea>
                </div>

                <p class="text-[10px] text-slate-400 italic">
                  Note: Submitting this form opens your device's email application. Your inquiry is confidential and handled with care.
                </p>

                <UButton type="submit" block size="xl" :loading="formStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl shadow-lg shadow-slate-100">
                  Send Legal Inquiry
                </UButton>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 py-12 border-t border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-scale" class="text-(--brand-ink) size-6" />
              <span class="font-black text-xl tracking-tighter">{{ b?.title }}</span>
            </div>
            <p class="text-sm text-slate-500 max-w-sm leading-relaxed">
              Expert barristers and solicitors serving Lahore. Committed to delivering justice, advocacy, and comprehensive legal frameworks since our inception.
            </p>
          </div>
          
          <div>
            <p class="font-bold text-slate-900 mb-6">Navigation</p>
            <ul class="space-y-3 text-sm">
              <li><a href="#services" class="text-slate-500 hover:text-(--brand-ink)">Legal Expertise</a></li>
              <li><a href="#about" class="text-slate-500 hover:text-(--brand-ink)">About the Firm</a></li>
              <li><a href="#reviews" class="text-slate-500 hover:text-(--brand-ink)">Reviews</a></li>
              <li><a href="#contact" class="text-slate-500 hover:text-(--brand-ink)">Contact</a></li>
            </ul>
          </div>

          <div>
            <p class="font-bold text-slate-900 mb-6">Office Info</p>
            <ul class="space-y-3 text-sm">
              <li class="flex items-center gap-2 text-slate-500">
                <UIcon name="i-lucide-phone" class="size-4" /> {{ b?.phone }}
              </li>
              <li class="flex items-start gap-2 text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-1 shrink-0" /> 
                <span class="line-clamp-2">{{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-400 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a :href="googleMapsUrl" target="_blank" class="hover:text-slate-600">Google Maps</a>
            <span class="hidden md:inline">|</span>
            <span class="uppercase tracking-widest text-[10px]">Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] shadow-[0_-10px_30px_rgba(0,0,0,0.1)]">
      <div class="flex gap-3">
        <UButton :to="`tel:${b?.phone}`" block class="flex-1 bg-(--brand) text-white h-12 font-bold rounded-xl">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Firm
        </UButton>
        <UButton :to="googleMapsUrl" target="_blank" class="flex-1 bg-white text-slate-900 border border-slate-200 h-12 font-bold rounded-xl">
          <UIcon name="i-lucide-navigation" class="mr-2 text-slate-500" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

body {
  @apply selection:bg-slate-200 selection:text-slate-900;
}

/* Custom scrollbar for premium feel */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #e2e8f0;
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #cbd5e1;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}
</style>
</template>
