<script setup lang="ts">
/**
 * Barrister & Solicitor Law Firm - Landing Page
 * Professionally art-directed legal service website for a Lahore-based firm.
 */

// 1. Data Fetching
const { data: bRaw } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Data Processing
const b = computed(() => {
  const d = bRaw.value || {}
  
  const clean = (val: any) => typeof val === 'string' ? val.trim() : ''
  const isOk = (val: any) => val && val !== 'N/A' && val !== 'null'

  return {
    title: clean(d.title) || 'Barrister & Solicitor Law Firm',
    category: clean(d.category) || 'Law Firm',
    address: clean(d.address),
    phone: clean(d.phone),
    web: clean(d.web_site),
    rating: Number(d.review_rating) || 0,
    reviewCount: Number(d.review_count) || 0,
    city: clean(d.complete_address?.city) || 'Lahore',
    borough: clean(d.complete_address?.borough) || 'Gulberg III',
    country: clean(d.complete_address?.country) || 'Pakistan',
    lat: Number(d.latitude),
    lng: Number(d.longitude || d.longtitude),
    hours: d.open_hours || null,
    reviews: Array.isArray(d.user_reviews) ? d.user_reviews : [],
    thumbnail: d.thumbnail || '',
    images: Array.isArray(d.images) ? d.images : []
  }
})

// 3. SEO & Meta
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const pageDesc = `Professional legal services at Barrister & Solicitor Law Firm in ${b.value.city}. Specializing in property law, civil litigation, and corporate consultancy with a 5-star reputation.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Images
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.borough,
      postalCode: '54000',
      addressCountry: b.value.country
    },
    geo: b.value.lat ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.reviewCount > 0 ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// 4. State Management
const isMenuOpen = ref(false)
const currentYear = new Date().getFullYear()
const today = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  // Accessibility: Handle escape to close menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Inquiry from ${form.name}`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:info@example.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 5. Helpers
const formatDays = (day: string, slots: string[]) => {
  if (!slots || slots.length === 0) return 'Closed'
  return slots.join(', ')
}

const getInitials = (name: string) => {
  return name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2)
}

const handleImageError = (e: Event) => {
  const target = e.target as HTMLImageElement
  target.style.display = 'none'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-slate-900 selection:text-white" :style="{
    '--brand': '#0f172a',
    '--brand-dark': '#020617',
    '--brand-soft': '#f1f5f9',
    '--brand-ink': '#1e293b'
  }">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 md:h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded flex items-center justify-center">
            <UIcon name="i-lucide-scale" class="text-white size-6" />
          </div>
          <span class="font-bold text-lg tracking-tight hidden sm:block">{{ b.title }}</span>
          <span class="font-bold text-lg tracking-tight sm:hidden">B&S Law</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            :to="`tel:${b.phone}`"
            color="black"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 rounded-md"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden size-10 flex items-center justify-center rounded-md hover:bg-slate-50 transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl md:hidden">
          <div class="flex flex-col p-4 gap-4">
            <a href="#about" @click="isMenuOpen = false" class="py-3 px-4 rounded-lg hover:bg-slate-50 font-medium">About</a>
            <a href="#services" @click="isMenuOpen = false" class="py-3 px-4 rounded-lg hover:bg-slate-50 font-medium">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="py-3 px-4 rounded-lg hover:bg-slate-50 font-medium">Reviews</a>
            <a href="#contact" @click="isMenuOpen = false" class="py-3 px-4 rounded-lg hover:bg-slate-50 font-medium">Contact</a>
            <UButton 
              :to="`tel:${b.phone}`"
              block
              size="lg"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white"
            >
              Call Us
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden bg-slate-900 text-white">
        <!-- Background Imagery -->
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop" 
            alt="Law firm interior with legal scales"
            class="w-full h-full object-cover opacity-30"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 py-20 w-full grid md:grid-cols-2 gap-12 items-center">
          <div class="max-w-2xl space-y-8 animate-in fade-in slide-in-from-bottom-8 duration-700">
            <div class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-md px-3 py-1 rounded-full border border-white/20">
              <span class="size-2 bg-emerald-400 rounded-full animate-pulse"></span>
              <span class="text-xs font-bold tracking-widest uppercase">{{ b.category }} & Solicitor</span>
            </div>
            
            <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-balance leading-[1.1]">
              Legal Excellence <span class="text-slate-400">&</span> Strategic Counsel
            </h1>
            
            <p class="text-lg md:text-xl text-slate-300 leading-relaxed text-pretty">
              Barrister & Solicitor Law Firm provides comprehensive legal representation in {{ b.city }}. From complex property litigation to corporate consultancy, our team delivers the visionary approach your case requires.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton 
                href="#contact"
                size="xl"
                class="bg-white text-slate-900 hover:bg-slate-100 font-bold px-8"
              >
                Book Consultation
              </UButton>
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phone}`"
                variant="outline"
                size="xl"
                class="border-white/30 text-white hover:bg-white/10 font-bold px-8"
              >
                <template #leading>
                  <UIcon name="i-lucide-phone" />
                </template>
                Contact Now
              </UButton>
            </div>

            <!-- Trust Signals -->
            <div v-if="b.reviewCount > 0" class="flex items-center gap-6 pt-8 border-t border-white/10">
              <div class="flex flex-col">
                <span class="text-3xl font-bold">5.0</span>
                <div class="flex gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current size-4" />
                </div>
              </div>
              <p class="text-sm text-slate-400 max-w-[140px]">
                Highly recommended by {{ b.reviewCount }} satisfied clients
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Stats Bar -->
      <section class="bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-8 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Location</span>
            <span class="font-bold text-slate-900">{{ b.borough }}, {{ b.city }}</span>
          </div>
          <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Reputation</span>
            <span class="font-bold text-slate-900">Top-Rated (100% 5★)</span>
          </div>
          <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Practice Areas</span>
            <span class="font-bold text-slate-900">Property & Civil</span>
          </div>
          <div class="flex flex-col items-center md:items-start text-center md:text-left gap-1">
            <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">Availability</span>
            <span class="font-bold text-emerald-600">Mon - Fri (9 AM - 6 PM)</span>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div class="relative aspect-4/5 rounded-2xl overflow-hidden shadow-2xl">
            <img 
              src="https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop" 
              alt="Professional legal workspace"
              class="w-full h-full object-cover"
              loading="lazy"
              referrerpolicy="no-referrer"
            />
            <div class="absolute bottom-6 right-6 bg-white p-6 rounded-xl shadow-lg max-w-xs hidden sm:block">
              <p class="text-sm italic text-slate-600 leading-relaxed">
                "Handle cases very efficiently. Teamwork is visible throughout the process."
              </p>
              <div class="mt-2 text-xs font-bold text-slate-400">— Verified Review</div>
            </div>
          </div>
          
          <div class="space-y-8">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 leading-tight">
              A Dedicated Approach to Complex Legal Matters
            </h2>
            <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
              <p>
                Based in Landmark Plaza, Jail Road, Barrister & Solicitor Law Firm stands as a pillar of legal competence in {{ b.city }}. We believe that every legal challenge deserves a visionary approach backed by a deep understanding of the law.
              </p>
              <p>
                Our firm is recognized for its patient and thorough approach to client relationships. We take the time to understand your unique case, explaining every step of the action plan to ensure you know exactly what to expect from the results.
              </p>
              <p>
                Whether you are navigating intricate property disputes or seeking strategic corporate advice, our devoted team is fully committed to handling your legal affairs with precision and integrity.
              </p>
            </div>
            
            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <li v-for="item in ['Property Law Specialist', 'Civil Litigation', 'Corporate Consultancy', 'Strategic Planning']" :key="item" class="flex items-center gap-3">
                <UIcon name="i-lucide-check-circle" class="text-emerald-500 size-5 shrink-0" />
                <span class="font-medium text-slate-800">{{ item }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-3xl mb-16 space-y-4">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Core Practice Areas</h2>
            <p class="text-lg text-slate-600">
              Expert legal counsel across multiple domains, with a particular emphasis on the complexities of regional laws and local litigation.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Property Law -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-slate-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-home" class="size-7 text-(--brand) group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold mb-4">Property Law</h3>
              <p class="text-slate-600 mb-6">Expert guidance on property matters, acquisitions, and disputes. Our visionary approach ensures clear title verification and litigation support.</p>
              <ul class="space-y-2 text-sm text-slate-500 font-medium">
                <li>• Land Disputes</li>
                <li>• Title Verification</li>
                <li>• Lease Agreements</li>
              </ul>
            </div>

            <!-- Civil Litigation -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-slate-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-gavel" class="size-7 text-(--brand) group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold mb-4">Civil Litigation</h3>
              <p class="text-slate-600 mb-6">Strategic representation in civil courts. We focus on patient investigation and comprehensive plan of action for every client.</p>
              <ul class="space-y-2 text-sm text-slate-500 font-medium">
                <li>• Contract Disputes</li>
                <li>• Family Law</li>
                <li>• Tort & Damages</li>
              </ul>
            </div>

            <!-- Corporate Consultancy -->
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-14 bg-slate-50 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-briefcase" class="size-7 text-(--brand) group-hover:text-white transition-colors" />
              </div>
              <h3 class="text-xl font-bold mb-4">Corporate Consultancy</h3>
              <p class="text-slate-600 mb-6">Dedicated legal advice for businesses. Ensuring compliance and strategic protection for local and international enterprises.</p>
              <ul class="space-y-2 text-sm text-slate-500 font-medium">
                <li>• Company Registration</li>
                <li>• Compliance Audit</li>
                <li>• Risk Management</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us Section -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16 items-center">
          <div class="space-y-8">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Why Clients Trust Our Firm</h2>
            <div class="space-y-10">
              <div class="flex gap-6">
                <div class="size-12 rounded-full bg-emerald-50 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-users" class="text-emerald-600 size-6" />
                </div>
                <div>
                  <h4 class="font-bold text-lg mb-1">Patient & Understanding</h4>
                  <p class="text-slate-600">Reviewers highlight our ability to get to know the client and the case before rushing to action, ensuring every nuance is considered.</p>
                </div>
              </div>
              <div class="flex gap-6">
                <div class="size-12 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-layers" class="text-(--brand) size-6" />
                </div>
                <div>
                  <h4 class="font-bold text-lg mb-1">Devoted Teamwork</h4>
                  <p class="text-slate-600">Our CEO and legal staff work in unison. Clients mention the "devoted teamwork" as a key factor in our efficient handling of complex cases.</p>
                </div>
              </div>
              <div class="flex gap-6">
                <div class="size-12 rounded-full bg-slate-50 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-eye" class="text-(--brand) size-6" />
                </div>
                <div>
                  <h4 class="font-bold text-lg mb-1">Visionary Approach</h4>
                  <p class="text-slate-600">We don't just solve immediate problems; we apply a grip on law that anticipates future challenges, especially in property litigation.</p>
                </div>
              </div>
            </div>
          </div>
          <div class="bg-(--brand) rounded-3xl p-12 text-white relative overflow-hidden">
            <div class="relative z-10 space-y-6">
              <UIcon name="i-lucide-quote" class="size-12 text-white/20" />
              <p class="text-2xl font-medium leading-relaxed italic">
                "By far the most patient and capable attorney that I have ever worked with. Truly blessed to have the opportunity to work with them."
              </p>
              <div class="pt-6 flex items-center gap-4">
                <UAvatar src="https://lh3.googleusercontent.com/a-/ALV-UjWcbNV4U7CFTuDCb5svG9azPsqMHBAcnLNa-txjrWv9YaUAxMdh=s120-c-rp-mo-ba12-br100" alt="Zain Mughal" size="lg" class="border-2 border-white/20" />
                <div>
                  <div class="font-bold">Zain Mughal</div>
                  <div class="text-white/60 text-sm">Verified Client</div>
                </div>
              </div>
            </div>
            <div class="absolute top-0 right-0 size-64 bg-white/5 rounded-full -translate-y-1/2 translate-x-1/2"></div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-slate-100">
        <div class="max-w-4xl mx-auto px-4 text-center space-y-8">
          <h2 class="text-3xl md:text-5xl font-bold tracking-tight">Need Urgent Legal Assistance?</h2>
          <p class="text-xl text-slate-600">
            Secure your rights and interests today. Our expert legal team is ready to discuss your case and provide an actionable roadmap to resolution.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <UButton size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-10" href="#contact">
              Inquire Now
            </UButton>
            <UButton v-if="b.phone" size="xl" variant="outline" class="border-(--brand) text-(--brand) hover:bg-(--brand-soft) font-bold px-10" :to="`tel:${b.phone}`">
              Call Us: {{ b.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-6">
            <div class="max-w-2xl space-y-4">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Client Experiences</h2>
              <p class="text-lg text-slate-600">
                With a consistent 5.0 rating across all recorded feedback, our reputation for patience, expertise, and results speaks for itself.
              </p>
            </div>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 flex items-center gap-4">
              <div class="text-4xl font-bold">5.0</div>
              <div>
                <div class="flex gap-0.5 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current size-4" />
                </div>
                <div class="text-xs font-bold text-slate-400 uppercase tracking-widest">{{ b.reviewCount }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b.reviews.slice(0, 6)" 
              :key="review.review_id" 
              class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs hover:shadow-md transition-all flex flex-col h-full"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="md"
                  class="bg-slate-100"
                >
                  <template v-if="!review.ProfilePicture">
                    {{ getInitials(review.Name || 'Client') }}
                  </template>
                </UAvatar>
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-0.5 text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current size-3" />
              </div>
              <p class="text-slate-600 leading-relaxed italic line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-12 gap-12">
          <div class="lg:col-span-5 space-y-12">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Offices</h2>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="size-10 rounded-lg bg-white shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand) size-5" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Address</div>
                    <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                  </div>
                </div>
                <div v-if="b.phone" class="flex gap-4">
                  <div class="size-10 rounded-lg bg-white shadow-sm flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-(--brand) size-5" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Call Us</div>
                    <p class="text-slate-600">{{ b.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div v-if="b.hours">
              <h3 class="text-xl font-bold text-slate-900 mb-6">Business Hours</h3>
              <div class="bg-white rounded-2xl p-6 border border-slate-100 shadow-sm space-y-4">
                <div 
                  v-for="(time, day) in b.hours" 
                  :key="day"
                  class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                  :class="{ 'text-(--brand) font-bold': day === today }"
                >
                  <span class="text-sm font-medium">{{ day }}</span>
                  <span class="text-sm">{{ formatDays(day, time) }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-7 h-full min-h-[400px] rounded-3xl overflow-hidden shadow-lg bg-slate-200 border-4 border-white">
            <iframe 
              v-if="b.lat && b.lng"
              class="w-full h-full grayscale-[0.2] contrast-[1.1]"
              frameborder="0" 
              scrolling="no" 
              marginheight="0" 
              marginwidth="0" 
              :src="`https://maps.google.com/maps?q=${b.lat},${b.lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
              loading="lazy"
              referrerpolicy="no-referrer"
            ></iframe>
            <div v-else class="w-full h-full flex flex-col items-center justify-center text-slate-400 p-8 text-center bg-slate-100">
               <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-20" />
               <p class="font-bold">{{ b.address }}</p>
               <UButton 
                 v-if="b.address"
                 :to="`https://www.google.com/maps/search/${encodeURIComponent(b.address)}`" 
                 target="_blank"
                 variant="link"
                 class="mt-4"
               >
                 View on Google Maps
               </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-16">Frequently Asked Questions</h2>
          <div class="space-y-6">
            <details class="group bg-slate-50 rounded-2xl border border-transparent open:bg-white open:border-slate-100 transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg list-none">
                What should I bring to my initial legal consultation?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform text-slate-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Please bring all relevant documents including contracts, property deeds, previous court orders, and any correspondence related to your case. This allows our team to get to know the case details quickly as described in our patient onboarding process.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-transparent open:bg-white open:border-slate-100 transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg list-none">
                Do you specialize in property law matters in Lahore?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform text-slate-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, our visionary approach and specific grip on local property laws make us highly specialized in property litigation and consultancy within {{ b.city }} and the surrounding Punjab region.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-transparent open:bg-white open:border-slate-100 transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg list-none">
                How do you handle client communication during a case?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform text-slate-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are known for being patient and understanding. Throughout the process, our team explains the entire plan of action and what you can expect with the results, keeping you informed at every milestone.
              </div>
            </details>
            <details class="group bg-slate-50 rounded-2xl border border-transparent open:bg-white open:border-slate-100 transition-all">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg list-none">
                What are your operating hours for appointments?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform text-slate-400" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We are available for consultations Monday through Friday from 9:00 AM to 6:00 PM. We recommend booking in advance to ensure our dedicated team can provide you with undivided attention.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <div class="space-y-8">
              <h2 class="text-3xl md:text-5xl font-bold text-slate-900 tracking-tight">Consult with Our Legal Experts</h2>
              <p class="text-xl text-slate-600 leading-relaxed">
                Whether you're facing a property dispute or require corporate legal oversight, reach out to us for a dedicated and professional evaluation of your case.
              </p>
              
              <div class="p-8 bg-slate-50 rounded-3xl border border-slate-100 space-y-8">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center">
                    <UIcon name="i-lucide-mail" class="text-(--brand) size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">Enquiries</div>
                    <div class="text-lg font-bold text-slate-900">info@example.com</div>
                  </div>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center">
                    <UIcon name="i-lucide-building-2" class="text-(--brand) size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">Offices</div>
                    <div class="text-lg font-bold text-slate-900">Landmark Plaza, Jail Rd</div>
                  </div>
                </div>
              </div>

              <div class="flex items-center gap-3 p-4 bg-emerald-50 rounded-xl text-emerald-800 text-sm font-medium">
                <UIcon name="i-lucide-shield-check" class="size-5" />
                Your information is handled with the highest level of legal confidentiality.
              </div>
            </div>

            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-2xl border border-slate-100">
              <div v-if="formStatus === 'success'" class="text-center py-12 space-y-6 animate-in fade-in zoom-in duration-300">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto">
                  <UIcon name="i-lucide-mail-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold">Inquiry Prepared</h3>
                <p class="text-slate-600 leading-relaxed">
                  Your email application should have opened with your message ready. If it didn't, please contact us directly at <span class="font-bold">info@example.com</span>.
                </p>
                <UButton variant="outline" @click="formStatus = 'idle'" class="mt-4">
                  Send Another Message
                </UButton>
              </div>

              <form v-else @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all outline-hidden bg-slate-50"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all outline-hidden bg-slate-50"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all outline-hidden bg-slate-50"
                    placeholder="+92 XXX XXXXXXX"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="5"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all outline-hidden bg-slate-50 resize-none"
                    placeholder="Briefly describe your legal matter..."
                  ></textarea>
                </div>

                <div class="space-y-4 pt-4">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all flex items-center justify-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed group h-14"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin size-5" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Request Consultation' }}</span>
                    <UIcon v-if="formStatus === 'idle'" name="i-lucide-arrow-right" class="size-5 group-hover:translate-x-1 transition-transform" />
                  </button>
                  <p class="text-center text-xs text-slate-400 leading-relaxed">
                    By clicking send, your email application will open with your enquiry drafted. You must send it from your email app to reach us.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-white rounded flex items-center justify-center">
                <UIcon name="i-lucide-scale" class="text-slate-900 size-5" />
              </div>
              <span class="font-bold text-lg">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              Premier legal counsel in {{ b.city }} specializing in property, civil litigation, and corporate consultancy. Devoted to client success through strategic expertise.
            </p>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-slate-500">Navigation</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-slate-500">Contact</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
                {{ b.address }}
              </li>
              <li v-if="b.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                {{ b.phone }}
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-mail" class="size-4 shrink-0" />
                info@example.com
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-slate-500">Legal</h4>
            <p class="text-xs text-slate-500 leading-relaxed mb-4">
              All information provided is for educational purposes and does not constitute legal advice until a formal attorney-client relationship is established.
            </p>
            <div class="flex gap-4">
              <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="size-8 rounded-full bg-white/10 flex items-center justify-center hover:bg-white/20 transition-colors">
                <UIcon name="i-lucide-map" class="size-4" />
              </a>
            </div>
          </div>
        </div>

        <div class="pt-12 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6 text-xs text-slate-500 uppercase tracking-widest font-medium">
          <div>&copy; {{ currentYear }} {{ b.title }}. All Rights Reserved.</div>
          <div class="flex gap-8">
             <span class="flex items-center gap-1"><UIcon name="i-lucide-globe" /> Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-4 z-40 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-10px_30px_rgba(0,0,0,0.05)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton 
          v-if="b.phone"
          :to="`tel:${b.phone}`"
          size="lg"
          variant="outline"
          class="border-slate-200 text-slate-900 font-bold"
        >
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call
        </UButton>
        <UButton 
          href="#contact"
          size="lg"
          class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold grow"
        >
          Inquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Layout Adjustments */
.aspect-4\/5 {
  aspect-ratio: 4 / 5;
}

/* Ensure brand color utilities work as intended with CSS variables */
.bg-\(--brand\) { background-color: var(--brand); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
.border-\(--brand\) { border-color: var(--brand); }

@media (prefers-reduced-motion: reduce) {
  .animate-in {
    animation: none !important;
  }
}

/* Hide scrollbar but allow scrolling if needed */
.hide-scrollbar::-webkit-scrollbar {
  display: none;
}
.hide-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
