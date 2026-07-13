<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
</script>

<template>
  <nav class="relative flex items-center justify-between border-2 border-ink rounded-full bg-cream m-4 px-6 py-3 max-w-6xl mx-auto">


    <div class="font-bold text-lg text-ink">
      coklarr
    </div>



    <ul class="hidden md:flex items-center gap-8 font-medium text-ink">
      <li>
        <a href="#about" class="hover:text-yellow-500 transition">
          About
        </a>
      </li>

      <li>
        <a href="#project" class="hover:text-yellow-500 transition">
          Projects
        </a>
      </li>

      <li>
        <a href="#skills" class="hover:text-yellow-500 transition">
          Skills
        </a>
      </li>

      <li>
        <a href="#social" class="hover:text-yellow-500 transition">
          Social
        </a>
      </li>
    </ul>


    <button class="md:hidden flex items-center justify-center w-10 h-10" @click="isMenuOpen = !isMenuOpen">
     <div class="relative w-6 h-6 flex flex-col justify-between py-0.5">
  <span class="w-6 h-0.5 bg-stone-600"></span>
  <span class="w-6 h-0.5 bg-stone-600"></span>
  <span class="w-6 h-0.5 bg-stone-600"></span>
</div>
    </button>

    <!--android-->
    <div v-if="isMenuOpen"
      class="absolute top-20 left-0 right-0 mx-4 bg-cream border-2 border-ink rounded-2xl overflow-hidden md:hidden z-50">
      <a href="#about" class="block px-4 py-3 border-b border-ink" @click="isMenuOpen = false">
        About
      </a>

      <a href="#project" class="block px-4 py-3 border-b border-ink" @click="isMenuOpen = false">
        Projects
      </a>

      <a href="#skills" class="block px-4 py-3 border-b border-ink" @click="isMenuOpen = false">
        Skills
      </a>

      <a href="#social" class="block px-4 py-3" @click="isMenuOpen = false">
        Social
      </a>
    </div>

  </nav>
</template>