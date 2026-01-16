<template>
  <div class="bg-white rounded-2xl overflow-hidden border border-gray-100 shadow-sm transition-all duration-300 hover:shadow-2xl hover:-translate-y-1 group cursor-pointer flex flex-col">
    <div class="relative h-60 overflow-hidden group/slider">
      <img 
        :src="item.images[currentIdx]" 
        class="w-full h-full object-cover transition-opacity duration-500" 
        loading="lazy" 
      />
      
      <div class="absolute inset-0 flex items-center justify-between px-2 opacity-0 group-hover/slider:opacity-100 transition-opacity">
        <button @click.stop="prevImg" class="p-1.5 bg-white/80 rounded-full text-gray-800 hover:bg-white"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M15 19l-7-7 7-7" /></svg></button>
        <button @click.stop="nextImg" class="p-1.5 bg-white/80 rounded-full text-gray-800 hover:bg-white"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M9 5l7 7-7 7" /></svg></button>
      </div>

      <div class="absolute top-3 left-3 bg-white/95 px-3 py-1 rounded-full text-[11px] font-bold text-gray-800 shadow-sm border border-gray-100">
        {{ item.daysOnHouzeo }} days on Houzeo
      </div>
      
      <button class="absolute top-3 right-3 text-white group/heart transition-transform active:scale-90">
        <svg class="w-7 h-7 drop-shadow-md fill-white/20 stroke-white transition-all hover:text-red-500 hover:fill-red-500 hover:animate-pulse" viewBox="0 0 24 24">
          <path stroke-width="1.5" d="M21 8.25c0-2.485-2.099-4.5-4.688-4.5-1.935 0-3.597 1.126-4.312 2.733-.715-1.607-2.377-2.733-4.313-2.733C5.1 3.75 3 5.765 3 8.25c0 7.22 9 12 9 12s9-4.78 9-12z" />
        </svg>
      </button>

      <div class="absolute bottom-3 left-1/2 -translate-x-1/2 flex space-x-1.5">
        <div 
          v-for="(_, i) in item.images" :key="i"
          class="w-1.5 h-1.5 rounded-full transition-all duration-300 shadow-sm"
          :class="i === currentIdx ? 'bg-white scale-125' : 'bg-white/50'"
        ></div>
      </div>
    </div>

    <div class="p-4 flex-1">
      <div class="flex items-center gap-2 mb-1.5 ">
        <div class="border rounded-2xl flex items-center justify-center p-1">
        <span class="w-2.5 h-2.5 rounded-full bg-[#17BD8D] mr-1"></span>
        <span class="text-[11px] font-bold text-gray-500 uppercase tracking-tight">{{ item.status }}</span>
        </div>
        <span class="ml-auto flex items-center text-gray-400 text-xs font-semibold"><svg class="w-3.5 h-3.5 mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/><path stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/></svg> 2.3k</span>
      </div>
      
      <div class="flex items-baseline justify-between mb-1">
        <div class="text-[28px] font-black leading-none text-[#0B5AA5]">{{ item.price }}</div>
        <div class="flex items-center gap-2 text-[13px] font-semibold text-gray-700">
          <span><b class="text-[#0B5AA5]">{{ item.beds }}</b> Beds</span>
          <span><b class="text-[#0B5AA5]">{{ item.baths }}</b> Baths</span>
          <span><b class="text-[#0B5AA5]">{{ item.sqft }}</b> sqft.</span>
        </div>
      </div>
      <div class="flex">
      <p class="text-[13px] font-bold text-gray-800 truncate mb-0.5">{{ item.address }}</p>
      <p class="text-[13px] text-gray-800 truncate mb-0.5 pl-1">{{ item.subaddress }}</p>
      </div>
      <p class="text-[11px] text-gray-400 font-semibold uppercase tracking-wider">Nashville (Real Tracs Mid) MLS-TN</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
const props = defineProps(['item']);
const currentIdx = ref(0);
const nextImg = () => currentIdx.value = (currentIdx.value + 1) % props.item.images.length;
const prevImg = () => currentIdx.value = (currentIdx.value - 1 + props.item.images.length) % props.item.images.length;
</script>