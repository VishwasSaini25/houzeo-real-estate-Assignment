<template>
  <div class="relative h-64 overflow-hidden group/slider">
    <div 
      class="flex transition-transform duration-500 ease-out h-full" 
      :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
    >
      <img 
        v-for="(img, index) in images" 
        :key="index" 
        :src="img" 
        loading="lazy"
        class="w-full h-full object-cover flex-shrink-0"
      />
    </div>

    <div class="absolute inset-0 flex items-center justify-between px-2 opacity-0 group-hover/slider:opacity-100 transition-opacity duration-300">
      <button @click.stop="prev" class="p-1.5 bg-white/90 rounded-full shadow hover:bg-white transition-colors">
        <svg class="w-5 h-5 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" /></svg>
      </button>
      <button @click.stop="next" class="p-1.5 bg-white/90 rounded-full shadow hover:bg-white transition-colors">
        <svg class="w-5 h-5 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" /></svg>
      </button>
    </div>

    <div class="absolute bottom-3 left-1/2 -translate-x-1/2 flex gap-1.5 opacity-0 group-hover/slider:opacity-100 transition-opacity duration-300">
      <span 
        v-for="(_, idx) in images" 
        :key="idx" 
        class="w-2 h-2 rounded-full transition-all"
        :class="idx === currentIndex ? 'bg-white scale-125' : 'bg-white/50'"
      ></span>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
const props = defineProps(['images']);
const currentIndex = ref(0);

const next = () => currentIndex.value = (currentIndex.value + 1) % props.images.length;
const prev = () => currentIndex.value = (currentIndex.value - 1 + props.images.length) % props.images.length;
</script>