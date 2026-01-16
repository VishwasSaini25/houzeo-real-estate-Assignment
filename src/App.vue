<template>
  <div class="min-h-screen flex flex-col bg-white">
    <Header />
    <FilterBar />
    
    <main class="flex flex-col lg:flex-row flex-1 overflow-hidden">
      <section class="hidden lg:block w-full lg:w-[45%] h-100vh lg:h-100vh lg:sticky border-r border-gray-100">

        <iframe 
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3444.6!2d-97.7!3d30.3!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMzDCsDE4JzAwLjAiTiA5N8KwNDInMDAuMCJX!5e0!3m2!1sen!2sus!4v1" 
          class="w-full h-full border-0 grayscale-[0.1]" 
          allowfullscreen="" 
          loading="lazy">
        </iframe>
      </section>

      <section class="w-full lg:w-[55%] p-4 lg:p-8 bg-[#F8FAFC] overflow-y-auto">
        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center mb-6 gap-3">
          <div>
            <h1 class="text-xl font-extrabold text-gray-900">Austin, TX real estate & homes for sale</h1>
            <p class="text-sm text-gray-500 font-bold">2,010 Homes</p>
          </div>
          <div class="flex items-center text-sm font-bold text-[#2D74BB] cursor-pointer group">
            <span class="text-gray-400 mr-2 font-semibold">Sort by:</span>
            <span class="group-hover:text-blue-800 transition-colors">New Listing ▾</span>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 pb-24 lg:pb-0">
          <PropertyCard v-for="item in properties" :key="item.id" :item="item" />
        </div>
      </section>

      <div class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 lg:hidden">
        <button class="bg-[#1063AD] text-white px-8 py-3 rounded-full shadow-2xl flex items-center gap-2 font-bold text-sm hover:scale-105 active:scale-95 transition-transform">
          Map <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" /></svg>
        </button>
      </div>
    </main>
  </div>
</template>

<script setup>
import Header from './components/Header.vue';
import FilterBar from './components/FilterBar.vue';
import PropertyCard from './components/PropertyCard.vue';

const properties = [
  {
    id: 1,
    status: 'House For Sale',
    price: '$3,349,000',
    beds: 4,
    baths: 3,
    sqft: 998,
    address: '2856 Meadow Park Ave,',
    subaddress: ' Henderson, NV 89052',
    daysOnHouzeo: 6,
    images: [
      '../src/assets/images/1.png',
      '../src/assets/images/2.png',
      '../src/assets/images/3.png',
      '../src/assets/images/4.png'

    ]
  },
  {
    id: 2,
    status: 'House For Sale',
    price: '$3,349,000',
    beds: 4,
    baths: 3,
    sqft: 998,
    address: '2856 Meadow Park Ave,',
    subaddress: ' Henderson, NV 89052',
    daysOnHouzeo: 6,
    images: [
      '../src/assets/images/1.png',
      '../src/assets/images/2.png',
      '../src/assets/images/3.png',
      '../src/assets/images/4.png'
    ]
  },
    {
    id: 3,
    status: 'House For Sale',
    price: '$3,349,000',
    beds: 4,
    baths: 3,
    sqft: 998,
    address: '2856 Meadow Park Ave,',
    subaddress: ' Henderson, NV 89052',
    daysOnHouzeo: 6,
    images: [
      '../src/assets/images/1.png',
      '../src/assets/images/2.png',
      '../src/assets/images/3.png',
      '../src/assets/images/4.png'
    ]
  },
    {
    id: 4,
    status: 'House For Sale',
    price: '$3,349,000',
    beds: 4,
    baths: 3,
    sqft: 998,
    address: '2856 Meadow Park Ave,',
    subaddress: ' Henderson, NV 89052',
    daysOnHouzeo: 6,
    images: [
      '../src/assets/images/1.png',
      '../src/assets/images/2.png',
      '../src/assets/images/3.png',
      '../src/assets/images/4.png'
    ]
  },
];
</script>