<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Single data source logic as specified
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const embeddedData = {
  "longitude": 73.0406773,
  "input_id": "18727e5f-a6e1-4c26-a87f-c43b0f5b8866",
  "link": "https://www.google.com/maps/place/Dr.+Anser+and+Associates:+The+Premium+Dental+Practice/data=!4m7!3m6!1s0x38dfbf8a735aa057:0x6b7a6e63ff0876c1!8m2!3d33.711068!4d73.0406773!16s%2Fg%2F11n73526g7!19sChIJV6Bac4q_3zgRwXYI_2Nuems?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "7744623884976551617",
  "title": "Dr. Anser and Associates: The Premium Dental Practice",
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
  "category": "Dental clinic",
  "address": "First Floor, Dr. Anser and Associates: The Premium Dental Practice, Med-City International Hospital, F-8 Markaz F 8 Markaz F-8, Islamabad, 44000, Pakistan",
  "open_hours": {
    "Friday": [
      "12–9 PM"
    ],
    "Monday": [
      "12–8 PM"
    ],
    "Saturday": [
      "12–8 PM"
    ],
    "Sunday": [
      "2–8 PM"
    ],
    "Thursday": [
      "12–8 PM"
    ],
    "Tuesday": [
      "12–8 PM"
    ],
    "Wednesday": [
      "12–8 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 51 2851122",
  "plus_code": "P26R+C7 Islamabad, Pakistan",
  "review_count": 34,
  "review_rating": 4.6,
  "reviews_per_rating": {
    "1": 2,
    "2": 2,
    "3": 0,
    "4": 0,
    "5": 30
  },
  "latitude": 33.711068,
  "longtitude": 73.0406773,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeCHkAyjbxNkngcx79TUvA3PhCIbmWba5CZ-2Ii-VuYwJcrhGcosJWQbrMHpTbdeKzrM_9DOGx8ri7UoL1iRsypX7LVwxPk6z7d9J1Cw6sHspgxiukbzkXrlMEXKGYZD4RS6Okh=w408-h272-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38dfbf8a735aa057:0x6b7a6e63ff0876c1",
  "street_view_url": "",
  "place_id": "ChIJV6Bac4q_3zgRwXYI_2Nuems",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "complete_address": {
    "borough": "F-8 Markaz F 8 Markaz F-8",
    "street": "First Floor, Med-City International Hospital",
    "city": "Islamabad",
    "postal_code": "44000",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {
          "name": "Wheelchair accessible seating",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "hamza rahim",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUp59DuIbxc4uCIsjxldmO_I_SupKk2VyS3HqihhhfsgmaoQeo=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "An excellent dental clinic with state-of-the-art equipment, exceptional cleanliness, and a well-organized appointment system that respects patients’ time and ensures minimal waiting.\n\nDr. Sibt ul Hassan is an extremely professional, humble, and compassionate dentist who takes the time to listen to and address every concern of his patients. He thoroughly explains each procedure beforehand, including what to expect and any potential discomfort, ensuring that patients feel comfortable and well-informed throughout their treatment.\n\nI underwent a root canal treatment on one side and a dental implant on the other. His gentle approach, precision, and expertise made both procedures completely pain-free for me. Remarkably, I experienced no post-procedure pain or discomfort either.\n\nOverall, an exceptional experience in terms of professionalism, patient care, hygiene, and quality of treatment. Highly recommended to anyone seeking reliable and premium dental care.",
      "Images": null,
      "When": "a week ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25Rd1dtZG9XR1pQYUdKb2JWVjBiMUpTU1ZNM1IyYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/117280338216899022604/reviews?hl=en-US",
      "posted_at_unix_micros": 1795520055643499,
      "updated_at_unix_micros": 1795520055643499,
      "language": "en",
      "translated_lang": "",
      "text_original": "An excellent dental clinic with state-of-the-art equipment, exceptional cleanliness, and a well-organized appointment system that respects patients’ time and ensures minimal waiting.\n\nDr. Sibt ul Hassan is an extremely professional, humble, and compassionate dentist who takes the time to listen to and address every concern of his patients. He thoroughly explains each procedure beforehand, including what to expect and any potential discomfort, ensuring that patients feel comfortable and well-informed throughout their treatment.\n\nI underwent a root canal treatment on one side and a dental implant on the other. His gentle approach, precision, and expertise made both procedures completely pain-free for me. Remarkably, I experienced no post-procedure pain or discomfort either.\n\nOverall, an exceptional experience in terms of professionalism, patient care, hygiene, and quality of treatment. Highly recommended to anyone seeking reliable and premium dental care.",
      "text_translated": "",
      "published_at": "2026-11-24T11:34:15.643499Z"
    },
    {
      "Name": "Madiha Mohsin",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIlmk_QROUNqctlyTenBhb492GlhqZLjNwP6j6DkeV_ZmNzTg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "We had a wonderful experience during my child's dental visit. The dentist was extremely kind, patient, and professional, making my child feel comfortable and relaxed throughout the appointment. Everything was explained so nicely, and the entire experience was smooth and stress-free. Highly recommended for parents looking for a caring and child-friendly dentist. Thank you for the excellent service!",
      "Images": null,
      "When": "2 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25vM2VUVmxPSEpMU2pGbGFFWmpXR2czWnpnNVVWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108318381864643700444/reviews?hl=en-US",
      "posted_at_unix_micros": 1795092887858637,
      "updated_at_unix_micros": 1795092887858637,
      "language": "en",
      "translated_lang": "",
      "text_original": "We had a wonderful experience during my child's dental visit. The dentist was extremely kind, patient, and professional, making my child feel comfortable and relaxed throughout the appointment. Everything was explained so nicely, and the entire experience was smooth and stress-free. Highly recommended for parents looking for a caring and child-friendly dentist. Thank you for the excellent service!",
      "text_translated": "",
      "published_at": "2026-11-19T12:54:47.858637Z"
    },
    {
      "Name": "Sumaiya Mansoor",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJL8J9P4XAuYc08Kc-66q4UcMPgtQED8ti6Fq6OuxBLM8fRFpg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "We had a wonderful experience with Dr. Miraat Anser at Dr. Anser and Associates. He was incredibly patient and gentle while treating our 2-year-old, took the time to address our concerns, and made us feel reassured throughout the visit. His professionalism and child-friendly approach were truly appreciated. Highly recommended!",
      "Images": null,
      "When": "a week ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2w5d2RYTkhPVFZxVG5ocE56TTBNVmx0ZVd4Q1kyYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116914441526160902044/reviews?hl=en-US",
      "posted_at_unix_micros": 1795873197441358,
      "updated_at_unix_micros": 1795873197441358,
      "language": "en",
      "translated_lang": "",
      "text_original": "We had a wonderful experience with Dr. Miraat Anser at Dr. Anser and Associates. He was incredibly patient and gentle while treating our 2-year-old, took the time to address our concerns, and made us feel reassured throughout the visit. His professionalism and child-friendly approach were truly appreciated. Highly recommended!",
      "text_translated": "",
      "published_at": "2026-11-28T13:39:57.441358Z"
    },
    {
      "Name": "kiran dilnawaz",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIlCZwNEoGQxPKFj5ZpHuuno48YyE-yobrqzrvTWiCxBQZz7t8=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had a great experience with Dr.sibtul.Went for wisdom tooth removal,he explained everything clearly and made the entire procedure pain-free. His expertise as an oral and maxillofacial surgeon really shines through, along with the seamless treatment.highly recommended for anyone nervous about dental treatments!",
      "Images": null,
      "When": "2 weeks ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2poZmNGVlNaamh5TVhoMWVrWm1VRlY0VUdRNVQwRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103783352878388300755/reviews?hl=en-US",
      "posted_at_unix_micros": 1795251329476418,
      "updated_at_unix_micros": 1795251329476418,
      "language": "en",
      "translated_lang": "",
      "text_original": "I had a great experience with Dr.sibtul.Went for wisdom tooth removal,he explained everything clearly and made the entire procedure pain-free. His expertise as an oral and maxillofacial surgeon really shines through, along with the seamless treatment.highly recommended for anyone nervous about dental treatments!",
      "text_translated": "",
      "published_at": "2026-11-21T08:55:29.476418Z"
    },
    {
      "Name": "mohammad janjua",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJ3GWJvJ1YzLx5JicgENQVL6OaXcYA5URhcx7U7OfFLea1X8A=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Dr. Anser & Associates is hands down the best dental and aesthetic clinic in Islamabad. From the moment you walk in, you're greeted with professionalism, care, and a calming atmosphere. Dr. Anser and his team are incredibly skilled, offering top-notch treatments using the latest technology and techniques. Whether it's a routine dental checkup, cosmetic\nprocedure, or advanced aesthetic treatment, they truly deliver outstanding results with a personal touch. Highly recommended for anyone looking for quality care and a beautiful smile!",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VKVDN6SVM2aHFyQjJBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100043812131882870215/reviews?hl=en-US",
      "posted_at_unix_micros": 1749885330467069,
      "updated_at_unix_micros": 1749885330467069,
      "language": "en",
      "translated_lang": "",
      "text_original": "Dr. Anser & Associates is hands down the best dental and aesthetic clinic in Islamabad. From the moment you walk in, you're greeted with professionalism, care, and a calming atmosphere. Dr. Anser and his team are incredibly skilled, offering top-notch treatments using the latest technology and techniques. Whether it's a routine dental checkup, cosmetic\nprocedure, or advanced aesthetic treatment, they truly deliver outstanding results with a personal touch. Highly recommended for anyone looking for quality care and a beautiful smile!",
      "text_translated": "",
      "published_at": "2025-06-14T07:15:30.467069Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => live.value || embeddedData)

// Helper functions for defensive data handling
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (res.toLowerCase() === 'n/a') ? '' : res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Derived properties
const title = computed(() => cleanString(b.value?.title) || 'Dr. Anser and Associates: The Premium Dental Practice')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phone = computed(() => cleanString(b.value?.phone) || '+92 51 2851122')
const address = computed(() => cleanString(b.value?.address) || 'First Floor, Med-City International Hospital, F-8 Markaz, Islamabad, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const rating = computed(() => Number(b.value?.review_rating) || 4.6)
const reviewCount = computed(() => Number(b.value?.review_count) || 34)
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(address.value)}`)
const rawLatitude = computed(() => Number(b.value?.latitude))
const rawLongitude = computed(() => Number(b.value?.longitude || b.value?.longtitude))
const hasValidCoords = computed(() => Number.isFinite(rawLatitude.value) && Number.isFinite(rawLongitude.value))

const mapEmbedUrl = computed(() => {
  if (hasValidCoords.value) {
    return `https://maps.google.com/maps?q=${rawLatitude.value},${rawLongitude.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(address.value)}&z=15&output=embed`
})

// Specialty list from categories
const specialties = computed(() => {
  const cats = safeArray<string>(b.value?.categories)
  if (cats.length > 0) return cats
  return [
    'Dental clinic',
    'Dental implants periodontist',
    'Endodontist',
    'Oral and maxillofacial surgeon',
    'Orthodontist',
    'Pediatric dentist',
    'Prosthodontist'
  ]
})

// Enabled about attributes
const enabledAttributes = computed(() => {
  const list: string[] = []
  const aboutGroups = safeArray<any>(b.value?.about)
  for (const group of aboutGroups) {
    const opts = safeArray<any>(group?.options)
    for (const opt of opts) {
      if (opt?.enabled && opt?.name) {
        list.push(cleanString(opt.name))
      }
    }
  }
  return list
})

// Detailed services map for patient clarity
const serviceDetails = [
  {
    title: 'Dental Implants & Periodontics',
    tag: 'Permanent Restoration',
    icon: 'i-lucide-sparkles',
    description: 'Precision implant surgical placements and periodontal therapy for complete tooth restoration and healthy gum foundation.'
  },
  {
    title: 'Endodontics & Root Canal Therapy',
    tag: 'Pain-Free Relief',
    icon: 'i-lucide-activity',
    description: 'State-of-the-art endodontic treatment using advanced microscopic precision for pain-free natural tooth preservation.'
  },
  {
    title: 'Oral & Maxillofacial Surgery',
    tag: 'Surgical Expertise',
    icon: 'i-lucide-shield-check',
    description: 'Specialized wisdom tooth extractions, jaw alignment procedures, and complex oral surgery performed with minimal downtime.'
  },
  {
    title: 'Pediatric Dentistry',
    tag: 'Child-Friendly Care',
    icon: 'i-lucide-heart-handshake',
    description: 'Gentle, compassionate, and stress-free dental care tailored specifically for children and young teens in a comforting setting.'
  },
  {
    title: 'Orthodontics & Teeth Alignment',
    tag: 'Smile Transformation',
    icon: 'i-lucide-smile',
    description: 'Comprehensive orthodontic evaluations, modern clear aligners, and traditional braces for aesthetic and functional alignment.'
  },
  {
    title: 'Aesthetic & Prosthodontic Restorations',
    tag: 'Cosmetic Dentistry',
    icon: 'i-lucide-award',
    description: 'Custom ceramic crowns, veneers, teeth whitening, and prosthodontics designed to restore natural radiance and smile confidence.'
  }
]

// Customer reviews
const reviews = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.map(r => ({
    id: cleanString(r?.review_id) || Math.random().toString(),
    name: cleanString(r?.Name) || 'Patient Reviewer',
    rating: Number(r?.Rating || r?.rating_float) || 5,
    text: cleanString(r?.text_original || r?.Description || r?.text_translated),
    date: cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' }) : cleanString(r?.When) || 'Recent visit',
    avatar: cleanString(r?.ProfilePicture)
  })).filter(r => r.text.length > 0)
})

// Expanded reviews state
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Client-side day detection safely initialized
const currentDay = ref<string>('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    currentDay.value = days[todayIndex] || ''
  } catch {
    currentDay.value = ''
  }
})

// Opening hours array formatted
const openingHours = computed(() => {
  const hoursObj = b.value?.open_hours || {}
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return daysOrder.map(day => {
    const times = safeArray<string>(hoursObj[day])
    return {
      day,
      time: times.length > 0 ? times.join(', ') : '12–8 PM',
      isToday: currentDay.value === day
    }
  })
})

// Mobile menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Form state
const form = ref({
  name: '',
  phone: '',
  message: '',
  honeypot: ''
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleFormSubmit() {
  if (form.value.honeypot) {
    // Silent anti-spam fallback
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const msg = form.value.message.trim()

  if (!name || !msg) {
    formErrorMessage.value = 'Please fill out your name and message.'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  // Format mailto body
  const bodyText = `Patient Name: ${name}\nPhone: ${form.value.phone.trim() || 'Not provided'}\n\nMessage:\n${msg}`
  const subjectText = `Dental Appointment Enquiry from ${name}`
  
  // Create mailto link
  const mailtoUrl = `mailto:info@medcityhospital.pk?subject=${encodeURIComponent(subjectText)}&body=${encodeURIComponent(bodyText)}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formErrorMessage.value = 'Unable to launch default email app. Please call us directly at +92 51 2851122.'
    formStatus.value = 'error'
  }
}

// Image handling
const mainThumbnail = computed(() => cleanString(b.value?.thumbnail))
const thumbnailBroken = ref(false)
function handleThumbnailError() {
  thumbnailBroken.value = true
}

// SEO Meta
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Dr. Anser and Associates in Med-City International Hospital, F-8 Markaz Islamabad offers premium dental implants, root canals, oral surgery, pediatric care & orthodontics.`,
  ogTitle: title.value,
  ogDescription: `Premium dental practice in Islamabad offering expert dental implants, endodontics, oral surgery, and pediatric dentistry. Rated 4.6 stars.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: `Premium dental practice in Islamabad offering expert dental implants, endodontics, oral surgery, and pediatric dentistry.`,
})

// Mandatory OG declarations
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    image: mainThumbnail.value || undefined,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'First Floor, Med-City International Hospital, F-8 Markaz',
      addressLocality: city.value,
      postalCode: '44000',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: rawLatitude.value || 33.711068,
      longitude: rawLongitude.value || 73.0406773
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    :style="{
      '--brand': '#0f766e',
      '--brand-dark': '#115e59',
      '--brand-soft': '#f0fdfa',
      '--brand-ink': '#134e4a'
    }"
  >
    <!-- Skip to content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-teal-800 text-white px-4 py-2 rounded-md shadow-lg outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-teal-950 text-teal-100 text-xs sm:text-sm py-2 px-4 text-center border-b border-teal-800/50">
      <div class="max-w-7xl mx-auto flex items-center justify-between gap-4">
        <span class="inline-flex items-center gap-1.5 shrink-0">
          <UIcon name="i-lucide-map-pin" class="size-3.5 text-teal-400" />
          <span class="hidden sm:inline">Located at</span> Med-City International Hospital, F-8 Markaz, Islamabad
        </span>
        <div class="flex items-center gap-4 text-xs font-medium">
          <span class="hidden md:inline-flex items-center gap-1 text-teal-300">
            <UIcon name="i-lucide-clock" class="size-3.5" /> Open Today: 12:00 PM – 8:00 PM
          </span>
          <a :href="`tel:${phone}`" class="hover:text-white transition-colors flex items-center gap-1 font-semibold text-teal-200">
            <UIcon name="i-lucide-phone" class="size-3.5" /> {{ phone }}
          </a>
        </div>
      </div>
    </div>

    <!-- Sticky Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        <!-- Logo / Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-teal-700 text-white flex items-center justify-center shadow-md group-hover:bg-teal-800 transition-colors shrink-0">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-slate-900 text-base sm:text-lg leading-tight group-hover:text-teal-700 transition-colors">
              Dr. Anser & Associates
            </span>
            <span class="text-xs text-teal-700 font-medium tracking-wide uppercase">
              The Premium Dental Practice
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden lg:flex items-center gap-6 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-teal-700 transition-colors py-2">About Us</a>
          <a href="#services" class="hover:text-teal-700 transition-colors py-2">Specialties</a>
          <a href="#why-us" class="hover:text-teal-700 transition-colors py-2">Why Choose Us</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors py-2">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors py-2">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors py-2">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors py-2">FAQ</a>
        </nav>

        <!-- CTA Action -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            :href="`tel:${phone}`" 
            class="inline-flex items-center gap-2 bg-teal-700 hover:bg-teal-800 text-white font-medium text-sm px-4 py-2.5 rounded-lg shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone-call" class="size-4" />
            <span>Call Clinic</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          type="button" 
          class="lg:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="lg:hidden border-t border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-xl"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 px-3 rounded-md" 
          @click="closeMobileMenu"
        >About Us</a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 px-3 rounded-md" 
          @click="closeMobileMenu"
        >Specialties</a>
        <a 
          href="#why-us" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 px-3 rounded-md" 
          @click="closeMobileMenu"
        >Why Choose Us</a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 px-3 rounded-md" 
          @click="closeMobileMenu"
        >Selected Reviews</a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 px-3 rounded-md" 
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 px-3 rounded-md" 
          @click="closeMobileMenu"
        >Location & Map</a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 px-3 rounded-md" 
          @click="closeMobileMenu"
        >FAQ</a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="`tel:${phone}`" 
            class="w-full text-center bg-teal-700 text-white font-semibold py-3 rounded-lg shadow-sm hover:bg-teal-800 transition-colors flex items-center justify-center gap-2"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phone }}</span>
          </a>
          <a 
            :href="mapsUrl" 
            target="_blank" 
            rel="noopener noreferrer" 
            class="w-full text-center border border-slate-300 text-slate-700 font-medium py-2.5 rounded-lg hover:bg-slate-50 flex items-center justify-center gap-2"
          >
            <UIcon name="i-lucide-navigation" class="size-4" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-teal-900 via-teal-950 to-slate-900 text-white pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
        <!-- Abstract light graphic overlay -->
        <div class="absolute inset-0 opacity-15 pointer-events-none bg-[radial-gradient(#2dd4bf_1px,transparent_1px)] [background-size:24px_24px]"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <!-- Clinic Location Tag -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-800/60 border border-teal-600/40 text-teal-200 text-xs sm:text-sm font-medium backdrop-blur-xs">
                <UIcon name="i-lucide-hospital" class="size-4 text-teal-300" />
                <span>Med-City International Hospital, F-8 Markaz, Islamabad</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white leading-tight text-balance">
                {{ title }}
              </h1>

              <!-- Subheading Statement -->
              <p class="text-base sm:text-lg text-teal-100/90 leading-relaxed max-w-2xl mx-auto lg:mx-0 text-pretty">
                Providing specialized, compassionate, and pain-free dental care under one roof. Equipped with modern dental technology for root canals, dental implants, maxillofacial surgery, pediatric dentistry, and aesthetic transformations.
              </p>

              <!-- Trust Metrics Badge -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-2 bg-white/10 backdrop-blur-md px-4 py-2 rounded-xl border border-white/10">
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <span class="font-bold text-white text-base">{{ rating }}</span>
                  <span class="text-teal-200 text-xs">({{ reviewCount }} Google Reviews)</span>
                </div>

                <div v-if="enabledAttributes.length > 0" class="flex items-center gap-2 bg-white/10 backdrop-blur-md px-3.5 py-2 rounded-xl border border-white/10 text-xs text-teal-100">
                  <UIcon name="i-lucide-accessibility" class="size-4 text-teal-300" />
                  <span>{{ enabledAttributes[0] }}</span>
                </div>
              </div>

              <!-- Primary Action Buttons -->
              <div class="pt-4 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a 
                  :href="`tel:${phone}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 bg-teal-500 hover:bg-teal-400 text-teal-950 font-bold px-7 py-3.5 rounded-xl shadow-lg shadow-teal-500/20 transition-all transform hover:-translate-y-0.5 focus:outline-hidden focus:ring-2 focus:ring-teal-300"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ phone }}</span>
                </a>

                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 border border-teal-300/30 hover:bg-white/10 text-white font-medium px-6 py-3.5 rounded-xl transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-300"
                >
                  <UIcon name="i-lucide-calendar" class="size-5 text-teal-300" />
                  <span>Send Appointment Enquiry</span>
                </a>
              </div>
            </div>

            <!-- Hero Image & Badge Showcase -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md">
                <!-- Outer Decorative Glow -->
                <div class="absolute -inset-1.5 bg-gradient-to-r from-teal-500 to-emerald-400 rounded-3xl blur-xl opacity-30"></div>
                
                <div class="relative bg-teal-900 border border-teal-700/60 rounded-2xl overflow-hidden shadow-2xl">
                  <div v-if="mainThumbnail && !thumbnailBroken" class="aspect-4/3 w-full relative bg-teal-950">
                    <img 
                      :src="mainThumbnail" 
                      :alt="title" 
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleThumbnailError"
                    />
                    <div class="absolute inset-0 bg-gradient-to-t from-teal-950/90 via-transparent to-transparent"></div>
                    <div class="absolute bottom-3 left-4 right-4 text-xs text-teal-100 flex items-center justify-between">
                      <span class="font-medium">1st Floor Clinic View</span>
                      <span class="bg-teal-900/80 px-2 py-0.5 rounded-sm border border-teal-700">F-8 Markaz</span>
                    </div>
                  </div>

                  <!-- Fallback Hero Visual Graphic when image unavailable -->
                  <div v-else class="p-8 text-center bg-gradient-to-br from-teal-800 to-slate-900 space-y-4">
                    <div class="size-16 mx-auto rounded-2xl bg-teal-500/20 text-teal-300 flex items-center justify-center border border-teal-400/30">
                      <UIcon name="i-lucide-shield-check" class="size-10" />
                    </div>
                    <h3 class="text-xl font-bold text-white">State-of-the-Art Dental Facility</h3>
                    <p class="text-xs text-teal-200/80">Equipped with advanced diagnostic & surgical equipment for pain-free treatment.</p>
                  </div>

                  <!-- Quick Info Panel inside Hero Card -->
                  <div class="p-5 bg-teal-950/90 border-t border-teal-800/80 space-y-3 text-sm">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-teal-400 shrink-0 mt-0.5" />
                      <div class="text-teal-100 text-xs sm:text-sm">
                        <p class="font-semibold text-white">Med-City International Hospital</p>
                        <p class="text-teal-300">First Floor, F-8 Markaz, Islamabad</p>
                      </div>
                    </div>
                    <div class="flex items-center gap-3 pt-1 border-t border-teal-900 text-xs text-teal-200">
                      <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-400 shrink-0" />
                      <span>Cleanliness & Patient Hygiene First</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS STRIP -->
      <section id="highlights" class="bg-white border-b border-slate-200 py-8 shadow-xs scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-slate-200">
            
            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-800 flex items-center justify-center gap-1">
                <span>{{ rating }}</span>
                <UIcon name="i-lucide-star" class="size-6 text-amber-500 fill-current" />
              </div>
              <p class="text-xs sm:text-sm text-slate-600 font-medium mt-1">Google Rating (34 Reviews)</p>
            </div>

            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-800">
                <span>9+</span>
              </div>
              <p class="text-xs sm:text-sm text-slate-600 font-medium mt-1">Specialized Dental Fields</p>
            </div>

            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-800 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-shield-heart" class="size-7 text-teal-700" />
              </div>
              <p class="text-xs sm:text-sm text-slate-600 font-medium mt-1">Pain-Free & Gentle Care</p>
            </div>

            <div class="p-3">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-800 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-building-2" class="size-7 text-teal-700" />
              </div>
              <p class="text-xs sm:text-sm text-slate-600 font-medium mt-1">Med-City Hospital, F-8 Markaz</p>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100/80 px-3 py-1 rounded-md">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Premier Dental Care in Islamabad</span>
              </div>

              <h2 class="text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900 leading-tight">
                Comprehensive Dental Excellence with a Gentle, Patient-First Approach
              </h2>

              <p class="text-slate-600 leading-relaxed text-sm sm:text-base">
                Conveniently located on the First Floor of Med-City International Hospital in F-8 Markaz, Islamabad, 
                <strong class="text-slate-800">Dr. Anser and Associates</strong> brings together a team of experienced specialists covering endodontics, dental implants, oral surgery, pediatric dentistry, and orthodontics.
              </p>

              <p class="text-slate-600 leading-relaxed text-sm sm:text-base">
                Our practice is built around patient comfort, rigorous hygiene, minimal waiting times, and transparent explanations before any procedure begins. Whether you require routine dental care, complex wisdom tooth extractions, or child-friendly dental treatments, our doctors ensure a calm, reassuring experience.
              </p>

              <!-- Key Highlights Bullet List -->
              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 bg-white p-3.5 rounded-xl border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-sparkles" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h4 class="text-xs sm:text-sm font-semibold text-slate-900">Modern Equipment</h4>
                    <p class="text-xs text-slate-500">Advanced diagnostic & precision dental tools</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-3.5 rounded-xl border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-heart-handshake" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h4 class="text-xs sm:text-sm font-semibold text-slate-900">Child-Friendly Environment</h4>
                    <p class="text-xs text-slate-500">Gentle pediatric dentists for young kids</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-3.5 rounded-xl border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h4 class="text-xs sm:text-sm font-semibold text-slate-900">Strict Hygiene Standards</h4>
                    <p class="text-xs text-slate-500">Exceptional clinical cleanliness protocols</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 bg-white p-3.5 rounded-xl border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-accessibility" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h4 class="text-xs sm:text-sm font-semibold text-slate-900">Wheelchair Accessible</h4>
                    <p class="text-xs text-slate-500">Comfortable seating & easy elevator access</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Feature Card Grid -->
            <div class="lg:col-span-6">
              <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-md space-y-6">
                <h3 class="text-lg sm:text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-stethoscope" class="size-6 text-teal-700" />
                  <span>Multidisciplinary Dental Specialists</span>
                </h3>

                <div class="space-y-4 text-xs sm:text-sm text-slate-600">
                  <div class="p-3.5 bg-slate-50 rounded-xl border border-slate-200/80">
                    <p class="font-semibold text-slate-900">Oral & Maxillofacial Surgeons</p>
                    <p class="text-slate-500 mt-0.5">Specializing in pain-free wisdom tooth removals, dental implants, and jaw surgery.</p>
                  </div>

                  <div class="p-3.5 bg-slate-50 rounded-xl border border-slate-200/80">
                    <p class="font-semibold text-slate-900">Endodontists & Root Canal Experts</p>
                    <p class="text-slate-500 mt-0.5">Focusing on painless root canal preservation using microscopic accuracy.</p>
                  </div>

                  <div class="p-3.5 bg-slate-50 rounded-xl border border-slate-200/80">
                    <p class="font-semibold text-slate-900">Pediatric & Aesthetic Dentists</p>
                    <p class="text-slate-500 mt-0.5">Catering gently to toddlers, teens, and adults looking for smile transformations.</p>
                  </div>
                </div>

                <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
                  <span>Hospital-Based Facility</span>
                  <span class="font-semibold text-teal-800">1st Floor, Med-City Hospital</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SPECIALTIES / SERVICES SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-50 inline-block px-3 py-1 rounded-md">
              Specialized Offerings
            </h2>
            <h3 class="text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
              Our Clinical Specialties & Dental Treatments
            </h3>
            <p class="text-slate-600 text-sm sm:text-base">
              Each department is led by qualified dental specialists providing accurate diagnostics and customized treatment plans.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(service, idx) in serviceDetails" 
              :key="idx"
              class="bg-slate-50 hover:bg-teal-50/40 p-6 rounded-2xl border border-slate-200/90 hover:border-teal-300 transition-all shadow-2xs group flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="size-12 rounded-xl bg-teal-700 text-white flex items-center justify-center shadow-xs group-hover:bg-teal-800 transition-colors">
                    <UIcon :name="service.icon" class="size-6" />
                  </div>
                  <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-teal-100 text-teal-800">
                    {{ service.tag }}
                  </span>
                </div>

                <h4 class="text-lg font-bold text-slate-900 group-hover:text-teal-800 transition-colors">
                  {{ service.title }}
                </h4>

                <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="pt-6 mt-4 border-t border-slate-200/60 flex items-center justify-between text-xs font-medium text-teal-800">
                <span>Inquire for Treatment</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 group-hover:translate-x-1 transition-transform" />
              </div>
            </div>
          </div>

          <!-- Supported Dental Categories Tags -->
          <div class="bg-slate-100 p-6 rounded-2xl border border-slate-200">
            <p class="text-xs font-bold text-slate-700 uppercase tracking-wider mb-3">
              Full List of Available Specialties in Practice:
            </p>
            <div class="flex flex-wrap gap-2">
              <span 
                v-for="(cat, cIdx) in specialties" 
                :key="cIdx"
                class="bg-white border border-slate-300 text-slate-800 text-xs font-medium px-3 py-1.5 rounded-lg shadow-2xs"
              >
                {{ cat }}
              </span>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION (ATTRIBUTED TO CUSTOMER FEEDBACK) -->
      <section id="why-us" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-24 relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-300 bg-teal-950 px-3 py-1 rounded-md border border-teal-800">
              Patient Feedback & Experience
            </span>
            <h2 class="text-2xl sm:text-3xl lg:text-4xl font-bold">
              Why Patients Trust Dr. Anser & Associates
            </h2>
            <p class="text-slate-300 text-sm sm:text-base">
              Key highlights frequently emphasized by our patients in verified Google reviews.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-6">
            
            <div class="bg-slate-800/90 border border-slate-700 p-6 rounded-2xl space-y-4">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Pain-Free Surgical Approach</h3>
              <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                Reviewers specifically highlight wisdom tooth removals, root canals, and implants conducted with exceptional precision and zero post-procedure discomfort.
              </p>
              <div class="pt-3 border-t border-slate-700/80 text-xs text-teal-300 italic">
                "His gentle approach made both procedures completely pain-free." — Verified Review
              </div>
            </div>

            <div class="bg-slate-800/90 border border-slate-700 p-6 rounded-2xl space-y-4">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Reassuring Pediatric Care</h3>
              <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                Parents praise our dentists for their gentle, patient demeanor when treating toddlers and young children, turning potentially stressful visits into calm experiences.
              </p>
              <div class="pt-3 border-t border-slate-700/80 text-xs text-teal-300 italic">
                "Incredibly patient and gentle while treating our 2-year-old." — Verified Review
              </div>
            </div>

            <div class="bg-slate-800/90 border border-slate-700 p-6 rounded-2xl space-y-4">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-white">Organized Appointments & Hygiene</h3>
              <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                Patients appreciate an efficient booking system that respects patient time with minimal waiting, combined with high clinical cleanliness standards.
              </p>
              <div class="pt-3 border-t border-slate-700/80 text-xs text-teal-300 italic">
                "Exceptional cleanliness and well-organized appointment system." — Verified Review
              </div>
            </div>

          </div>

          <!-- Mid-Page Call to Action -->
          <div class="bg-gradient-to-r from-teal-800 to-teal-900 rounded-2xl p-8 border border-teal-600/50 flex flex-col sm:flex-row items-center justify-between gap-6">
            <div class="space-y-1 text-center sm:text-left">
              <h3 class="text-xl font-bold text-white">Need a Dental Consultation in Islamabad?</h3>
              <p class="text-xs sm:text-sm text-teal-100">Call our reception at Med-City Hospital directly to schedule your appointment.</p>
            </div>
            <a 
              :href="`tel:${phone}`" 
              class="shrink-0 bg-white hover:bg-teal-50 text-teal-900 font-bold px-6 py-3 rounded-xl shadow-md transition-colors flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone-call" class="size-5 text-teal-800" />
              <span>Call {{ phone }}</span>
            </a>
          </div>

        </div>
      </section>

      <!-- SELECTED CUSTOMER REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
            <div class="space-y-2">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-md">
                Patient Testimonials
              </span>
              <h2 class="text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
                Selected Reviews from Our Patients
              </h2>
              <p class="text-slate-600 text-sm">
                Real patient experiences published on Google Reviews.
              </p>
            </div>

            <div class="bg-white p-4 rounded-xl border border-slate-200 shadow-2xs flex items-center gap-4 shrink-0">
              <div class="text-center pr-4 border-r border-slate-200">
                <span class="text-2xl font-extrabold text-slate-900">{{ rating }}</span>
                <span class="text-xs text-slate-500 block">out of 5</span>
              </div>
              <div>
                <div class="flex text-amber-500 text-sm">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs text-slate-600 font-medium mt-1 block">
                  Based on {{ reviewCount }} Google Reviews
                </span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in reviews" 
              :key="rev.id"
              class="bg-white p-6 rounded-2xl border border-slate-200 shadow-2xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Rating & Date -->
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon 
                      v-for="s in rev.rating" 
                      :key="s" 
                      name="i-lucide-star" 
                      class="size-4 fill-current" 
                    />
                  </div>
                  <span class="text-xs text-slate-400">{{ rev.date }}</span>
                </div>

                <!-- Review Content -->
                <div class="text-slate-700 text-xs sm:text-sm leading-relaxed">
                  <p :class="{'line-clamp-4': !expandedReviews[rev.id]}">
                    "{{ rev.text }}"
                  </p>
                  <button 
                    v-if="rev.text.length > 200" 
                    type="button"
                    class="text-teal-700 hover:text-teal-900 text-xs font-semibold mt-1 focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <!-- Author Info -->
              <div class="pt-3 border-t border-slate-100 flex items-center gap-3">
                <div class="size-9 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-xs shrink-0">
                  <img 
                    v-if="rev.avatar" 
                    :src="rev.avatar" 
                    :alt="rev.name" 
                    class="size-9 rounded-full object-cover"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="rev.avatar = ''"
                  />
                  <span v-else>{{ rev.name.charAt(0).toUpperCase() }}</span>
                </div>
                <div>
                  <p class="text-xs font-bold text-slate-900 capitalize">{{ rev.name }}</p>
                  <p class="text-[10px] text-slate-400">Verified Google Patient</p>
                </div>
              </div>
            </div>
          </div>

          <div class="text-center pt-2">
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-teal-800 hover:text-teal-900 hover:underline"
            >
              <span>View all {{ reviewCount }} reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white scroll-mt-24 border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          
          <div class="text-center space-y-2">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-50 px-3 py-1 rounded-md">
              Clinic Schedule
            </span>
            <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">
              Opening Hours & Timings
            </h2>
            <p class="text-slate-600 text-sm">
              Dr. Anser and Associates operates weekly with convenient afternoon and evening consultation hours.
            </p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-2xs space-y-3">
            <div 
              v-for="item in openingHours" 
              :key="item.day"
              class="flex items-center justify-between py-3 px-4 rounded-xl transition-colors text-xs sm:text-sm"
              :class="item.isToday ? 'bg-teal-100/80 border border-teal-300 font-bold text-teal-950' : 'hover:bg-white text-slate-700 border border-transparent'"
            >
              <div class="flex items-center gap-2">
                <UIcon 
                  :name="item.isToday ? 'i-lucide-check-circle-2' : 'i-lucide-calendar'" 
                  class="size-4"
                  :class="item.isToday ? 'text-teal-800' : 'text-slate-400'"
                />
                <span>{{ item.day }}</span>
                <span v-if="item.isToday" class="text-[10px] uppercase font-extrabold bg-teal-800 text-white px-2 py-0.5 rounded-full">
                  Today
                </span>
              </div>
              <span class="font-medium">{{ item.time }}</span>
            </div>
          </div>

          <p class="text-center text-xs text-slate-500">
            Note: Appointments are scheduled prior to visit to maintain minimal waiting times.
          </p>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-2">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-md">
              Hospital Location
            </span>
            <h2 class="text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
              Visit Our Practice in F-8 Markaz
            </h2>
            <p class="text-slate-600 text-sm">
              Located at Med-City International Hospital in the central business district of Islamabad.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address details -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
              <h3 class="text-lg font-bold text-slate-900 flex items-center gap-2 border-b border-slate-100 pb-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-teal-700" />
                <span>Address & Contact</span>
              </h3>

              <div class="space-y-4 text-xs sm:text-sm text-slate-700">
                <div>
                  <p class="font-semibold text-slate-900">Full Clinic Address:</p>
                  <p class="text-slate-600 mt-1 leading-relaxed">{{ address }}</p>
                </div>

                <div>
                  <p class="font-semibold text-slate-900">Hospital & Floor:</p>
                  <p class="text-slate-600 mt-0.5">Med-City International Hospital, First Floor</p>
                </div>

                <div>
                  <p class="font-semibold text-slate-900">Telephone Contact:</p>
                  <a :href="`tel:${phone}`" class="text-teal-800 font-bold hover:underline block mt-0.5">
                    {{ phone }}
                  </a>
                </div>

                <div v-if="enabledAttributes.length > 0">
                  <p class="font-semibold text-slate-900">Facility Accessibility:</p>
                  <p class="text-slate-600 mt-0.5">{{ enabledAttributes.join(', ') }}</p>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full text-center bg-teal-700 hover:bg-teal-800 text-white font-semibold py-3 rounded-xl shadow-xs transition-colors flex items-center justify-center gap-2 text-xs sm:text-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embed Map Iframe -->
            <div class="lg:col-span-7 bg-white p-2 rounded-2xl border border-slate-200 shadow-sm overflow-hidden h-96">
              <iframe 
                :src="mapEmbedUrl" 
                class="w-full h-full rounded-xl border-0" 
                loading="lazy" 
                aria-label="Google Map location of Dr. Anser and Associates"
                title="Location Map"
              ></iframe>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS (FAQ) -->
      <section id="faq" class="py-16 sm:py-24 bg-white scroll-mt-24 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-10">
          
          <div class="text-center space-y-2">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-50 px-3 py-1 rounded-md">
              Information & Help
            </span>
            <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm">
              Common questions answered based on our clinic location, services, and appointment policies.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 p-5 rounded-2xl border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-sm sm:text-base">
                <span>Where is the clinic located in Islamabad?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-teal-700" />
                </span>
              </summary>
              <p class="mt-3 text-xs sm:text-sm text-slate-600 leading-relaxed">
                The practice is located on the First Floor of Med-City International Hospital, F-8 Markaz, Islamabad (Postal Code: 44000).
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-2xl border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-sm sm:text-base">
                <span>What dental specialties are available at Dr. Anser & Associates?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-teal-700" />
                </span>
              </summary>
              <p class="mt-3 text-xs sm:text-sm text-slate-600 leading-relaxed">
                Our clinic hosts specialists across Endodontics (painless root canals), Dental Implants & Periodontics, Oral & Maxillofacial Surgery, Orthodontics, Pediatric Dentistry, and Prosthodontics.
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-2xl border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-sm sm:text-base">
                <span>Do you treat young children and toddlers?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-teal-700" />
                </span>
              </summary>
              <p class="mt-3 text-xs sm:text-sm text-slate-600 leading-relaxed">
                Yes, our pediatric dental team specializes in child-friendly dental visits, ensuring young patients remain comfortable, relaxed, and reassured throughout treatments.
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-2xl border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-sm sm:text-base">
                <span>What are the opening hours of the practice?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-teal-700" />
                </span>
              </summary>
              <p class="mt-3 text-xs sm:text-sm text-slate-600 leading-relaxed">
                We are open Monday through Thursday and Saturday from 12:00 PM to 8:00 PM, Friday from 12:00 PM to 9:00 PM, and Sunday from 2:00 PM to 8:00 PM.
              </p>
            </details>

            <details class="group bg-slate-50 p-5 rounded-2xl border border-slate-200 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer text-sm sm:text-base">
                <span>Is the clinic wheelchair accessible?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-teal-700" />
                </span>
              </summary>
              <p class="mt-3 text-xs sm:text-sm text-slate-600 leading-relaxed">
                Yes, Med-City International Hospital provides wheelchair accessible seating and elevator access to the first floor.
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION WITH ENQUIRY COMPOSER FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center max-w-3xl mx-auto space-y-2">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-teal-100 px-3 py-1 rounded-md">
              Get in Touch
            </span>
            <h2 class="text-2xl sm:text-3xl lg:text-4xl font-bold text-slate-900">
              Contact Reception or Send an Enquiry
            </h2>
            <p class="text-slate-600 text-sm">
              Have questions regarding appointments, treatments, or clinic schedules? Reach out below.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Info Sidebar -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-2xs space-y-6">
              <h3 class="text-lg font-bold text-slate-900 border-b border-slate-100 pb-3">
                Direct Contact Information
              </h3>

              <div class="space-y-4 text-xs sm:text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-semibold text-slate-900">Telephone Appointment Line:</p>
                    <a :href="`tel:${phone}`" class="text-teal-800 font-bold hover:underline text-base block mt-0.5">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-building" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-semibold text-slate-900">Location:</p>
                    <p class="text-slate-600 mt-0.5">First Floor, Med-City International Hospital, F-8 Markaz, Islamabad</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <p class="font-semibold text-slate-900">Consultation Timings:</p>
                    <p class="text-slate-600 mt-0.5">Mon–Thu, Sat: 12–8 PM | Fri: 12–9 PM | Sun: 2–8 PM</p>
                  </div>
                </div>
              </div>

              <div class="p-4 bg-teal-50 rounded-xl border border-teal-200 text-xs text-teal-900 space-y-1">
                <p class="font-bold flex items-center gap-1.5">
                  <UIcon name="i-lucide-info" class="size-4 text-teal-700" />
                  <span>Immediate Assistance</span>
                </p>
                <p class="text-teal-800">For urgent dental pain or same-day appointment availability, please call the clinic phone directly.</p>
              </div>
            </div>

            <!-- Email Message Form -->
            <div class="lg:col-span-7 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
              <div>
                <h3 class="text-lg font-bold text-slate-900">Send an Online Enquiry</h3>
                <p class="text-xs text-slate-500 mt-1">This form prepares your message and opens your default email client to send to reception.</p>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-4">
                
                <!-- Honeypot Anti-Spam Field -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input id="website-hp" type="text" v-model="form.honeypot" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="patient-name" class="block text-xs font-semibold text-slate-700 mb-1">
                    Your Full Name <span class="text-red-500">*</span>
                  </label>
                  <input 
                    id="patient-name"
                    type="text" 
                    required
                    maxlength="100"
                    v-model="form.name"
                    placeholder="e.g. Hamza Ali"
                    class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-slate-900"
                  />
                </div>

                <div>
                  <label for="patient-phone" class="block text-xs font-semibold text-slate-700 mb-1">
                    Phone Number (Optional)
                  </label>
                  <input 
                    id="patient-phone"
                    type="tel" 
                    maxlength="30"
                    v-model="form.phone"
                    placeholder="e.g. +92 300 1234567"
                    class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-slate-900"
                  />
                </div>

                <div>
                  <label for="patient-msg" class="block text-xs font-semibold text-slate-700 mb-1">
                    Enquiry Details <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="patient-msg"
                    required
                    rows="4"
                    maxlength="2000"
                    v-model="form.message"
                    placeholder="Please specify treatment required, preferred day, or questions..."
                    class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-slate-900"
                  ></textarea>
                </div>

                <!-- Error feedback -->
                <div v-if="formStatus === 'error'" class="p-3 bg-red-50 border border-red-200 rounded-lg text-xs text-red-700" aria-live="polite">
                  {{ formErrorMessage }}
                </div>

                <!-- Success feedback -->
                <div v-if="formStatus === 'success'" class="p-3 bg-emerald-50 border border-emerald-200 rounded-lg text-xs text-emerald-800" aria-live="polite">
                  Your email app should have opened with your message ready to send. If it did not open, please call us directly at <strong>{{ phone }}</strong>.
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-teal-700 hover:bg-teal-800 disabled:bg-slate-400 text-white font-semibold py-3 px-6 rounded-xl shadow-xs transition-colors flex items-center justify-center gap-2 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                  >
                    <UIcon name="i-lucide-mail" class="size-4" />
                    <span>Prepare & Send Email Message</span>
                  </button>
                  <p class="text-[11px] text-slate-400 text-center mt-2">
                    Note: Clicking prepares the email in your app. You must press send in your email client.
                  </p>
                </div>

              </form>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 text-xs py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-8 border-b border-slate-800">
          
          <div class="space-y-3 md:col-span-2">
            <div class="flex items-center gap-2 text-white font-bold text-base">
              <div class="size-8 rounded-lg bg-teal-700 text-white flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span>Dr. Anser & Associates</span>
            </div>
            <p class="text-slate-400 text-xs max-w-sm leading-relaxed">
              The Premium Dental Practice at Med-City International Hospital, F-8 Markaz, Islamabad. Offering expert dental implants, endodontics, oral surgery, pediatric care, and aesthetic dentistry.
            </p>
          </div>

          <div class="space-y-2">
            <p class="text-white font-semibold text-sm">Quick Links</p>
            <ul class="space-y-1.5">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Specialties</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-teal-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location & Map</a></li>
            </ul>
          </div>

          <div class="space-y-2">
            <p class="text-white font-semibold text-sm">Contact Info</p>
            <p class="text-slate-300">Med-City International Hospital</p>
            <p class="text-slate-400">First Floor, F-8 Markaz, Islamabad</p>
            <p class="text-teal-400 font-bold mt-1">{{ phone }}</p>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <a href="#main-content" class="hover:text-teal-400 transition-colors flex items-center gap-1">
            <span>Back to top</span>
            <UIcon name="i-lucide-arrow-up" class="size-3.5" />
          </a>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BOTTOM ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        :href="`tel:${phone}`" 
        class="flex-1 bg-teal-700 text-white font-bold py-3 rounded-xl shadow-xs text-xs text-center flex items-center justify-center gap-2 hover:bg-teal-800 transition-colors"
      >
        <UIcon name="i-lucide-phone-call" class="size-4" />
        <span>Call Reception</span>
      </a>

      <a 
        :href="mapsUrl" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 border border-slate-300 bg-slate-50 text-slate-800 font-semibold py-3 rounded-xl text-xs text-center flex items-center justify-center gap-2 hover:bg-slate-100 transition-colors"
      >
        <UIcon name="i-lucide-navigation" class="size-4 text-teal-700" />
        <span>Get Directions</span>
      </a>
    </div>
  </div>
</template>
