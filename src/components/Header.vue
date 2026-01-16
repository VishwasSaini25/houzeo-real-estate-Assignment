<template>
  <div class="w-full">
    <header class="bg-white border-b border-gray-200 px-4 py-2">
      <div class="flex items-center justify-between w-full max-w-[1920px] mx-auto relative">
        <button class="lg:hidden text-gray-700">
          <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" /></svg>
        </button>
        
        <div class="absolute left-1/2 -translate-x-1/2 lg:static lg:translate-x-0">
          <h1 class="items-center flex h-7 lg:h-10">Houzeo</h1>
        </div>

        <nav class="hidden lg:flex justify-end flex-2 items-center space-x-6 text-[13px] mr-10 font-semibold text-gray-700">
          <span class="cursor-pointer hover:text-blue-600">Product ▾</span>
          <span class="cursor-pointer hover:text-blue-600">How Houzeo Works</span>
          <span class="cursor-pointer hover:text-blue-600">Reviews</span>
          <span class="cursor-pointer hover:text-blue-600">Buy ▾</span>
          <span class="cursor-pointer hover:text-blue-600">Sell ▾</span>
          <span class="cursor-pointer hover:text-blue-600">Pricing</span>
          <span class="cursor-pointer hover:text-blue-600">Resources ▾</span>
          <span class="cursor-pointer hover:text-blue-600">Sign In</span>
        </nav>

        <div class="flex items-center space-x-4">
          <div class="hidden lg:block text-right">
            <div class="text-[13px] font-bold text-gray-900">(844) 448-0110</div>
            <div class="text-[10px] text-gray-500 font-medium">(9am to 6pm CST, Mon-Sat)</div>
          </div>
          <button class="hidden sm:block bg-[#2D74BB] text-white px-5 py-2.5 rounded-lg text-sm font-bold hover:bg-blue-700 transition-colors">Start Free Listing</button>
          <button class="lg:hidden text-gray-700">
            <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17.982 18.725A7.488 7.488 0 0012 15.75a7.488 7.488 0 00-5.982 2.975m11.963 0a9 9 0 10-11.963 0m11.963 0A8.966 8.966 0 0112 21a8.966 8.966 0 01-5.982-2.275M15 9.75a3 3 0 11-6 0 3 3 0 016 0z" /></svg>
          </button>
        </div>
      </div>
    </header>
  </div>
</template>