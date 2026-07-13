<script setup>
import { Icon } from '@iconify/vue'

const sosial = [
  { nama: "GitHub", icon: "logos:github-icon", link: "https://github.com/arywiguna2" },
  { nama: "Instagram", icon: "logos:instagram-icon", link: "https://instagram.com/coklarr" },
]
</script>

<template>
  <footer id="social" class="border-t-2 border-ink mt-10">
    <div class="max-w-6xl mx-auto px-6 py-8 flex flex-col md:flex-row items-center justify-between gap-4">
      
      <p class="text-sm text-gray-600">
        © 2026 Coklarr. Dibuat dengan Vue & Tailwind.
      </p>

      <div class="flex items-center gap-4">
        <a
          v-for="item in sosial"
          :key="item.nama"
          :href="item.link"
          target="_blank"
          class="flex items-center gap-2 border border-ink rounded-full px-4 py-2 text-sm font-medium hover:bg-yellow-50 hover:border-yellow transition"
        >
          <Icon :icon="item.icon" class="text-lg" />
          {{ item.nama }}
        </a>
      </div>

    </div>
  </footer>
</template>