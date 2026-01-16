<template>
  <div class="w-full bg-white border-b border-gray-200 px-4 py-3">
    <div class="flex flex-col lg:flex-row gap-3 items-center w-full max-w-[1920px] mx-auto">
      
      <div class="flex items-center gap-2 w-full lg:max-w-md">
        <div class="relative flex-1 group">
          <input 
            type="text" 
            placeholder="Austin, TX" 
            class="w-full pl-4 pr-12 py-2.5 border border-[#2D74BB] rounded-full text-sm font-medium transition-all duration-300 hover:border-blue-400 focus:outline-none focus:ring-1 focus:ring-blue-100"
          />
          <div class="absolute right-2 top-1/2 -translate-y-1/2 flex items-center gap-2">
            <span class="text-gray-300 text-xl cursor-pointer hover:text-gray-500 transition-colors">×</span>
            <button class="bg-[#00569C] p-1.5 rounded-full text-white hover:bg-blue-800 transition-colors">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="3"><path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" /></svg>
            </button>
          </div>
        </div>
        <button class="lg:hidden p-2 border border-blue-200 rounded-full relative hover:bg-blue-50 transition-colors group">
          <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4" /></svg>
          <span class="absolute -top-1 -right-1 bg-[#2D74BB] text-white text-[10px] w-4 h-4 rounded-full flex items-center justify-center font-bold border-2 border-white">2</span>
        </button>
      </div>

      <div class="flex items-center gap-2 w-full lg:w-auto overflow-x-auto no-scrollbar">
        <button class="flex items-center px-4 py-2 border border-[#2D74BB] rounded-lg text-[13px] font-bold text-[#2D74BB] bg-[#F1F7FC] transition-all duration-300 hover:border-blue-400">
          For Sale <svg class="w-3 h-3 ml-2" fill="currentColor" viewBox="0 0 20 20"><path d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" /></svg>
        </button>
        <button class="flex items-center px-4 py-2 border border-gray-300 rounded-lg text-[13px] text-gray-700 font-medium transition-all duration-300 hover:border-[#2D74BB] hover:bg-gray-50">
          Price <svg class="w-3 h-3 ml-2" fill="currentColor" viewBox="0 0 20 20"><path d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" /></svg>
        </button>
        <button class="hidden lg:flex items-center px-4 py-2 border border-gray-300 rounded-lg text-[13px] text-gray-700 font-medium transition-all duration-300 hover:border-[#2D74BB]">Beds & Baths ▾</button>
        <button class="hidden lg:flex items-center px-4 py-2 border border-gray-300 rounded-lg text-[13px] text-gray-700 font-medium transition-all duration-300 hover:border-[#2D74BB]">Property Type ▾</button>
        <button class="hidden lg:flex items-center px-4 py-2 border border-gray-300 rounded-md text-sm font-medium text-gray-700 transition-all duration-300 ease-in-out hover:border-blue-500 hover:bg-blue-50/20">
          <svg class="h-4 w-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10" /></svg>
          Filters
        </button>
        <button class="flex-1 lg:flex-none bg-[#1063AD] text-white px-6 py-2.5 rounded-full font-bold text-sm whitespace-nowrap hover:bg-blue-800 transition-all ml-auto">
          Save Search
        </button>
      </div>

    </div>
  </div>
</template>