<template>
  <div class="flex min-h-screen items-center justify-center bg-gray-50 ">
    <div class="flex bg-white rounded-2xl shadow-lg overflow-hidden gap-[200px] px-[160px] ">
      <div class="w-1/2 flex items-center justify-center bg-white-100">
        <div class="p-8">
          <img :src="logo" alt="logo" class="w-[400px]">
        </div>
      </div>
      <div class="w-1/2 p-8">
        <h2 class="text-2xl font-bold text-green-600 mb-2">Welcome Back</h2>
        <p class="text-gray-500 mb-6 uppercase tracking-wide text-sm">Login to continue</p>

        <form>
          <div class="mb-4">
            <label class="block text-gray-700 mb-1">Email Address</label>
            <input
                type="email"
                placeholder="Example@gmail.com"
                class="w-full px-4 py-2 border rounded-md focus:outline-none focus:ring-2 focus:ring-green-500"
            />
          </div>
          <div class="mb-4">
            <label class="block text-gray-700 mb-1">Password</label>
            <div class="relative">
              <input
                  type="password"
                  placeholder="••••••"
                  class="w-full px-4 py-2 border rounded-md focus:outline-none focus:ring-2 focus:ring-green-500"
              />
              <span class="absolute right-3 top-2 cursor-pointer text-gray-400">
              </span>
            </div>
            <a href="#" class="text-sm text-gray-400 hover:underline mt-1 block">Forgot Password?</a>
          </div>
          <button
              class="w-[110px] bg-green-500 hover:bg-green-600 text-white py-2 rounded-md transition duration-300">
            LOGIN
          </button>
        </form>
        <p class=" mt-4 text-sm text-gray-500">
          New user?
          <a href="#" class="text-green-500 font-semibold hover:underline">Sign Up</a>
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>

import logo from "../assets/card.png";
</script>


