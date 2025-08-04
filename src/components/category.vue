<template>
  <div class="grid grid-cols-3 gap-4">
    <div class="col-span-2 space-y-4">
      <!-- 1-chi card -->
      <div class="p-4 border rounded-xl shadow bg-white flex gap-4">
        <img src="../assets/android.png" class="w-40 h-40 object-contain" />
        <div class="flex-1 flex flex-col justify-between">
          <p class="text-gray-400 ml-[100px]">({{ products[0].quantity }})</p>
          <h3 class="font-bold text-lg">SROK Smart Phone 128GB, Oled Retina</h3>
          <p class="text-red-600 text-xl font-semibold">
            ${{ (products[0].price * products[0].count).toFixed(2) }}
          </p>
          <div class="flex items-center gap-2 mt-2">
            <button @click="changeCount(0, 'minus')" class="border px-3 py-1">-</button>
            <p>{{ products[0].count }}</p>
            <button @click="changeCount(0, 'plus')" class="border px-3 py-1">+</button>
          </div>
          <button class="mt-4 border-xl bg-green-100 h-8 w-[200px] rounded text-green-500 font-medium">FREE SHIPPING</button>
          <p class="text-black-800 mt-4">In stock</p>
        </div>
      </div>

      <!-- 2-chi card -->
      <div class="p-4 border rounded-xl shadow bg-white flex gap-4">
        <img src="../assets/ipad.png" class="w-40 h-40 object-contain" />
        <div class="flex-1 flex flex-col justify-between">
          <p class="text-gray-400 ml-[100px]">({{ products[1].quantity }})</p>
          <h3 class="font-bold text-lg">aPod Pro Tablet 2023 LTE + Wifi, GPS Cellular 12.9 Inch, 512GB</h3>
          <p class="text-red-600 text-xl font-semibold">
            ${{ (products[1].price * products[1].count).toFixed(2) }}
          </p>
          <div class="flex items-center gap-2 mt-2">
            <button @click="changeCount(1, 'minus')" class="border px-3 py-1">-</button>
            <p>{{ products[1].count }}</p>
            <button @click="changeCount(1, 'plus')" class="border px-3 py-1">+</button>
          </div>
          <button class="mt-4 border-xl bg-gray-100 h-8 w-[200px] rounded text-black-800 font-medium">$2.98 SHIPPING</button>
          <p class="text-black-800 mt-4">In stock</p>
        </div>
      </div>

      <!-- 3-chi card -->
      <div class="p-4 border rounded-xl shadow bg-white flex gap-4">
        <img src="../assets/link.png" class="w-40 h-40 object-contain" />
        <div class="flex-1 flex flex-col justify-between">
          <p class="text-gray-400 ml-[100px]">({{ products[2].quantity }})</p>
          <h3 class="font-bold text-lg">Samsung Galaxy X6 Ultra LTE 4G/128 Gb, Black Smartphone</h3>
          <p class="text-red-600 text-xl font-semibold">
            ${{ (products[2].price * products[2].count).toFixed(2) }}
          </p>
          <div class="flex items-center gap-2 mt-2">
            <button @click="changeCount(2, 'minus')" class="border px-3 py-1">-</button>
            <p>{{ products[2].count }}</p>
            <button @click="changeCount(2, 'plus')" class="border px-3 py-1">+</button>
          </div>
          <button class="mt-4 border-xl bg-green-100 h-8 w-[200px] rounded text-green-500 font-medium">FREE SHIPPING</button>
          <p class="text-black-800 mt-4">In stock</p>
        </div>
      </div>
    </div>

    <div class="p-4 border rounded-xl shadow bg-white h-fit">
      <h2 class="text-lg font-bold mb-4">Order Summary</h2>
      <div class="flex justify-between mb-4">
        <p class="mt-8">Sub Total:</p>
        <p class="mt-8">$1,000.00</p>
      </div>
      <div class="flex justify-between mb-4 border-t">
        <p class="mt-8">Shipping estimate:</p>
        <p class="mt-8">$600.00</p>
      </div>
      <div class="flex justify-between mb-4 border-t">
        <p class="mt-8">Tax estimate:</p>
        <p class="mt-8">$137.00</p>
      </div>
      <div class="flex justify-between font-bold text-lg border-t pt-2 mb-4">
        <p class="mt-8">ORDER TOTAL:</p>
        <p class="mt-8">${{ total.toFixed(2) }}</p>
      </div>
      <button class="bg-green-500 hover:bg-green-600 text-white font-medium px-4 py-3 w-[150px] rounded ml-[140px]">
        CHECKOUT
      </button>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue'

let products = reactive([
  { price: 579, count: 0, quantity: 0 },
  { price: 979, count: 1, quantity: 1 },
  { price: 659, count: 1, quantity: 1 }
])

let changeCount = (index, action) => {
  if (action === 'plus') {
    if (index === 0 && products[0].count >= 100) return
    products[index].count++
    products[index].quantity++
  } else if (action === 'minus') {
    if (products[index].count > 0) {
      products[index].count--
      if (products[index].quantity > 0) {
        products[index].quantity--
      }
    }
  }
}

let total = computed(() =>
    products.reduce((sum, p) => sum + p.price * p.count, 0)
)
</script>
