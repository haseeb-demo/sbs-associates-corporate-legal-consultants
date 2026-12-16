<script setup lang="ts">
/**
 * SBS & ASSOCIATES Corporate & Legal Consultants
 * Professional Landing Page - Nuxt 4
 */

// 1. Data Fetching & Normalization
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => info.value || null)

// Helpers
const clean = (val: any): string => (typeof val === 'string' ? val.trim() : '')
const isNonEmpty = (val: any): boolean => !!clean(val)
const safeArr = <T>(val: any): T[] => Array.isArray(val) ? val : []

// Brand Configuration
const brandColor = '#1e293b' // Slate 800 - Professional Navy
const brandDark = '#0f172a'
const brandSoft = '#f1f5f9'
const brandInk = '#1e293b'

// 2. SEO & Metadata
const businessName = computed(() => b.value?.title || 'SBS & ASSOCIATES')
const city = computed(() => b.value?.complete_address?.city || 'Lahore')
const category = computed(() => b.value?.category || 'Law Firm')

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}`,
  description: `SBS & ASSOCIATES provides professional corporate and legal consultancy services in Lahore. Rated ${b.value?.review_rating || '4.9'}/5 based on ${b.value?.review_count || '15'} client reviews.`,
  ogTitle: businessName.value,
  ogDescription: `Trusted Corporate & Legal Consultants in ${city.value}. Professional legal services for complex cases and corporate compliance.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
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

definePageMeta({
  colorMode: 'light'
})

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    rating: {
      ratingValue: b.value?.review_rating || 4.9,
      reviewCount: b.value?.review_count || 15
    }
  })
])

// 4. Component Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayDay.value = days[now.getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Form Handling
const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.name.trim()) errors.name = 'Full name is required'
  if (!form.email.trim() || !/^\S+@\S+\.\S+$/.test(form.email)) errors.email = 'Valid email is required'
  if (!form.message.trim()) errors.message = 'Please enter your message'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const handleSubmit = () => {
  if (form.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Legal Inquiry from ${form.name}`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'consult@sbsassociates.example.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// Image handling
const mainImage = computed(() => {
  if (b.value?.thumbnail) return b.value.thumbnail
  return 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=1200&auto=format&fit=crop' // Professional law library fallback
})

const services = [
  {
    title: 'Corporate Consultation',
    desc: 'Strategic legal advice for business structures, mergers, and corporate governance.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Legal Compliance',
    desc: 'Ensuring your operations meet all local and international regulatory requirements.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Dispute Resolution',
    desc: 'Handling complex legal cases with a focus on strategic mediation and litigation.',
    icon: 'i-lucide-gavel'
  },
  {
    title: 'Contractual Law',
    desc: 'Drafting and reviewing robust legal agreements to protect your enterprise interests.',
    icon: 'i-lucide-file-text'
  }
]

const reviews = computed(() => {
  const raw = safeArr<any>(b.value?.user_reviews)
  return raw.filter(r => r.Rating >= 4 && (r.Description || r.text_original)).slice(0, 6)
})

const hours = computed(() => {
  const h = b.value?.open_hours
  if (!h) return []
  return Object.entries(h).map(([day, times]) => ({
    day,
    times: Array.isArray(times) ? times.join(', ') : 'Closed'
  }))
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-slate-200" :style="{ '--brand': brandColor, '--brand-dark': brandDark, '--brand-soft': brandSoft, '--brand-ink': brandInk }">
    <!-- Skip to content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded flex items-center justify-center text-white font-serif text-xl font-bold">S</div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-lg leading-tight uppercase tracking-tight">SBS & Associates</span>
            <span class="text-[10px] text-slate-500 font-medium uppercase tracking-widest leading-none">Corporate & Legal</span>
          </div>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">{{ item }}</a>
          <UButton :to="`tel:${b?.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6">
            Call Consultation
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-8 flex flex-col gap-6 font-semibold">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="closeMenu" class="text-xl text-slate-800">{{ item }}</a>
          <UButton :to="`tel:${b?.phone}`" size="lg" block class="bg-(--brand) hover:bg-(--brand-dark) text-white">Call Us Now</UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="order-2 lg:order-1 flex flex-col gap-6 text-balance">
            <div class="flex items-center gap-2 text-sm font-bold text-(--brand-ink) uppercase tracking-widest">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              {{ city }}, Pakistan
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 leading-[1.1]">
              Professional Corporate <span class="text-slate-500">&</span> Legal Consultants.
            </h1>
            <p class="text-lg text-slate-600 max-w-xl leading-relaxed">
              Strategic counsel for complex legal challenges. Based in Lahore, SBS & ASSOCIATES delivers enterprise-level legal solutions across multiple dimensions of law and corporate compliance.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 mt-4">
              <UButton size="xl" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8">Schedule Consultation</UButton>
              <UButton size="xl" variant="ghost" :to="`tel:${b?.phone}`" class="text-slate-900 hover:bg-slate-100">
                <template #leading><UIcon name="i-lucide-phone" /></template>
                {{ b?.phone }}
              </UButton>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 pt-6 border-t border-slate-100">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5" />
              </div>
              <span class="text-sm font-semibold text-slate-700">Excellent {{ b.review_rating }}/5 Rating from {{ b.review_count }} Clients</span>
            </div>
          </div>
          <div class="order-1 lg:order-2 relative group">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-2xl -rotate-2 transition-transform group-hover:rotate-0"></div>
            <img :src="mainImage" :alt="businessName" class="relative z-10 w-full aspect-[4/3] object-cover rounded-xl shadow-2xl" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-slate-900 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center flex flex-col gap-1">
            <span class="text-3xl font-serif font-bold">{{ b?.review_rating || '4.9' }}</span>
            <span class="text-xs uppercase tracking-widest text-slate-400">Client Rating</span>
          </div>
          <div class="text-center flex flex-col gap-1">
            <span class="text-3xl font-serif font-bold">{{ b?.review_count || '15' }}+</span>
            <span class="text-xs uppercase tracking-widest text-slate-400">Cases Handled</span>
          </div>
          <div class="text-center flex flex-col gap-1">
            <span class="text-3xl font-serif font-bold">Expert</span>
            <span class="text-xs uppercase tracking-widest text-slate-400">Legal Counsel</span>
          </div>
          <div class="text-center flex flex-col gap-1">
            <span class="text-3xl font-serif font-bold">24/6</span>
            <span class="text-xs uppercase tracking-widest text-slate-400">Availability</span>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="flex flex-col gap-8">
              <div class="flex flex-col gap-4">
                <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em]">Our Enterprise</h2>
                <h3 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">A Capable Legal Powerhouse in Jinnah Town.</h3>
              </div>
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
                <p>
                  SBS & ASSOCIATES stands as a multidimensional legal consultancy based in the heart of Lahore. We specialize in providing comprehensive corporate and legal services, ensuring that our clients navigate the intricacies of the law with confidence and precision.
                </p>
                <p>
                  Our firm is recognized by clients for its professionalism and accessibility. Whether handling complex corporate restructuring or individual legal consultations, we deliver services as a complete enterprise focused on results and ethical practice.
                </p>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="feat in ['Professional Consultation', 'Upstanding Counsel', 'Complex Case Management', 'Multi-dimensional Service']" :key="feat" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-600" />
                  <span class="text-sm font-bold text-slate-800">{{ feat }}</span>
                </div>
              </div>
            </div>
            <div class="relative rounded-2xl overflow-hidden shadow-xl aspect-video lg:aspect-square">
              <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=1000&auto=format&fit=crop" alt="Legal professional workspace" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 via-transparent to-transparent flex flex-col justify-end p-8">
                <p class="text-white font-serif italic text-xl">"Capable professionals in multiple legal dimensions delivering services in one complete enterprise."</p>
                <p class="text-slate-300 text-sm mt-2">— Verified Client Review</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 flex flex-col gap-4">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em]">Our Services</h2>
            <h3 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">Comprehensive Corporate & Legal Consultancy</h3>
            <p class="text-slate-600">Tailored legal strategies designed to protect your interests and foster corporate growth.</p>
          </div>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="p-8 border border-slate-100 rounded-2xl hover:border-(--brand) hover:shadow-xl transition-all group">
              <div class="size-12 bg-slate-50 rounded-lg flex items-center justify-center text-slate-600 group-hover:bg-(--brand-soft) group-hover:text-(--brand-ink) mb-6 transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h4 class="text-xl font-serif font-bold mb-3">{{ service.title }}</h4>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold mb-8">Why Professional Clients Choose SBS & Associates.</h2>
              <div class="space-y-8">
                <div v-for="(item, i) in [
                  { title: 'Proven Capability', text: 'Highly rated for handling complicated legal cases that require expert strategic thinking.' },
                  { title: 'Professional & Accessible', text: 'Easily accessible for consultation with a focus on clear communication and client comfort.' },
                  { title: 'Enterprise Solutions', text: 'A complete legal enterprise delivering multidimensional services under one roof.' }
                ]" :key="i" class="flex gap-4">
                  <div class="size-8 bg-white/10 rounded-full flex items-center justify-center shrink-0 text-amber-400 font-bold">0{{ i + 1 }}</div>
                  <div>
                    <h4 class="text-lg font-bold mb-1">{{ item.title }}</h4>
                    <p class="text-slate-400 text-sm">{{ item.text }}</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="relative h-80 lg:h-full min-h-[400px]">
              <img src="https://images.unsplash.com/photo-1521791136064-7986c2959213?q=80&w=1000&auto=format&fit=crop" alt="Legal Consultation" class="absolute inset-0 w-full h-full object-cover rounded-2xl shadow-2xl opacity-80" loading="lazy" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl flex flex-col gap-4">
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em]">Client Success</h2>
              <h3 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">Trusted by Professionals Across Lahore.</h3>
              <p class="text-slate-600">What our clients say about our legal consultation and case management.</p>
            </div>
            <div class="flex items-center gap-2 bg-slate-50 px-6 py-4 rounded-xl border border-slate-100">
              <span class="text-2xl font-bold">{{ b?.review_rating || '4.9' }}</span>
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <span class="text-sm text-slate-500 font-medium">/ 5 Based on {{ b?.review_count || 15 }} Reviews</span>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow flex flex-col gap-4">
              <div class="flex items-center gap-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-slate-400">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-4" />
              </div>
              <p class="text-slate-700 italic leading-relaxed">"{{ review.Description || review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-3xl p-12 text-center text-white flex flex-col items-center gap-6 overflow-hidden relative">
            <div class="absolute inset-0 bg-[url('https://www.transparenttextures.com/patterns/carbon-fibre.png')] opacity-10"></div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold relative z-10">Secure Your Strategic Legal Counsel Today.</h2>
            <p class="text-slate-300 max-w-xl relative z-10">Protect your business interests with the help of professional corporate consultants. We are ready to handle your legal requirements.</p>
            <div class="flex flex-wrap justify-center gap-4 relative z-10">
              <UButton size="xl" href="#contact" class="bg-white text-(--brand) hover:bg-slate-100">Start Consultation</UButton>
              <UButton size="xl" variant="outline" :to="`tel:${b?.phone}`" class="text-white border-white hover:bg-white/10">
                Call +92 300 9440236
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Details Grid -->
      <section class="py-20 lg:py-32 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div class="bg-white p-8 sm:p-12 rounded-3xl shadow-sm border border-slate-100">
            <h3 class="text-2xl font-serif font-bold mb-8">Consultation Hours</h3>
            <div class="space-y-4">
              <div v-for="item in hours" :key="item.day" class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0" :class="{ 'bg-slate-50 px-3 -mx-3 rounded-lg font-bold': item.day === todayDay }">
                <span class="text-slate-800">{{ item.day }}</span>
                <span class="text-slate-600 text-sm">{{ item.times }}</span>
              </div>
            </div>
            <div class="mt-8 p-4 bg-(--brand-soft) rounded-xl flex gap-3 text-sm text-(--brand-ink)">
              <UIcon name="i-lucide-info" class="size-5 shrink-0" />
              <p>Appointments are recommended for corporate consultations. Sunday is strictly closed.</p>
            </div>
          </div>

          <!-- FAQ -->
          <div class="flex flex-col gap-8">
            <h3 class="text-2xl font-serif font-bold">Frequently Asked Questions</h3>
            <div class="space-y-4">
              <details v-for="(faq, i) in [
                { q: 'Where is your office located?', a: `We are located at Munir Squire, 11-B Birdwood Road in Jinnah Town, Lahore.` },
                { q: 'Do you handle complex corporate cases?', a: 'Yes, we are highly experienced in multiple dimensions of corporate and legal consultancy, including complicated litigation and enterprise law.' },
                { q: 'How can I book a legal consultation?', a: 'You can contact us via phone at +92 300 9440236 or send an inquiry through our contact form.' },
                { q: 'What are your working hours?', a: 'We are open Monday through Saturday from 9 AM to 7 PM. We are closed on Sundays.' }
              ]" :key="i" class="group bg-white rounded-xl border border-slate-100 overflow-hidden transition-all duration-300">
                <summary class="flex justify-between items-center p-5 cursor-pointer list-none font-bold text-slate-800 group-open:bg-slate-50">
                  {{ faq.q }}
                  <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
                </summary>
                <div class="p-5 text-slate-600 text-sm leading-relaxed border-t border-slate-50">
                  {{ faq.a }}
                </div>
              </details>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="flex flex-col gap-10">
              <div class="flex flex-col gap-4">
                <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em]">Contact Us</h2>
                <h3 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">Reach Our Legal Team</h3>
                <p class="text-slate-600 text-lg">Send us a message or call our office in Lahore for professional legal assistance.</p>
              </div>

              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 font-bold uppercase tracking-widest mb-1">Direct Line</div>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ b?.phone || '+92 300 9440236' }}</a>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 font-bold uppercase tracking-widest mb-1">Office Address</div>
                    <p class="text-lg text-slate-900 leading-snug">
                      {{ b?.complete_address?.street || 'Munir Squire, 11-B Birdwood Road' }}<br />
                      {{ b?.complete_address?.borough }}, {{ b?.complete_address?.city }} {{ b?.complete_address?.postal_code }}
                    </p>
                    <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-(--brand-ink) hover:underline mt-2 inline-block">Get Directions on Maps</a>
                  </div>
                </div>
                <div v-if="b?.emails?.[0]" class="flex gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm text-slate-400 font-bold uppercase tracking-widest mb-1">Email Enquiry</div>
                    <a :href="`mailto:${b.emails[0]}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ b.emails[0] }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-12 rounded-3xl border border-slate-100 shadow-2xl relative overflow-hidden">
              <div v-if="formStatus === 'success'" class="flex flex-col items-center text-center py-12 gap-4" aria-live="polite">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-check-circle" class="size-12" />
                </div>
                <h4 class="text-2xl font-bold">Email Ready to Send</h4>
                <p class="text-slate-600">Your email application should have opened with your message. If it did not, please send your enquiry directly to <strong>{{ b?.emails?.[0] || 'consult@sbsassociates.example.com' }}</strong>.</p>
                <UButton variant="outline" @click="formStatus = 'idle'" class="mt-4">Send another message</UButton>
              </div>

              <form v-else @submit.prevent="handleSubmit" class="flex flex-col gap-6">
                <!-- Honeypot -->
                <input type="text" v-model="form.website" name="website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
                
                <div class="flex flex-col gap-2">
                  <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                  <input id="name" type="text" v-model="form.name" maxlength="100" required placeholder="John Doe" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all" :aria-invalid="!!formErrors.name" />
                  <span v-if="formErrors.name" class="text-xs text-red-500 font-bold">{{ formErrors.name }}</span>
                </div>

                <div class="flex flex-col gap-2">
                  <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                  <input id="email" type="email" v-model="form.email" maxlength="254" required placeholder="john@company.com" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all" :aria-invalid="!!formErrors.email" />
                  <span v-if="formErrors.email" class="text-xs text-red-500 font-bold">{{ formErrors.email }}</span>
                </div>

                <div class="flex flex-col gap-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" type="tel" v-model="form.phone" maxlength="30" placeholder="+92 300 0000000" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all" />
                </div>

                <div class="flex flex-col gap-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Your Inquiry</label>
                  <textarea id="message" v-model="form.message" maxlength="2000" required placeholder="Tell us about your legal requirements..." rows="4" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all resize-none" :aria-invalid="!!formErrors.message"></textarea>
                  <span v-if="formErrors.message" class="text-xs text-red-500 font-bold">{{ formErrors.message }}</span>
                </div>

                <div class="mt-2">
                  <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 text-lg">
                    Prepare Email Inquiry
                  </UButton>
                  <p class="text-[10px] text-slate-400 text-center mt-3 uppercase tracking-widest font-bold">Opens your default email application</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map -->
      <section v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="h-[400px] w-full bg-slate-100">
        <iframe width="100%" height="100%" frameborder="0" style="border:0" :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=es;z=14&output=embed`" allowfullscreen loading="lazy" referrerpolicy="no-referrer-when-downgrade" title="Map location of SBS & ASSOCIATES"></iframe>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="col-span-2 flex flex-col gap-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-white/10 rounded flex items-center justify-center text-white font-serif text-lg font-bold">S</div>
              <span class="font-serif font-bold text-xl uppercase tracking-tight">SBS & Associates</span>
            </div>
            <p class="text-slate-400 max-w-md leading-relaxed">
              Leading corporate and legal consultants in Lahore, providing multidimensional legal services for enterprise and individual requirements. Highly professional, capable, and upstanding legal representation.
            </p>
          </div>
          <div class="flex flex-col gap-4">
            <h4 class="text-sm font-bold uppercase tracking-widest text-slate-200">Navigation</h4>
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-slate-500 hover:text-white transition-colors">{{ item }}</a>
          </div>
          <div class="flex flex-col gap-4">
            <h4 class="text-sm font-bold uppercase tracking-widest text-slate-200">Contact</h4>
            <p class="text-slate-500">{{ b?.complete_address?.street || 'Munir Squire, Birdwood Road' }}</p>
            <p class="text-slate-500">{{ b?.phone }}</p>
          </div>
        </div>
        <div class="flex flex-col md:flex-row justify-between items-center gap-4 pt-10 text-xs text-slate-600 font-bold uppercase tracking-[0.2em]">
          <span>© {{ new Date().getFullYear() }} {{ businessName }}. All Rights Reserved.</span>
          <div class="flex gap-6">
            <span>Corporate Consultants</span>
            <span>Legal Advisory</span>
            <span>Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-100 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3 shadow-[0_-10px_30px_rgba(0,0,0,0.1)]">
      <UButton size="lg" block :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white">
        <template #leading><UIcon name="i-lucide-phone" /></template>
        Call Us
      </UButton>
      <UButton v-if="b?.link" size="lg" block :to="b.link" target="_blank" variant="outline" class="flex-1 border-slate-200 text-slate-900">
        <template #leading><UIcon name="i-lucide-map" /></template>
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides */
:root {
  --brand: #1e293b;
  --brand-dark: #0f172a;
  --brand-soft: #f1f5f9;
  --brand-ink: #1e293b;
}

body {
  @apply antialiased overflow-x-hidden;
}

/* Custom Scrollbar for desktop */
@media (min-width: 1024px) {
  ::-webkit-scrollbar {
    width: 8px;
  }
  ::-webkit-scrollbar-track {
    background: #f1f5f9;
  }
  ::-webkit-scrollbar-thumb {
    background: #cbd5e1;
    border-radius: 4px;
  }
  ::-webkit-scrollbar-thumb:hover {
    background: #94a3b8;
  }
}
</style>
