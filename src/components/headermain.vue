<template>
  <div class="flex items-center justify-between py-4 px-4">
    <img :src="logo" alt="logo" class="w-[100px]">

    <div class="flex items-center w-[40%] gap-4">
      <select class="px-2 py-1 font-bold">
        <option>HOMES</option>
      </select>
      <select class="px-2 py-1 font-bold">
        <option>PAGES</option>
      </select>
      <select class="px-2 py-1 font-bold">
        <option>PRODUCTS</option>
      </select>
      <p class="font-bold">
        CONTACT
      </p>
    </div>

    <div class="space-x-6 text-sm flex">
      <div class="text-gray-700">
        <div class="flex">
          <img :src="logos" alt="logo" class="w-[160px] mr-6">
          <div>
            WELCOME
            <div class="font-bold">LOG IN / REGISTER</div>
          </div>
        </div>
      </div>
      <div class="text-gray-700 flex">
        <img :src="Logo" alt="logo" class="w-[60px] mr-6">
        <div>CART <div class="font-medium">$1,689.00</div></div>

      </div>
    </div>
  </div>
</template>

<script setup>
import logo from '../assets/logo.png'
import logos from '../assets/icons.png'
import Logo from '../assets/icon.png'
</script>




