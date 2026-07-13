<template>
  <section class="max-w-6xl mx-auto px-6 py-8 grid md:grid-cols-2 gap-10 items-center">
    <div class="flex justify-center">
      <div class="relative">
        <img
          src="../assets/image/cik.jpg"
          alt="Foto profil"
          class="w-80 h-80 object-cover rounded-full border-4 border-white shadow-xl"
        />
        <span class="absolute bottom-2 left-1/2 -translate-x-1/2 flex items-center gap-2 bg-white text-ink text-xs font-medium px-3 py-1.5 rounded-full shadow">
          <span class="w-2 h-2 bg-green-500 rounded-full"></span>
          Available for work
        </span>
      </div>
    </div>

    <div>
      <p class="text-lg mb-2 flex items-center gap-2">Halo, saya</p>
      <h1 class="text-5xl font-extrabold mb-2">Coklarr</h1>
      <p class="text-yellow-500 font-semibold mb-4">Frontend Buduh</p>

      <p class="text-gray-600 leading-relaxed mb-4">
        Saya adalah saya dan saya saya disini saya saya dan saya menggunakan diri saya 
        ya dan saya disini menggunakan saya dan saya saya juga disini saya ga oke saya
        saya saya dan siap disini saya sedang melalukan pembelajaran materi vue.js
        dan tailwind.
      </p>

      <p class="flex items-center gap-2 text-sm text-gray-700 mb-6">
        <span class="w-2 h-2 bg-yellow-400 rounded-full"></span>
        Lagi belajar Vue.js & Tailwind CSS
      </p>
    </div>
  </section>
</template>

<script setup>
import { Icon } from '@iconify/vue'
</script>