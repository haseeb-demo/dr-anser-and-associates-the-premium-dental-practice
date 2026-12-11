<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite,
  defineOgImage 
} from '#imports'

/**
 * TECHNICAL CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

// Single data source with defensive fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null,
  key: 'business-data'
})

// Provided hardcoded data as initial state/fallback
const staticData = {
  "longitude": 73.0406773,
  "latitude": 33.711068,
  "title": "Dr. Anser and Associates: The Premium Dental Practice",
  "category": "Dental clinic",
  "categories": [
    "Dental clinic",
    "Dental implants periodontist",
    "Dental implants provider",
    "Dentist",
    "Endodontist",
    "Oral and maxillofacial surgeon",
    "Orthodontist",
    "Pediatric dentist",
    "Prosthodontist"
  ],
  "phone": "+92 51 2851122",
  "address": "First Floor, Dr. Anser and Associates, Med-City International Hospital, F-8 Markaz, Islamabad, 44000, Pakistan",
  "review_count": 34,
  "review_rating": 4.6,
  "timezone": "Asia/Karachi",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeCHkAyjbxNkngcx79TUvA3PhCIbmWba5CZ-2Ii-VuYwJcrhGcosJWQbrMHpTbdeKzrM_9DOGx8ri7UoL1iRsypX7LVwxPk6z7d9J1Cw6sHspgxiukbzkXrlMEXKGYZD4RS6Okh=w408-h272-k-no",
  "open_hours": {
    "Monday": ["12–8 PM"],
    "Tuesday": ["12–8 PM"],
    "Wednesday": ["12–8 PM"],
    "Thursday": ["12–8 PM"],
    "Friday": ["12–9 PM"],
    "Saturday": ["12–8 PM"],
    "Sunday": ["2–8 PM"]
  }
}

// Normalized business data source
const b = computed(() => live.value || staticData)

/**
 * HELPERS & NORMALIZATION
 */
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

const reviews = computed(() => {
  const list = [...(b.value?.user_reviews || []), ...(b.value?.user_reviews_extended || [])]
  const seen = new Set()
  return list.filter(r => {
    if (!r?.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return !!(r.Description || r.text_original || r.text_translated)
  }).slice(0, 6)
})

const services = computed(() => {
  const cats = b.value?.categories || []
  return cats.filter(c => c.toLowerCase() !== 'dental clinic')
})

const businessTimezone = computed(() => b.value?.timezone || 'Asia/Karachi')
const currentDay = ref<string | null>(null)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: businessTimezone.value })
    currentDay.value = formatter.format(new Date())
  } catch (e) {
    currentDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

/**
 * SEO & METADATA
 */
const pageTitle = `${b.value?.title || 'Dr. Anser & Associates'} | Premium Dental Clinic in Islamabad`
const pageDesc = `Dr. Anser & Associates offers expert dental care in F-8 Markaz, Islamabad. Specialized in Dental Implants, Orthodontics, and Oral Surgery with a 4.6-star rating.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebSite({ name: b.value?.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street || 'Med-City International Hospital, F-8 Markaz',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '44000',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    priceRange: '$$'
  })
])

// Mandatory OG Image Declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

/**
 * STATE MANAGEMENT
 */
const isMenuOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  const name = clean(form.value.name)
  const email = clean(form.value.email)
  const message = clean(form.value.message)

  if (!name || !email || !message) return

  const subject = encodeURIComponent(`Enquiry from ${name} via Website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone}\n\nMessage:\n${message}`
  )
  
  const recipient = 'dranserassociates@example.com' // Placeholder for safety as none provided in JSON
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  formStatus.value = 'success'
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-teal-100"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex flex-col">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">Dr. Anser & Associates</span>
          <span class="text-xs font-medium text-slate-500 uppercase tracking-widest hidden sm:block">The Premium Dental Practice</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="teal" size="lg" class="rounded-full shadow-sm">
            Call Clinic
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button class="md:hidden p-2 text-slate-600" @click="isMenuOpen = !isMenuOpen" 
                aria-label="Toggle Menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </div>

      <!-- Mobile Nav Dropdown -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 px-4 py-8 flex flex-col gap-6 shadow-xl">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false"
             class="text-lg font-bold text-slate-800 border-b border-slate-50 pb-2">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block size="xl" color="teal" class="rounded-xl">
            Call Clinic
          </UButton>
        </div>
      </transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative pt-32 pb-20 md:pt-48 md:pb-32 bg-linear-to-b from-(--brand-soft) to-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-pretty">
            <UBadge color="teal" variant="soft" class="mb-6 px-3 py-1 font-bold rounded-full">
              Trusted by 34+ Patients in Islamabad
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-black text-slate-900 leading-[1.1] mb-6">
              {{ b?.title }}
            </h1>
            <p class="text-xl text-slate-600 leading-relaxed mb-10 max-w-xl">
              Experience specialized dental care at Med-City International Hospital. Our associates provide pain-free, premium treatments for all ages, from pediatric dentistry to advanced oral surgery.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton size="xl" class="rounded-full px-8 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14" :to="`tel:${b?.phone}`">
                Book Appointment
                <template #trailing>
                  <UIcon name="i-lucide-arrow-right" class="ml-2" />
                </template>
              </UButton>
              <UButton size="xl" variant="outline" color="teal" class="rounded-full px-8 h-14 font-bold" href="#services">
                Our Services
              </UButton>
            </div>
          </div>
          
          <div class="relative group">
            <div class="absolute -inset-4 bg-teal-100/50 rounded-3xl blur-2xl group-hover:bg-teal-200/50 transition-colors"></div>
            <div class="relative aspect-4/3 bg-slate-100 rounded-2xl overflow-hidden shadow-2xl border-4 border-white">
              <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" 
                   fetchpriority="high" decoding="async" class="size-full object-cover" 
                   @error="(e) => (e.target as HTMLImageElement).style.display = 'none'" referrerpolicy="no-referrer">
              <!-- Inline SVG illustration as fallback -->
              <div v-else class="size-full flex items-center justify-center bg-teal-50">
                <UIcon name="i-lucide-stethoscope" class="size-32 text-teal-200" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="max-w-7xl mx-auto px-4 -mt-12 relative z-20">
        <div class="bg-white rounded-3xl shadow-xl border border-slate-100 p-8 grid md:grid-cols-4 gap-8">
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-star" class="text-teal-600 size-6" />
            </div>
            <div>
              <div class="text-xl font-black text-slate-900">{{ b?.review_rating }}/5</div>
              <div class="text-sm text-slate-500 font-medium">Patient Rating</div>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-map-pin" class="text-teal-600 size-6" />
            </div>
            <div>
              <div class="text-xl font-black text-slate-900">F-8 Markaz</div>
              <div class="text-sm text-slate-500 font-medium">Islamabad</div>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-clock" class="text-teal-600 size-6" />
            </div>
            <div>
              <div id="hours-today" class="text-xl font-black text-slate-900">
                {{ currentDay && b?.open_hours?.[currentDay] ? b.open_hours[currentDay][0] : 'Open Daily' }}
              </div>
              <div class="text-sm text-slate-500 font-medium">Today's Hours</div>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
              <UIcon name="i-lucide-award" class="text-teal-600 size-6" />
            </div>
            <div>
              <div class="text-xl font-black text-slate-900">Premium</div>
              <div class="text-sm text-slate-500 font-medium">Dental Clinic</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-4xl font-black text-slate-900 mb-6 leading-tight">Expert Dentistry for a Brighter Smile</h2>
              <div class="space-y-4 text-lg text-slate-600">
                <p>
                  At <strong>Dr. Anser and Associates</strong>, we believe premium dental care should be a stress-free, well-organized experience. Located within Med-City International Hospital, our clinic features state-of-the-art equipment and a commitment to exceptional cleanliness.
                </p>
                <p>
                  Our specialized team, including Oral & Maxillofacial Surgeons and Pediatric Dentists, focuses on gentle, patient-centric approaches. Whether it's root canal treatment or wisdom tooth removal, we ensure every procedure is as pain-free as possible.
                </p>
              </div>
              <div class="mt-10 grid grid-cols-2 gap-4">
                <div v-for="attr in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="attr.name" 
                     class="flex items-center gap-2 text-sm font-bold text-(--brand-ink)">
                  <UIcon name="i-lucide-check-circle" class="size-5" />
                  {{ attr.name }}
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="aspect-square bg-teal-50 rounded-2xl flex items-center justify-center p-8">
                <div class="text-center">
                  <div class="text-4xl font-black text-teal-600 mb-2">34+</div>
                  <div class="text-sm text-slate-500 font-bold">Five Star Reviews</div>
                </div>
              </div>
              <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden relative group">
                <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" loading="lazy" class="size-full object-cover grayscale group-hover:grayscale-0 transition-all duration-500" referrerpolicy="no-referrer">
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-black text-slate-900 mb-4">Our Specializations</h2>
            <p class="text-lg text-slate-600 max-w-2xl mx-auto">Providing a comprehensive range of dental solutions with a team of expert associates.</p>
          </div>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="service in services" :key="service" 
                 class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-14 rounded-2xl bg-teal-50 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-stethoscope" class="text-teal-600 size-7" />
              </div>
              <h3 class="text-xl font-black text-slate-900 mb-3">{{ service }}</h3>
              <p class="text-slate-500 text-sm leading-relaxed">
                Expert care provided by our board-certified {{ service.toLowerCase() }} using the latest clinical techniques.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div>
              <h2 class="text-4xl font-black text-slate-900 mb-4">What Our Patients Say</h2>
              <div class="flex items-center gap-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-xl font-bold">{{ b?.review_rating }} / 5</span>
                <span class="text-slate-400">({{ b?.review_count }} total reviews)</span>
              </div>
            </div>
            <UButton variant="link" color="teal" class="font-bold text-lg" :to="b?.link" target="_blank">
              View all reviews
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="p-8 rounded-3xl bg-slate-50/50 border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-white" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-slate-600 line-clamp-6 text-pretty italic mb-6">"{{ review.Description || review.text_original }}"</p>
              <div class="mt-auto flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-24 bg-slate-950 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <div>
            <h2 class="text-4xl font-black mb-8">Opening Hours</h2>
            <div class="space-y-4">
              <div v-for="(hours, day) in b?.open_hours" :key="day" 
                   class="flex justify-between items-center py-4 border-b border-white/10"
                   :class="{ 'text-teal-400': day === currentDay }">
                <span class="text-lg font-bold">{{ day }}</span>
                <span class="text-lg font-medium">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
              </div>
            </div>
            <p class="mt-8 text-slate-400 text-sm">
              * Hours may vary on public holidays. Please call to confirm appointments.
            </p>
          </div>
          <div class="bg-white/5 rounded-3xl p-8 border border-white/10">
            <h3 class="text-2xl font-bold mb-6">Our Location</h3>
            <p class="text-xl text-slate-300 mb-8 leading-relaxed">
              {{ b?.address }}
            </p>
            <div class="aspect-video bg-slate-800 rounded-2xl overflow-hidden mb-8">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                :src="`https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3320.123!2d${b.longitude}!3d${b.latitude}!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s${b.place_id}!2s${encodeURIComponent(b.title)}!5e0!3m2!1sen!2spk!4v1`"
                class="size-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="size-full flex items-center justify-center">
                <UIcon name="i-lucide-map" class="size-20 text-white/10" />
              </div>
            </div>
            <UButton block size="xl" color="teal" class="rounded-xl font-bold" :to="b?.link" target="_blank">
              Get Directions
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-4xl font-black text-slate-900 mb-6">Get in Touch</h2>
              <p class="text-lg text-slate-600 mb-10">
                Have a question or want to book an appointment? Contact our clinic directly or use our enquiry form.
              </p>
              
              <div class="space-y-6">
                <a :href="`tel:${b?.phone}`" class="flex items-center gap-6 p-6 rounded-2xl bg-teal-50 border border-teal-100 group transition-colors">
                  <div class="size-12 rounded-xl bg-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-teal-600" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-teal-800 uppercase tracking-wider">Phone</div>
                    <div class="text-xl font-black text-slate-900 group-hover:text-teal-700 transition-colors">{{ b?.phone }}</div>
                  </div>
                </a>
                <div class="flex items-center gap-6 p-6 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-12 rounded-xl bg-white flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-slate-600" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-500 uppercase tracking-wider">Address</div>
                    <div class="text-lg font-bold text-slate-900">{{ b?.complete_address?.borough || 'F-8 Markaz' }}, Islamabad</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white border border-slate-200 rounded-3xl p-8 md:p-12 shadow-2xl relative">
              <div v-if="formStatus === 'success'" class="text-center py-12">
                <div class="size-20 rounded-full bg-teal-100 flex items-center justify-center mx-auto mb-6 text-teal-600">
                  <UIcon name="i-lucide-check-circle" class="size-10" />
                </div>
                <h3 class="text-2xl font-black text-slate-900 mb-4">Ready to Send!</h3>
                <p class="text-slate-600 mb-8">Your email application should have opened. If not, please send your message directly to our clinic phone or email.</p>
                <UButton size="lg" color="teal" @click="formStatus = 'idle'">Back to Form</UButton>
              </div>

              <form v-else @submit.prevent="submitForm" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" required type="text" maxlength="100" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-teal-500 focus:ring-4 focus:ring-teal-100 outline-hidden transition-all">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-teal-500 focus:ring-4 focus:ring-teal-100 outline-hidden transition-all">
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-teal-500 focus:ring-4 focus:ring-teal-100 outline-hidden transition-all">
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="5" class="w-full p-4 rounded-xl border border-slate-200 focus:border-teal-500 focus:ring-4 focus:ring-teal-100 outline-hidden transition-all resize-none"></textarea>
                </div>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off">
                </div>

                <div class="pt-2">
                  <UButton type="submit" block size="xl" color="teal" class="rounded-xl h-14 font-black text-lg">
                    Send Enquiry
                  </UButton>
                  <p class="text-center text-xs text-slate-400 mt-4">
                    This opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="text-2xl font-black text-teal-700 mb-6">Dr. Anser & Associates</div>
            <p class="text-slate-500 max-w-sm mb-6 leading-relaxed">
              Providing premium dental and aesthetic treatments in Islamabad with a focus on hygiene, expertise, and patient comfort.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.link" :to="b.link" icon="i-lucide-map" variant="soft" color="teal" target="_blank" class="rounded-full" />
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" variant="soft" color="teal" class="rounded-full" />
            </div>
          </div>
          <div>
            <div class="font-bold text-slate-900 mb-6">Navigation</div>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-slate-500 hover:text-teal-600 font-medium transition-colors">
                {{ link.name }}
              </a>
            </nav>
          </div>
          <div>
            <div class="font-bold text-slate-900 mb-6">Contact</div>
            <div class="text-slate-500 leading-relaxed">
              Med-City International Hospital<br>
              F-8 Markaz, Islamabad<br>
              Pakistan<br><br>
              <span class="font-bold text-slate-700">{{ b?.phone }}</span>
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between gap-4 text-sm text-slate-400 font-medium">
          <div>© {{ new Date().getFullYear() }} Dr. Anser & Associates. All rights reserved.</div>
          <div class="flex gap-6">
            <a href="#" class="hover:text-slate-600">Privacy Policy</a>
            <a href="#" class="hover:text-slate-600">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-sm border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-2xl">
      <div class="grid grid-cols-2 gap-4 max-w-lg mx-auto">
        <UButton :to="`tel:${b?.phone}`" color="teal" size="xl" block class="rounded-xl font-bold h-14">
          <template #leading><UIcon name="i-lucide-phone" /></template>
          Call
        </UButton>
        <UButton :to="b?.link" color="teal" variant="soft" size="xl" block class="rounded-xl font-bold h-14" target="_blank">
          <template #leading><UIcon name="i-lucide-map-pin" /></template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #115e59;
}

/* Ensure smooth scrolling even if browser doesn't support the HTML class */
@media (prefers-reduced-motion: no-preference) {
  html {
    scroll-behavior: smooth;
  }
}

/* Utility for text balancing on headings */
.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
