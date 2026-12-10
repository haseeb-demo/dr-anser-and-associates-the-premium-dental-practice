<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

interface CompleteAddress {
  street?: string
  borough?: string
  city?: string
  state?: string
  postal_code?: string
  country?: string
}

interface UserReview {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  Description?: string
  published_at?: string
  When?: string
  text_original?: string
  text_translated?: string
  author_url?: string
}

interface AboutOption {
  name: string
  enabled: boolean
}

interface AboutGroup {
  id?: string
  name?: string
  options?: AboutOption[]
}

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  address?: string
  complete_address?: CompleteAddress
  phone?: string
  web_site?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  open_hours?: Record<string, string[]>
  latitude?: number
  longitude?: number
  longtitude?: number
  thumbnail?: string
  images?: string[]
  link?: string
  user_reviews?: UserReview[]
  about?: AboutGroup[]
  timezone?: string
}

const EMBEDDED_DATA: BusinessData = {
  longitude: 73.0406773,
  latitude: 33.711068,
  link: "https://www.google.com/maps/place/Dr.+Anser+and+Associates:+The+Premium+Dental+Practice/data=!4m7!3m6!1s0x38dfbf8a735aa057:0x6b7a6e63ff0876c1!8m2!3d33.711068!4d73.0406773!16s%2Fg%2F11n73526g7!19sChIJV6Bac4q_3zgRwXYI_2Nuems?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  title: "Dr. Anser and Associates: The Premium Dental Practice",
  categories: [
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
  category: "Dental clinic",
  address: "First Floor, Dr. Anser and Associates: The Premium Dental Practice, Med-City International Hospital, F-8 Markaz F 8 Markaz F-8, Islamabad, 44000, Pakistan",
  open_hours: {
    Friday: ["12–9 PM"],
    Monday: ["12–8 PM"],
    Saturday: ["12–8 PM"],
    Sunday: ["2–8 PM"],
    Thursday: ["12–8 PM"],
    Tuesday: ["12–8 PM"],
    Wednesday: ["12–8 PM"]
  },
  phone: "+92 51 2851122",
  review_count: 34,
  review_rating: 4.6,
  reviews_per_rating: {
    "1": 2,
    "2": 2,
    "3": 0,
    "4": 0,
    "5": 30
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeCHkAyjbxNkngcx79TUvA3PhCIbmWba5CZ-2Ii-VuYwJcrhGcosJWQbrMHpTbdeKzrM_9DOGx8ri7UoL1iRsypX7LVwxPk6z7d9J1Cw6sHspgxiukbzkXrlMEXKGYZD4RS6Okh=w408-h272-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "F-8 Markaz F 8 Markaz F-8",
    street: "First Floor, Med-City International Hospital",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "hamza rahim",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUp59DuIbxc4uCIsjxldmO_I_SupKk2VyS3HqihhhfsgmaoQeo=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "An excellent dental clinic with state-of-the-art equipment, exceptional cleanliness, and a well-organized appointment system that respects patients’ time and ensures minimal waiting.\n\nDr. Sibt ul Hassan is an extremely professional, humble, and compassionate dentist who takes the time to listen to and address every concern of his patients. He thoroughly explains each procedure beforehand, including what to expect and any potential discomfort, ensuring that patients feel comfortable and well-informed throughout their treatment.\n\nI underwent a root canal treatment on one side and a dental implant on the other. His gentle approach, precision, and expertise made both procedures completely pain-free for me. Remarkably, I experienced no post-procedure pain or discomfort either.\n\nOverall, an exceptional experience in terms of professionalism, patient care, hygiene, and quality of treatment. Highly recommended to anyone seeking reliable and premium dental care.",
      published_at: "2026-11-24T11:34:15.643499Z",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25Rd1dtZG9XR1pQYUdKb2JWVjBiMUpTU1ZNM1IyYxAB"
    },
    {
      Name: "Madiha Mohsin",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIlmk_QROUNqctlyTenBhb492GlhqZLjNwP6j6DkeV_ZmNzTg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We had a wonderful experience during my child's dental visit. The dentist was extremely kind, patient, and professional, making my child feel comfortable and relaxed throughout the appointment. Everything was explained so nicely, and the entire experience was smooth and stress-free. Highly recommended for parents looking for a caring and child-friendly dentist. Thank you for the excellent service!",
      published_at: "2026-11-19T12:54:47.858637Z",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25vM2VUVmxPSEpMU2pGbGFFWmpXR2czWnpnNVVWRRAB"
    },
    {
      Name: "Sumaiya Mansoor",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJL8J9P4XAuYc08Kc-66q4UcMPgtQED8ti6Fq6OuxBLM8fRFpg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We had a wonderful experience with Dr. Miraat Anser at Dr. Anser and Associates. He was incredibly patient and gentle while treating our 2-year-old, took the time to address our concerns, and made us feel reassured throughout the visit. His professionalism and child-friendly approach were truly appreciated. Highly recommended!",
      published_at: "2026-11-28T13:39:57.441358Z",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2w5d2RYTkhPVFZxVG5ocE56TTBNVmx0ZVd4Q1kyYxAB"
    },
    {
      Name: "kiran dilnawaz",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIlCZwNEoGQxPKFj5ZpHuuno48YyE-yobrqzrvTWiCxBQZz7t8=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a great experience with Dr.sibtul.Went for wisdom tooth removal,he explained everything clearly and made the entire procedure pain-free. His expertise as an oral and maxillofacial surgeon really shines through, along with the seamless treatment.highly recommended for anyone nervous about dental treatments!",
      published_at: "2026-11-21T08:55:29.476418Z",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2poZmNGVlNaamh5TVhoMWVrWm1VRlY0VUdRNVQwRRAB"
    },
    {
      Name: "mohammad janjua",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJ3GWJvJ1YzLx5JicgENQVL6OaXcYA5URhcx7U7OfFLea1X8A=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr. Anser & Associates is hands down the best dental and aesthetic clinic in Islamabad. From the moment you walk in, you're greeted with professionalism, care, and a calming atmosphere. Dr. Anser and his team are incredibly skilled, offering top-notch treatments using the latest technology and techniques. Whether it's a routine dental checkup, cosmetic procedure, or advanced aesthetic treatment, they truly deliver outstanding results with a personal touch. Highly recommended for anyone looking for quality care and a beautiful smile!",
      published_at: "2025-06-14T07:15:30.467069Z",
      review_id: "ChdDSUhNMG9nS0VKVDN6SVM2aHFyQjJBRRAB"
    }
  ]
}

const { data: live } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => live.value || EMBEDDED_DATA)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Dr. Anser and Associates: The Premium Dental Practice')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const businessBorough = computed(() => cleanString(b.value?.complete_address?.borough) || 'F-8 Markaz')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 51 2851122')
const businessAddress = computed(() => cleanString(b.value?.address) || 'First Floor, Med-City International Hospital, F-8 Markaz, Islamabad, 44000, Pakistan')
const reviewRating = computed(() => safeNumber(b.value?.review_rating) ?? 4.6)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 34)
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`)

const pageTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessBorough.value}, ${businessCity.value}`)
const pageDescription = computed(() => `${businessTitle.value} is a leading ${businessCategory.value.toLowerCase()} located at Med-City International Hospital, ${businessBorough.value}, ${businessCity.value}. Rated ${reviewRating.value} stars with comprehensive specialized dental care.`)

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    description: pageDescription.value,
    telephone: businessPhone.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || 'First Floor, Med-City International Hospital',
      addressLocality: businessCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '44000',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude) ?? 33.711068,
      longitude: safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 73.0406773
    },
    aggregateRating: {
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

const isMobileMenuOpen = ref(false)
const currentDayName = ref<string>('')

onMounted(() => {
  try {
    const day = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' })
    currentDayName.value = day
  } catch {
    currentDayName.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

const servicesList = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (!cats.length) {
    return [
      { name: 'General & Preventative Dentistry', desc: 'Comprehensive checkups, gentle teeth cleaning, and personal oral care guidance.' },
      { name: 'Dental Implants & Periodontics', desc: 'State-of-the-art permanent implant restorations and specialized gum treatments.' },
      { name: 'Endodontics (Root Canal)', desc: 'Precision pain-free root canal procedures to save natural teeth comfortably.' },
      { name: 'Oral & Maxillofacial Surgery', desc: 'Expert surgical procedures including wisdom tooth removal with minimal downtime.' },
      { name: 'Pediatric Dentistry', desc: 'Patient, gentle, and reassuring dental care specially designed for children and toddlers.' },
      { name: 'Orthodontics & Prosthodontics', desc: 'Advanced alignment solutions, crowns, bridges, and smile restoration.' }
    ]
  }

  const descMap: Record<string, string> = {
    'Dental clinic': 'Modern multi-specialty facility providing compassionate, comprehensive oral health care.',
    'Dental implants periodontist': 'Advanced surgical solutions for missing teeth and specialized periodontal therapy.',
    'Dental implants provider': 'Precision implant placement for lifelong natural-looking smile restoration.',
    'Dentist': 'Routine checkups, hygiene care, preventative treatments, and aesthetic tooth repairs.',
    'Endodontist': 'Specialized root canal treatment conducted with precision equipment for pain-free relief.',
    'Oral and maxillofacial surgeon': 'Expert tooth extraction, wisdom tooth surgery, and complex oral surgeries.',
    'Orthodontist': 'Braces and modern clear aligners to correct bite alignment and straighten teeth.',
    'Pediatric dentist': 'Gentle, reassuring child-friendly dental care for kids and toddlers in a safe setting.',
    'Prosthodontist': 'Custom dental crowns, bridges, and full mouth rehabilitation.'
  }

  return cats.map(c => ({
    name: c,
    desc: descMap[c] || 'Professional dental care tailored to patient comfort and clinical excellence.'
  }))
})

const enabledAttributes = computed(() => {
  const groups = safeArray<AboutGroup>(b.value?.about)
  const result: string[] = []
  for (const group of groups) {
    const options = safeArray<AboutOption>(group?.options)
    for (const opt of options) {
      if (opt?.enabled && opt?.name) {
        result.push(opt.name)
      }
    }
  }
  return result
})

const reviewsList = computed(() => {
  const reviews = safeArray<UserReview>(b.value?.user_reviews)
  const valid: UserReview[] = []
  const seenIds = new Set<string>()

  for (const rev of reviews) {
    const text = cleanString(rev?.text_original) || cleanString(rev?.text_translated) || cleanString(rev?.Description)
    if (text) {
      const id = rev?.review_id || rev?.Name || text.substring(0, 20)
      if (!seenIds.has(id)) {
        seenIds.add(id)
        valid.push({
          ...rev,
          Description: text
        })
      }
    }
  }

  return valid.slice(0, 6)
})

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReview(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

const hoursDays = [
  { day: 'Monday', key: 'Monday' },
  { day: 'Tuesday', key: 'Tuesday' },
  { day: 'Wednesday', key: 'Wednesday' },
  { day: 'Thursday', key: 'Thursday' },
  { day: 'Friday', key: 'Friday' },
  { day: 'Saturday', key: 'Saturday' },
  { day: 'Sunday', key: 'Sunday' }
]

function getDayHours(dayKey: string): string {
  const hoursObj = b.value?.open_hours || {}
  const dayArr = hoursObj[dayKey as keyof typeof hoursObj]
  if (Array.isArray(dayArr) && dayArr.length > 0) {
    return dayArr.join(', ')
  }
  return 'Closed'
}

const faqItems = [
  {
    q: 'Where is Dr. Anser and Associates located in Islamabad?',
    a: `We are located on the First Floor of Med-City International Hospital in F-8 Markaz, Islamabad, 44000, Pakistan. Our location offers convenient access and wheelchair-accessible seating.`
  },
  {
    q: 'What specialized dental services do you offer?',
    a: `Our team includes specialists in Dental Implants, Root Canals (Endodontics), Oral & Maxillofacial Surgery, Pediatric Dentistry, Orthodontics, and Prosthodontics. We provide full dental care for adults and children.`
  },
  {
    q: 'Are treatments pain-free and safe for children?',
    a: `Yes. Patients frequently praise our compassionate, gentle approach. Our pediatric dentists specialize in making toddlers and kids feel relaxed and stress-free. Procedures like root canals and implant placements are conducted with modern technique to ensure total comfort.`
  },
  {
    q: 'What are your clinic operating hours?',
    a: `We are open Monday through Thursday and Saturday from 12:00 PM to 8:00 PM, Friday from 12:00 PM to 9:00 PM, and Sunday from 2:00 PM to 8:00 PM.`
  },
  {
    q: 'How can I schedule an appointment?',
    a: `You can reach us directly by calling +92 51 2851122 or by filling out the enquiry form on our website to request your preferred date and time.`
  },
  {
    q: 'Is wheelchair accessible seating available at the practice?',
    a: `Yes, Dr. Anser and Associates features wheelchair accessible seating and accessible facilities at Med-City International Hospital.`
  }
]

const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')
const formErrors = ref<Record<string, string>>({})

function validateForm() {
  const errors: Record<string, string> = {}
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const message = formState.value.message.trim()

  if (!name) {
    errors.name = 'Please enter your full name.'
  } else if (name.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  if (!email) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = 'Please enter a valid email address.'
  } else if (email.length > 254) {
    errors.email = 'Email address must be 254 characters or fewer.'
  }

  if (formState.value.phone.trim().length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!message) {
    errors.message = 'Please enter your message or enquiry.'
  } else if (message.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  if (!validateForm()) return

  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened. If it did not, please call us directly at +92 51 2851122.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@dramserdental.com'
  const subject = `Enquiry from ${formState.value.name.trim()} via website`
  const bodyText = `Name: ${formState.value.name.trim()}
Email: ${formState.value.email.trim()}
Phone: ${formState.value.phone.trim() || 'Not provided'}

Message:
${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = `Your email application has been launched with your enquiry ready to send. If your email app did not open, please call us directly at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Could not open your default email application. Please call us directly at ${businessPhone.value}.`
  }
}

const brokenImages = ref<Record<string, boolean>>({})
function onImgError(event: Event, key: string) {
  brokenImages.value[key] = true
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900 [--brand:#0e7490] [--brand-dark:#155e75] [--brand-soft:#ecfeff] [--brand-ink:#0e7490]">
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-lg">
          <div class="w-10 h-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            A
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-slate-900 text-base sm:text-lg leading-tight group-hover:text-teal-700 transition-colors">
              Dr. Anser &amp; Associates
            </span>
            <span class="text-xs text-slate-500 font-medium">The Premium Dental Practice</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors">Specialties</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors">Hours</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold bg-teal-50 text-teal-800 hover:bg-teal-100 transition-colors border border-teal-200/80 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-teal-700" />
            <span>{{ businessPhone }}</span>
          </a>
          <a
            href="#contact"
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
          >
            Book Visit
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle main menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <div
        id="mobile-navigation"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 border-b border-slate-100"
          @click="isMobileMenuOpen = false"
        >About</a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 border-b border-slate-100"
          @click="isMobileMenuOpen = false"
        >Specialties</a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 border-b border-slate-100"
          @click="isMobileMenuOpen = false"
        >Reviews</a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 border-b border-slate-100"
          @click="isMobileMenuOpen = false"
        >Hours</a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 border-b border-slate-100"
          @click="isMobileMenuOpen = false"
        >Location</a>
        <a
          href="#faq"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 border-b border-slate-100"
          @click="isMobileMenuOpen = false"
        >FAQ</a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700"
          @click="isMobileMenuOpen = false"
        >Contact Us</a>

        <div class="pt-2 flex flex-col gap-2">
          <a
            :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
            class="w-full flex items-center justify-center gap-2 py-3 rounded-lg text-sm font-semibold bg-teal-50 text-teal-800 border border-teal-200"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            Call {{ businessPhone }}
          </a>
          <a
            href="#contact"
            class="w-full text-center py-3 rounded-lg text-sm font-semibold text-white bg-(--brand)"
            @click="isMobileMenuOpen = false"
          >
            Request Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <section class="relative bg-gradient-to-b from-teal-950 via-teal-900 to-slate-900 text-white overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-800/60 border border-teal-600/40 text-teal-200 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4 text-teal-300" />
                <span>Med-City International Hospital, F-8 Markaz</span>
              </div>

              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white leading-tight text-pretty">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-teal-100/90 leading-relaxed font-normal text-pretty max-w-2xl">
                Comprehensive, specialized dental care in Islamabad. From pain-free root canals and pediatric dentistry to state-of-the-art dental implants and surgical restorations.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <div class="flex items-center gap-2 bg-teal-900/80 px-4 py-2 rounded-xl border border-teal-700/50">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-white text-base">{{ reviewRating }}</span>
                  <span class="text-xs text-teal-200">({{ reviewCount }} verified reviews)</span>
                </div>

                <div v-if="enabledAttributes.length" class="flex items-center gap-2 bg-teal-900/80 px-4 py-2 rounded-xl border border-teal-700/50 text-teal-200 text-xs font-medium">
                  <UIcon name="i-lucide-check-circle" class="w-4 h-4 text-teal-300" />
                  <span>{{ enabledAttributes[0] }}</span>
                </div>
              </div>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-bold text-slate-900 bg-teal-300 hover:bg-teal-200 transition-all shadow-lg hover:shadow-teal-400/20 focus:outline-hidden focus:ring-2 focus:ring-teal-300"
                >
                  <UIcon name="i-lucide-calendar" class="w-5 h-5 mr-2" />
                  Request Appointment
                </a>

                <a
                  :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-teal-800/80 hover:bg-teal-800 border border-teal-600/60 transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-400"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call Clinic
                </a>

                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-5 py-3.5 rounded-xl text-sm font-medium text-teal-200 hover:text-white transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-1.5" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-2xl border border-teal-700/40 bg-teal-900/50">
                <img
                  v-if="b?.thumbnail && !brokenImages['hero']"
                  :src="b.thumbnail"
                  alt="Dr. Anser and Associates Dental Practice"
                  class="w-full h-72 sm:h-96 object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  @error="onImgError($event, 'hero')"
                />
                <div v-else class="w-full h-80 bg-gradient-to-br from-teal-800 to-slate-900 flex flex-col items-center justify-center p-8 text-center">
                  <UIcon name="i-lucide-stethoscope" class="w-16 h-16 text-teal-300 mb-4" />
                  <span class="text-xl font-bold text-white">Dr. Anser &amp; Associates</span>
                  <span class="text-sm text-teal-200 mt-1">The Premium Dental Practice</span>
                </div>

                <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-slate-950 via-slate-900/80 to-transparent p-6 text-white">
                  <div class="text-xs uppercase tracking-wider text-teal-300 font-semibold mb-1">Clinic Location</div>
                  <div class="font-medium text-sm text-slate-100">First Floor, Med-City International Hospital</div>
                  <div class="text-xs text-slate-300">F-8 Markaz, Islamabad</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="highlights" class="py-8 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="p-4">
              <div class="text-3xl font-extrabold text-teal-800">{{ reviewRating }} / 5</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wide mt-1">Patient Satisfaction</div>
              <div class="text-xs text-slate-500 mt-0.5">Based on {{ reviewCount }} Google Reviews</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-extrabold text-teal-800">9+</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wide mt-1">Specialties Offered</div>
              <div class="text-xs text-slate-500 mt-0.5">Implants, Surgery, Pediatrics &amp; Endodontics</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-extrabold text-teal-800">F-8 Markaz</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wide mt-1">Central Location</div>
              <div class="text-xs text-slate-500 mt-0.5">Med-City International Hospital</div>
            </div>
            <div class="p-4">
              <div class="text-3xl font-extrabold text-teal-800">7 Days</div>
              <div class="text-xs font-semibold text-slate-600 uppercase tracking-wide mt-1">Weekly Availability</div>
              <div class="text-xs text-slate-500 mt-0.5">Afternoon &amp; Evening Appointments</div>
            </div>
          </div>
        </div>
      </section>

      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-teal-700 font-bold text-sm tracking-wider uppercase">
                <span class="w-8 h-0.5 bg-teal-600"></span>
                <span>About Our Practice</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Premium Oral Healthcare Delivered with Compassion &amp; Precision
              </h2>

              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                Situated on the First Floor of Med-City International Hospital in F-8 Markaz, Islamabad, <strong>Dr. Anser and Associates</strong> brings together top dental specialists committed to exceptional clinical outcomes.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Whether you require urgent wisdom tooth removal, pain-free root canal treatment, pediatric care for young toddlers, or permanent dental implants, our team prioritizes patient comfort, strict hygiene standards, and clear communication at every step.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs flex items-start gap-3">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Pain-Free Approach</h3>
                    <p class="text-xs text-slate-600 mt-1">Gentle techniques and patient reassurance for stress-free visits.</p>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs flex items-start gap-3">
                  <UIcon name="i-lucide-user" class="w-6 h-6 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Child-Friendly Dentists</h3>
                    <p class="text-xs text-slate-600 mt-1">Specialized pediatric care reassuring kids and toddlers.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  Why Patients Recommend Dr. Anser &amp; Associates
                </h3>

                <ul class="space-y-4">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-slate-900 text-sm block">State-of-the-Art Equipment &amp; Cleanliness</strong>
                      <span class="text-slate-600 text-xs">Patients highlight minimal waiting times and impeccable clinical hygiene.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-slate-900 text-sm block">Comprehensive Specialist Team</strong>
                      <span class="text-slate-600 text-xs">Endodontists, Periodontists, Oral Surgeons, Orthodontists, and Pediatric Dentists under one roof.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-slate-900 text-sm block">Transparent Procedure Explanations</strong>
                      <span class="text-slate-600 text-xs">Doctors thoroughly explain what to expect before treatment begins.</span>
                    </div>
                  </li>
                  <li v-if="enabledAttributes.length" class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="w-5 h-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <strong class="text-slate-900 text-sm block">Wheelchair Accessible Facility</strong>
                      <span class="text-slate-600 text-xs">Comfortable seating and accessible hospital infrastructure for all patients.</span>
                    </div>
                  </li>
                </ul>

                <div class="pt-2">
                  <a href="#contact" class="inline-flex w-full items-center justify-center px-4 py-3 rounded-xl bg-teal-50 text-teal-800 font-semibold text-sm hover:bg-teal-100 transition-colors border border-teal-200">
                    Schedule Your Consultation
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="services" class="py-16 sm:py-24 bg-white border-y border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-teal-700 font-bold text-sm tracking-wider uppercase">
              <span class="w-8 h-0.5 bg-teal-600"></span>
              <span>Clinical Excellence</span>
              <span class="w-8 h-0.5 bg-teal-600"></span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Our Dental Specialties &amp; Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Providing full-spectrum dental treatment backed by advanced technology and multi-specialty clinical expertise.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(service, idx) in servicesList"
              :key="idx"
              class="bg-slate-50 p-6 rounded-2xl border border-slate-200 hover:border-teal-300 transition-all hover:shadow-md flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-stethoscope" class="w-6 h-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">{{ service.name }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ service.desc }}</p>
              </div>

              <div class="pt-6 border-t border-slate-200/60 mt-6">
                <a href="#contact" class="inline-flex items-center text-xs font-bold text-teal-700 hover:text-teal-900 gap-1">
                  <span>Enquire about {{ service.name }}</span>
                  <UIcon name="i-lucide-chevron-right" class="w-4 h-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="py-16 bg-gradient-to-r from-teal-900 to-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl lg:text-4xl font-extrabold tracking-tight">
            Nervous About Dental Treatment?
          </h2>
          <p class="text-teal-100 text-base sm:text-lg max-w-2xl mx-auto leading-relaxed">
            Our compassionate specialists take the time to answer all your questions, ensuring gentle and comfortable dental care for you and your family.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a href="#contact" class="px-6 py-3.5 rounded-xl font-bold bg-teal-300 text-slate-950 hover:bg-teal-200 transition-colors shadow-md">
              Book Your Appointment
            </a>
            <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="px-6 py-3.5 rounded-xl font-semibold bg-teal-800 text-white hover:bg-teal-700 border border-teal-600 transition-colors">
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <div class="inline-flex items-center gap-2 text-teal-700 font-bold text-sm tracking-wider uppercase mb-2">
                <span class="w-8 h-0.5 bg-teal-600"></span>
                <span>Selected Patient Feedback</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                What Our Patients Say
              </h2>
            </div>

            <div class="flex items-center gap-4 bg-white p-4 rounded-xl border border-slate-200 shadow-xs">
              <div class="text-right">
                <div class="text-2xl font-extrabold text-slate-900">{{ reviewRating }} out of 5</div>
                <div class="text-xs text-slate-500">Based on {{ reviewCount }} verified reviews</div>
              </div>
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(rev, idx) in reviewsList"
              :key="rev.review_id || idx"
              class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.ProfilePicture && !brokenImages[`rev-${idx}`]"
                      :src="rev.ProfilePicture"
                      :alt="rev.Name || 'Patient'"
                      class="w-10 h-10 rounded-full object-cover border border-slate-200"
                      loading="lazy"
                      @error="onImgError($event, `rev-${idx}`)"
                    />
                    <div v-else class="w-10 h-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-sm">
                      {{ (rev.Name || 'P').charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <div class="font-bold text-slate-900 text-sm capitalize">{{ rev.Name || 'Patient' }}</div>
                      <div class="text-xs text-slate-400">Verified Patient Review</div>
                    </div>
                  </div>

                  <div class="flex text-amber-400">
                    <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                  </div>
                </div>

                <p class="text-sm text-slate-600 leading-relaxed whitespace-pre-line">
                  <template v-if="(rev.Description || '').length > 220 && !expandedReviews[rev.review_id || String(idx)]">
                    {{ (rev.Description || '').substring(0, 220) }}...
                  </template>
                  <template v-else>
                    {{ rev.Description }}
                  </template>
                </p>

                <button
                  v-if="(rev.Description || '').length > 220"
                  type="button"
                  class="text-xs font-semibold text-teal-700 hover:text-teal-900 focus:outline-hidden"
                  @click="toggleReview(rev.review_id || String(idx))"
                >
                  {{ expandedReviews[rev.review_id || String(idx)] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <div class="pt-4 border-t border-slate-100 mt-4 flex items-center justify-between text-xs text-slate-400">
                <span>Google Review</span>
                <span v-if="rev.published_at">{{ new Date(rev.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="hours" class="py-16 sm:py-24 bg-white border-y border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-teal-700 font-bold text-sm tracking-wider uppercase">
                <span class="w-8 h-0.5 bg-teal-600"></span>
                <span>Opening Hours</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Hours &amp; Schedule
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Dr. Anser and Associates operates seven days a week with convenient afternoon and evening appointments to suit busy work schedules and school hours.
              </p>

              <div class="bg-teal-50 border border-teal-200 rounded-xl p-4 flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="w-5 h-5 text-teal-700 shrink-0 mt-0.5" />
                <div class="text-xs text-teal-900">
                  <strong class="font-bold block text-sm mb-0.5">Appointment Recommended</strong>
                  Walk-ins are welcomed subject to availability, but scheduling in advance ensures minimal waiting time.
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-3">
                <h3 class="text-lg font-bold text-slate-900 mb-4 pb-2 border-b border-slate-200">
                  Weekly Timings (Asia/Karachi)
                </h3>

                <div
                  v-for="item in hoursDays"
                  :key="item.key"
                  class="flex items-center justify-between py-2.5 px-4 rounded-lg transition-colors"
                  :class="currentDayName === item.day ? 'bg-teal-100/80 border border-teal-300 font-bold text-teal-950' : 'text-slate-700 hover:bg-slate-100'"
                >
                  <div class="flex items-center gap-2">
                    <span class="text-sm">{{ item.day }}</span>
                    <span v-if="currentDayName === item.day" class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-teal-700 text-white">
                      Today
                    </span>
                  </div>
                  <span class="text-sm font-semibold">{{ getDayHours(item.key) }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="location" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="max-w-3xl space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 font-bold text-sm tracking-wider uppercase">
              <span class="w-8 h-0.5 bg-teal-600"></span>
              <span>Find Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Location &amp; Directions
            </h2>
            <p class="text-slate-600 text-base">
              Located inside Med-City International Hospital in the heart of F-8 Markaz, Islamabad.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-teal-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Address</h3>
                    <p class="text-sm text-slate-600 leading-relaxed mt-1">
                      {{ businessAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-3 border-t border-slate-100 pt-4">
                  <UIcon name="i-lucide-phone" class="w-6 h-6 text-teal-700 shrink-0 mt-1" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Phone</h3>
                    <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="text-sm text-teal-700 font-semibold hover:underline mt-1 block">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="border-t border-slate-100 pt-4 flex flex-col gap-3">
                  <a
                    :href="mapsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors"
                  >
                    <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
                    Open in Google Maps
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-white h-96">
              <iframe
                title="Dr. Anser and Associates Location Map"
                src="https://maps.google.com/maps?q=33.711068,73.0406773&hl=en&z=16&output=embed"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <section id="faq" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 font-bold text-sm tracking-wider uppercase">
              <span class="w-8 h-0.5 bg-teal-600"></span>
              <span>Patient Information</span>
              <span class="w-8 h-0.5 bg-teal-600"></span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqItems"
              :key="idx"
              class="group bg-slate-50 rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:none"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer focus:outline-hidden">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-right" class="w-5 h-5 text-slate-400 group-open:rotate-90 transition-transform shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 text-teal-300 font-bold text-sm tracking-wider uppercase">
                  <span class="w-8 h-0.5 bg-teal-400"></span>
                  <span>Get In Touch</span>
                </div>
                <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white">
                  Schedule Your Visit Today
                </h2>
                <p class="text-slate-300 text-base leading-relaxed">
                  Have a dental concern or wish to book an appointment? Contact our friendly reception team or submit your details via the form.
                </p>
              </div>

              <div class="space-y-4">
                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-800/80 border border-slate-700">
                  <div class="w-10 h-10 rounded-lg bg-teal-900 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400">Phone Appointment</div>
                    <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="text-base font-bold text-white hover:text-teal-300 transition-colors">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-slate-800/80 border border-slate-700">
                  <div class="w-10 h-10 rounded-lg bg-teal-900 text-teal-300 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400">Clinic Address</div>
                    <div class="text-sm font-semibold text-slate-200">First Floor, Med-City Hospital, F-8 Markaz, Islamabad</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white text-slate-900 rounded-2xl p-6 sm:p-8 shadow-xl">
              <h3 class="text-2xl font-extrabold text-slate-900 mb-2">Send an Appointment Enquiry</h3>
              <p class="text-xs text-slate-500 mb-6">This form opens your email app with your message ready to send.</p>

              <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 border border-emerald-200 text-emerald-900 rounded-xl text-sm leading-relaxed mb-6" aria-live="polite">
                {{ formFeedback }}
              </div>

              <div v-if="formStatus === 'error'" class="p-4 bg-rose-50 border border-rose-200 text-rose-900 rounded-xl text-sm leading-relaxed mb-6" aria-live="polite">
                {{ formFeedback }}
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                <div class="sr-only" aria-hidden="true">
                  <label for="honeypot-website">Do not fill this</label>
                  <input id="honeypot-website" type="text" v-model="formState.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="form-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                    Your Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input
                    id="form-name"
                    type="text"
                    v-model="formState.name"
                    autocomplete="name"
                    maxlength="100"
                    required
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                    placeholder="e.g. Hamza Ahmed"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.name }}</p>
                </div>

                <div class="grid sm:grid-cols-2 gap-4">
                  <div>
                    <label for="form-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="form-email"
                      type="email"
                      v-model="formState.email"
                      autocomplete="email"
                      maxlength="254"
                      required
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.email }}</p>
                  </div>

                  <div>
                    <label for="form-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Phone Number (Optional)
                    </label>
                    <input
                      id="form-phone"
                      type="tel"
                      v-model="formState.phone"
                      autocomplete="tel"
                      maxlength="30"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'err-phone' : undefined"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                      placeholder="+92 300 1234567"
                    />
                    <p v-if="formErrors.phone" id="err-phone" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.phone }}</p>
                  </div>
                </div>

                <div>
                  <label for="form-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                    Enquiry Details <span class="text-rose-600">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="formState.message"
                    rows="4"
                    maxlength="2000"
                    required
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-message' : undefined"
                    class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                    placeholder="Describe your dental concern or preferred appointment time..."
                  ></textarea>
                  <p v-if="formErrors.message" id="err-message" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.message }}</p>
                </div>

                <button
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full py-3.5 px-6 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 min-h-[44px] disabled:opacity-50"
                >
                  <span v-if="formStatus === 'sending'">Preparing Enquiry...</span>
                  <span v-else>Submit Enquiry</span>
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-3">
            <div class="text-white font-bold text-lg">Dr. Anser &amp; Associates</div>
            <p class="text-xs text-slate-400 leading-relaxed">
              The Premium Dental Practice offering specialized oral care, pediatric dentistry, and dental implants at Med-City International Hospital, F-8 Markaz, Islamabad.
            </p>
          </div>

          <div>
            <div class="text-white font-semibold text-sm mb-3">Quick Navigation</div>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Specialties</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Book Visit</a></li>
            </ul>
          </div>

          <div>
            <div class="text-white font-semibold text-sm mb-3">Contact Information</div>
            <div class="space-y-2 text-xs">
              <p>{{ businessAddress }}</p>
              <p>Phone: <a :href="`tel:${businessPhone.replace(/\s+/g, '')}`" class="text-teal-400 hover:underline">{{ businessPhone }}</a></p>
            </div>
          </div>

          <div>
            <div class="text-white font-semibold text-sm mb-3">Operating Hours</div>
            <p class="text-xs text-slate-400 leading-relaxed">
              Mon–Thu, Sat: 12 PM – 8 PM<br />
              Friday: 12 PM – 9 PM<br />
              Sunday: 2 PM – 8 PM
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-center text-slate-500">
          &copy; {{ new Date().getFullYear() }} Dr. Anser and Associates: The Premium Dental Practice. All rights reserved.
        </div>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex gap-3">
      <a
        :href="`tel:${businessPhone.replace(/\s+/g, '')}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-bold bg-teal-50 text-teal-800 border border-teal-200 min-h-[44px]"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-teal-700" />
        Call Clinic
      </a>

      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-bold bg-(--brand) text-white shadow-xs min-h-[44px]"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        Book Visit
      </a>
    </div>
  </div>
</template>
