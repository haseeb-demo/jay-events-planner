<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const business = {
  title: "Jay Events Planner",
  category: "Event planner",
  categories: ["Event planner"],
  address: "2nd Floor, Al Malik Centre, Office 2A Jinnah Ave, near Savour Foods, Block H G 7/2 Blue Area, Islamabad, 44000, G 7/2 Blue Area, Islamabad, 44080, Pakistan",
  complete_address: {
    borough: "Block H G 7/2 Blue Area",
    street: "2nd Floor, Al Malik Centre, Office 2A Jinnah Ave, near Savour Foods, Block H G 7/2 Blue Area, Islamabad, 44000",
    city: "Islamabad",
    postal_code: "44080",
    state: "",
    country: "PK"
  },
  phone: "+92 371 0518830",
  review_count: 23,
  review_rating: 4.8,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 22 },
  latitude: 33.7131003,
  longitude: 73.06342479999999,
  link: "https://www.google.com/maps/place/Jay+Events+Planner/data=!4m7!3m6!1s0x38dfbf6b6a380e25:0x2a5acdd33ed1f4a!8m2!3d33.7131003!4d73.0634248!16s%2Fg%2F11nhw9jwm9!19sChIJJQ44amu_3zgRSh_tM92spQI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfbHyeL79ai0JJRP-JR_80wqo1b2pW1VX-kszGaemE2wUa_7r5mX-Vi9AQ_SckfYGUrG76yniBxbFJv4_lmrwaBJETn1GvE7f7xTrzWdc3RQKftCQ01HlXnE0heMBpjtmlo9bRaQTj9U8g=w408-h272-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Sana Iqbal",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI3frUhN_cheAIkkmn-qO5jJjYxAM1r663tNH68QTaEU9EHRg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I truly appreciate the amazing work your team did for my Baat Pakki event. I was genuinely impressed by the outstanding decor and beautiful arrangements. Everything was done so perfectly and with great attention to detail. ❤️\n\nYour entire team was extremely cooperative, professional. Everything looked beautiful, and everyone loved it so much! ✨\n\nA big appreciation to the whole team for making my event so special and memorable. Outstanding work! Highly recommended! 👏🌸\n\nInshaAllah, we will definitely reach out to you again for our future events as well.💐",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLe7dgjHe8qg0GcybeEJNAe0C1trhCeR-p9b8e8Zp5LtcwMqV4VgTAwL_78KwqZi0bIisoztffzh1X_A5-NVRoA_Y4YFPU0PUXiKzRXamxEcYDgQSqmyPKUhjzV6Gvw2YKtnh3PpDvhCzgGh=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcvjXixkPauvgkVoZofqxM9R8fzcB5ROsUeRwIvo_TmpzdgnsWNIXcCxBLI5JHeHS0522hgcRtU-PDTr9MQ33B7PWFhDFFX5F1gF-kPX--cZ5BCjTaDbFVhcGvhVpROuLC3QyFCPfpvwftJ=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdz4vOSs8EHjoJFSDPwRXOIxYGPeF7N0zZXOXbjzQQUxZii7NylA3SKQCioex1LzVWWZgfqQfsZMh9FIwtLUaCRxxFlp2Rqm-8_gyDvqHQqU6E9k6t9-g7Y0iDfBzBqeSSMggeJUUwChSQ=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfeFmo3hwAksLW5DKYYmG6Dun9_5dCb9akGvCKQbvExhJqbHBKeGeWA3-JsDboaU9A6p_UstKLnF2x4yI95m7fiNcq3FIr1LKy8h-m38JAAiJYSt77rYJncwQ6F_4pDggeG3xXEkUhsFU8=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfGOyvmFEW5TOduBKDMmQcKKFrv3co90Ad7P-a8_SDLrIkKBfRnqUmch22-E-d-H9NxfB62RjLjZR2CB7n4zWyMOiZgYiA-sKGr2QPkE92CCckerY2sE-zv6dch7KPnJy5Aa7lwhSMMyYCb=k-no"
      ],
      published_at: "2026-08-23T11:25:21.589169Z"
    },
    {
      Name: "amna Ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK3J6llbvp9Mqq9cDbMS0DAbUzwO-otuuiXbTh_kJPlN3HzFA=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Had an excellent experience with Jay events for my intimate dhoki! The team is very professional and accommodating. My event decor was exactly the way I wanted and everything was managed very smoothly. Would definitely recommend them",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfsT4gKDycwWrX6N1b3WPgLuZIYQtXe_G_b7C-3dFBk6oZrYy6Dbon9NwE7L-PfQU-GiwxEpti2bS9sJeEQDbr6IH0PAVofOUWpSiIUWZ_uIraKORCAj0cYqUsbuZajhgbVzcc_x-xHzHk=k-no"
      ],
      published_at: "2026-09-08T20:33:26.338645Z"
    },
    {
      Name: "Aqsa Chaudhry",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWiQxuU30MusSChi0114lsFfi9yX2U0naWMgfgMNeG72bFWXHm1=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "I’m absolutely delighted with the decoration done by Jay Events for my event! ✨ Everything looked beautiful, elegant, and exactly how I had imagined it. The team was professional, creative, and paid attention to every little detail.\n\nThe setup looked stunning and really made the whole event feel extra special. I received so many compliments from my guests about the decoration. ❤️\n\nThank you Jay Events for making my event so beautiful and memorable. I’m truly happy with your work and would definitely recommend you to anyone looking for amazing event decoration! 🌸✨",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdLrr5e0nYxw5A6MP5Gova2HTHg4SFgjty4W4JFwNIAlpfOqCxEMlSphJxAovaiNZ56pDa2jeZmZng5qL4u6onsarpsoKdc4Ou0BdPgHaszN8Z7MwQyflZZKIZTkn0Xdf0BHNqnw4malg8=k-no"
      ],
      published_at: "2026-08-28T20:08:45.606221Z"
    },
    {
      Name: "Arooba Chaudhary",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWJXcnnSyGBbMY7w2X9N-wENESNrVtFmjBS7jngFRJDcdgUnzld=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We had a great experience. Booked jay events for a birthday and they did a fantastic Job\nSetup the whole thing in time. Recommended",
      Images: null,
      published_at: "2026-10-05T06:29:19.486766Z"
    },
    {
      Name: "fatima zahra",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXbuWn2oXqTNctdIimL6n7moG3Gr9rVOiASj4bJO8RmkGlpaJk=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "i would  like to say the decor turned out way better than we had envisioned. Also the staff was polite and professional throughout. Will definitely opt for these guys next time as well",
      Images: null,
      published_at: "2026-10-09T19:28:54.728093Z"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | Event Planner in Islamabad`,
  description: `Top-rated event planning and decor services in Block H G 7/2 Blue Area, Islamabad. Specializing in intimate events, baat pakki, dhoki, and celebrations with 4.8 stars from 23 reviews.`,
  ogTitle: `${business.title} | Event Planner in Islamabad`,
  ogDescription: `Professional event decoration and planning in Islamabad. Rated 4.8/5 by happy clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Event Planner in Islamabad`,
  twitterDescription: `Professional event decoration and planning in Islamabad. Rated 4.8/5 by happy clients.`
})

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

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const brandStyles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone })
    todayDayName.value = formatter.format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  return business.complete_address.street || business.address
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\+\d]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const galleryImages = computed(() => {
  const list: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    list.push({ url: business.thumbnail, alt: `${business.title} – Event Planner` })
  }
  business.user_reviews.forEach((review) => {
    if (review.Images) {
      review.Images.forEach((imgUrl) => {
        list.push({ url: imgUrl, alt: `Photo shared by ${review.Name} in a Google review` })
      })
    }
  })
  return list
})

const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

const formatDate = (iso: string) => {
  try {
    const d = new Date(iso)
    return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
  } catch {
    return ''
  }
}

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement
  const wrapper = target.closest('div')
  if (wrapper) {
    wrapper.style.display = 'none'
  } else {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-(--brand) selection:text-white">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-(--brand)"></span>
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a v-if="galleryImages.length > 0" href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="telLink" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 text-zinc-700 hover:text-zinc-900"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Services</a>
        <a v-if="galleryImages.length > 0" href="#gallery" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Gallery</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#contact" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-2">
          <a :href="telLink" class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-20 lg:py-28 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                {{ business.review_rating }} on Google · {{ business.review_count }} verified reviews
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg text-zinc-600 text-pretty max-w-2xl leading-relaxed">
                Expert event planning and immaculate decor in Islamabad. From intimate dhokis and baat pakki ceremonies to memorable celebrations, we manage every detail with precision and elegance.
              </p>

              <div class="flex flex-wrap gap-4 pt-2">
                <a :href="telLink" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Call {{ business.phone }}
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-md text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200 flex items-center gap-6 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-zinc-400 shrink-0" />
                  <span>Blue Area, Islamabad</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="w-4 h-4 text-zinc-400 shrink-0" />
                  <span>Open 24 Hours</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div v-if="business.thumbnail" class="relative rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-white aspect-4/3">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – Event Planner`"
                  width="408"
                  height="272"
                  decoding="async"
                  loading="eager"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-zinc-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-zinc-100 [&:not(:first-child)]:border-l">
            <div class="px-4">
              <div class="text-2xl font-bold text-zinc-900">{{ business.review_rating }} / 5.0</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider mt-1">Google Rating</div>
            </div>
            <div class="px-4">
              <div class="text-2xl font-bold text-zinc-900">{{ business.review_count }}+</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider mt-1">Happy Clients</div>
            </div>
            <div class="px-4">
              <div class="text-2xl font-bold text-zinc-900">24/7</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider mt-1">Availability</div>
            </div>
            <div class="px-4">
              <div class="text-2xl font-bold text-zinc-900">Islamabad</div>
              <div class="text-xs text-zinc-500 uppercase tracking-wider mt-1">Blue Area Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">About Our Practice</h2>
              <h3 class="text-3xl font-bold tracking-tight text-zinc-900">
                Crafting extraordinary celebrations with meticulous attention to detail
              </h3>
              <p class="text-zinc-600 leading-relaxed">
                Located in the heart of Blue Area, Islamabad, {{ business.title }} specializes in transforming venues into breathtaking backdrops for your most cherished milestones. Whether it is an intimate dhoki, a traditional baat pakki, a birthday, or a grand gathering, our professional team handles every element of decor and event coordination with unmatched creativity and care.
              </p>
              <p class="text-zinc-600 leading-relaxed">
                Clients consistently praise our cooperative staff, punctual setups, and ability to bring unique visions to life. We pride ourselves on creating seamless, stress-free events that you and your guests will remember for a lifetime.
              </p>
              <div class="pt-2">
                <a :href="telLink" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                  Speak with our event coordinators <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div v-if="galleryImages[0]" class="rounded-xl overflow-hidden shadow-md aspect-square bg-zinc-100">
                <img :src="galleryImages[0].url" :alt="galleryImages[0].alt" width="400" height="400" loading="lazy" class="w-full h-full object-cover" @error="handleImageError" />
              </div>
              <div v-if="galleryImages[1]" class="rounded-xl overflow-hidden shadow-md aspect-square bg-zinc-100 mt-8">
                <img :src="galleryImages[1].url" :alt="galleryImages[1].alt" width="400" height="400" loading="lazy" class="w-full h-full object-cover" @error="handleImageError" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-zinc-50 border-t border-b border-zinc-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Our Offerings</h2>
            <h3 class="text-3xl font-bold tracking-tight text-zinc-900">Comprehensive Event Planning & Decor</h3>
            <p class="text-zinc-600">Tailored event solutions designed around your personal style and occasion.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl shadow-xs border border-zinc-200 space-y-4">
              <div class="w-12 h-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-bold text-zinc-900">Event Decor & Styling</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Stunning floral arrangements, elegant stage setups, theme lighting, and meticulous aesthetic details that match your precise vision.
              </p>
            </div>

            <div class="bg-white p-8 rounded-xl shadow-xs border border-zinc-200 space-y-4">
              <div class="w-12 h-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-calendar" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-bold text-zinc-900">Milestone Celebrations</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Specialized planning and execution for Baat Pakki, Dhoki ceremonies, birthdays, anniversaries, and private gatherings.
              </p>
            </div>

            <div class="bg-white p-8 rounded-xl shadow-xs border border-zinc-200 space-y-4">
              <div class="w-12 h-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-users" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-bold text-zinc-900">End-to-End Management</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Professional coordination from start to finish, ensuring timely setup, smooth schedules, and a completely stress-free experience.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Gallery</h2>
            <h3 class="text-3xl font-bold tracking-tight text-zinc-900">Moments from Our Recent Events</h3>
            <p class="text-zinc-600">Photos shared by guests and clients on Google.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages.slice(0, 9)" :key="idx" class="rounded-xl overflow-hidden shadow-sm bg-zinc-100 aspect-4/3 border border-zinc-200">
              <img
                :src="img.url"
                :alt="img.alt"
                width="400"
                height="300"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                @error="handleImageError"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Why Clients Choose Us</h2>
            <h3 class="text-3xl font-bold tracking-tight text-zinc-900">Rated Exceptional by Our Clients</h3>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl border border-zinc-200 space-y-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <p class="text-zinc-700 italic text-sm leading-relaxed">
                "My event decor was exactly the way I wanted and everything was managed very smoothly."
              </p>
              <div class="text-xs font-semibold text-zinc-900">— amna Ahmed</div>
            </div>

            <div class="bg-white p-8 rounded-xl border border-zinc-200 space-y-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <p class="text-zinc-700 italic text-sm leading-relaxed">
                "Everything looked beautiful, elegant, and exactly how I had imagined it. The team was professional, creative, and paid attention to every little detail."
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Aqsa Chaudhry</div>
            </div>

            <div class="bg-white p-8 rounded-xl border border-zinc-200 space-y-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <p class="text-zinc-700 italic text-sm leading-relaxed">
                "Setup the whole thing in time. The staff was polite and professional throughout."
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Arooba Chaudhary</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Google Reviews</h2>
              <h3 class="text-3xl font-bold tracking-tight text-zinc-900">What Our Clients Say</h3>
              <div class="flex items-center gap-4 pt-2">
                <span class="text-5xl font-extrabold text-zinc-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex text-amber-400 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                  </div>
                  <div class="text-sm text-zinc-500">Based on {{ business.review_count }} Google reviews</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-3 bg-zinc-50 p-6 rounded-2xl border border-zinc-200">
              <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-4 text-sm">
                <span class="w-12 font-medium text-zinc-700">{{ stars }} star</span>
                <div class="flex-1 h-3 bg-zinc-200 rounded-full overflow-hidden">
                  <div
                    class="h-full bg-amber-400 rounded-full"
                    :style="{ width: business.review_count > 0 ? `${(Number(count) / business.review_count) * 100}%` : '0%' }"
                  ></div>
                </div>
                <span class="w-8 text-right text-zinc-500">{{ count }}</span>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div v-for="(review, idx) in business.user_reviews" :key="idx" class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-semibold text-zinc-900 text-sm">{{ review.Name }}</div>
                      <div class="text-xs text-zinc-500">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>

                <p class="text-zinc-700 text-sm whitespace-pre-line leading-relaxed" :class="{ 'line-clamp-4': !expandedReviews[idx] }">
                  {{ review.Description }}
                </p>

                <button
                  v-if="review.Description && review.Description.length > 200"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline"
                  @click="toggleReview(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>

              <div v-if="review.Images && review.Images.length > 0" class="flex gap-2 overflow-x-auto pt-2">
                <div v-for="(imgUrl, imgIdx) in review.Images" :key="imgIdx" class="w-16 h-16 rounded-lg overflow-hidden shrink-0 bg-zinc-200">
                  <img :src="imgUrl" alt="Review photo" width="64" height="64" loading="lazy" class="w-full h-full object-cover" @error="handleImageError" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours -->
      <section class="py-20 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Hours of Operation</h2>
            <h3 class="text-3xl font-bold tracking-tight text-zinc-900">Always Available for Your Events</h3>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 overflow-hidden shadow-xs">
            <div
              v-for="(hoursList, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-zinc-100 last:border-b-0 text-sm"
              :class="{ 'bg-(--brand-soft)/55 font-medium': todayDayName === day }"
            >
              <div class="flex items-center gap-2">
                <span class="text-zinc-900 font-medium">{{ day }}</span>
                <UBadge v-if="todayDayName === day" color="neutral" variant="subtle" size="xs">Today</UBadge>
              </div>
              <div class="text-zinc-600">
                <span v-for="(range, rIdx) in hoursList" :key="rIdx">{{ range }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section id="contact" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Visit Us</h2>
              <h3 class="text-3xl font-bold tracking-tight text-zinc-900">Our Office in Islamabad</h3>
              <p class="text-zinc-600 leading-relaxed">
                {{ cleanAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <a :href="telLink" class="flex items-center gap-3 text-zinc-700 hover:text-zinc-900">
                  <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Phone Number</div>
                    <div class="font-medium text-zinc-900">{{ business.phone }}</div>
                  </div>
                </a>

                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-500">Hours</div>
                    <div class="font-medium text-zinc-900">Open 24 Hours, Monday – Sunday</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex gap-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Get Directions
                </a>
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-medium rounded-md text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-xs">
                  View on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-md border border-zinc-200 aspect-16/9 bg-zinc-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="text-xl font-bold text-white flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-(--brand)"></span>
              {{ business.title }}
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional event planning and exquisite decor services in Block H G 7/2 Blue Area, Islamabad. Rated 4.8/5 on Google.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Navigation</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Connect</div>
            <ul class="space-y-2 text-sm">
              <li><a :href="telLink" class="hover:text-white transition-colors">{{ business.phone }}</a></li>
              <li><a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">View on Google Maps</a></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</div>
          <div class="flex items-center gap-4">
            <span>{{ cleanAddress }}</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
