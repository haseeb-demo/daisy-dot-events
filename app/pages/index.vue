<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Daisy Dot Events",
  category: "Event planner",
  address: "208 Service Rd East I-10, Islamabad, 44000, Pakistan",
  phone: "+92 300 5015794",
  rating: 5,
  review_count: 3,
  hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  reviews: [
    {
      name: "Ayesha Ali",
      rating: 5,
      text: "Thank you Ayesha for always providing the best services. You are truly one of the most helpful and talented people I know. You consistently go above and beyond for all my events, and I’m so grateful.",
      date: "2025-07-02"
    },
    {
      name: "syed hasnain",
      rating: 5,
      text: "Good service",
      date: "2025-06-18"
    }
  ],
  lat: 33.6525368,
  lng: 73.0451298
}

const accentColors = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const isMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional event planning services in Islamabad. Rated ${business.rating} stars by our clients.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const sections = ['About', 'Reviews', 'Contact']
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="accentColors">
    <header class="sticky top-0 z-50 border-b border-stone-200 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <div class="text-lg font-bold">{{ business.title }}</div>
        
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in sections" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-medium hover:text-(--brand)">{{ item }}</a>
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="rounded-xs bg-(--brand) px-4 py-2 text-sm font-semibold text-white hover:bg-(--brand-dark)">Call Now</a>
        </div>

        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMenuOpen" class="border-t border-stone-100 bg-white p-4 md:hidden">
        <a v-for="item in sections" :key="item" :href="`#${item.toLowerCase()}`" class="block py-2 font-medium" @click="isMenuOpen = false">{{ item }}</a>
      </div>
    </header>

    <main>
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24">
        <h1 class="text-4xl font-extrabold tracking-tight md:text-6xl">{{ business.title }}</h1>
        <p class="mt-6 text-xl text-stone-600">Professional event planning services in Islamabad. Dedicated to making your special moments unforgettable.</p>
        <div class="mt-8 flex flex-wrap gap-4">
          <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="rounded-xs bg-(--brand) px-6 py-3 font-semibold text-white hover:bg-(--brand-dark)">Call Now</a>
          <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.lat},${business.lng}`" target="_blank" rel="noopener noreferrer" class="rounded-xs border border-stone-300 px-6 py-3 font-semibold hover:bg-stone-50">Get Directions</a>
        </div>
      </section>

      <section id="about" class="bg-stone-50 py-16">
        <div class="mx-auto max-w-7xl px-4">
          <h2 class="text-3xl font-bold">About</h2>
          <p class="mt-4 max-w-2xl text-lg text-stone-600">Daisy Dot Events provides expert event planning services in Islamabad. Our clients praise our helpfulness, talent, and commitment to going above and beyond to ensure every event is a success.</p>
        </div>
      </section>

      <section id="reviews" class="mx-auto max-w-7xl px-4 py-16">
        <h2 class="text-3xl font-bold">Selected reviews</h2>
        <div class="mt-8 grid gap-6 md:grid-cols-2">
          <div v-for="review in business.reviews" :key="review.name" class="rounded-lg border border-stone-200 p-6">
            <div class="flex items-center gap-1 mb-2">
              <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-4 text-amber-400" />
            </div>
            <p class="text-stone-700 whitespace-pre-line">{{ review.text }}</p>
            <p class="mt-4 font-semibold text-sm">— {{ review.name }}</p>
          </div>
        </div>
      </section>

      <section id="contact" class="mx-auto max-w-7xl px-4 py-16">
        <h2 class="text-3xl font-bold">Visit Us</h2>
        <div class="mt-8 grid gap-8 md:grid-cols-2">
          <div>
            <p class="text-lg">{{ business.address }}</p>
            <a :href="`tel:${business.phone.replace(/\D/g, '')}`" class="mt-4 block text-(--brand-ink) font-semibold">{{ business.phone }}</a>
            <div class="mt-8">
              <iframe :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`" width="100%" height="300" loading="lazy" title="Location map" class="rounded-lg border-0" referrerpolicy="no-referrer-when-downgrade"></iframe>
            </div>
          </div>
          <div>
            <h3 class="font-bold">Opening Hours</h3>
            <ul class="mt-4 space-y-2">
              <li v-for="(hours, day) in business.hours" :key="day" class="flex justify-between border-b border-stone-100 py-1">
                <span class="font-medium">{{ day }}</span>
                <span>{{ hours[0] }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 bg-stone-100 py-12 text-center text-sm text-stone-600">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
