<template>
  <div class="bg-green-600 text-white text-sm px-4 py-2 flex justify-between items-center gap-4 mb-4">
    <div class="flex items-center bg-white rounded-full overflow-hidden w-1/2">
      <select class="px-3 py-2 font-bold text-black bg-white bg-opacity-50 outline-none">
        <option>All Categories</option>
      </select>
      <input
          type="text"
          placeholder="Search anything ..."
          class="flex-1 px-3 py-2 text-black focus:outline-none"
      />
      <button class="px-4">
        <svg class="w-5 h-5 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 103.75 3.75a7.5 7.5 0 0012.9 12.9z"/>
        </svg>
      </button>
    </div>

    <div class="flex gap-8 font-semibold text-xs ">
      <div class="mr-[80px]">FREE SHIPPING OVER $199</div>
      <div class="mr-[60px]">30 DAYS MONEY BACK</div>
      <div>100% SECURE PAYMENT</div>
    </div>
  </div>
</template>

<script setup>
</script>

