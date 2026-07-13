<script setup>
import { Icon } from '@iconify/vue'

const projects = [
  {
    id: 1,
    title: 'Spesifikasi Motor (ModifZone)',
    desc: 'Website inspirasi dan referensi otomotif, khususnya motor modifikasi dari berbagai aliran dan gaya di Indonesia.',
    tech: ['HTML', 'CSS', 'JavaScript'],
    icon: 'line-md:document-list',
    category: 'Website',
    link: "https://github.com/arywiguna2/spesifikasi-motor" ,
    featured: true
  },
  {
    id: 2,
    title: 'Barbershop Web',
    desc: 'Aplikasi landing page dan manajemen reservasi salon rambut / barbershop modern dengan database dan admin panel.',
    tech: ['Laravel', 'Blade', 'CSS'],
    icon: 'lucide:scissors',
    category: 'Web App',
    link:"https://github.com/arywiguna2/barbershop",
    featured: true
  },
  {
    id: 3,
    title: 'Karangasem Tourism',
    desc: 'Portal informasi destinasi wisata, kebudayaan, dan profil daerah Karangasem Bali yang interaktif.',
    tech: ['HTML', 'CSS', 'JavaScript'],
    icon: 'line-md:map-marker',
    category: 'Website',
    link:"https://github.com/arywiguna2/karangasem",
    featured: true
  }
]
</script>

<template>
  <section class="relative pt-6 md:pt-10 pb-20 overflow-hidden" id="project">
    <div class="relative z-10 max-w-6xl mx-auto px-6">

      <!-- bagian judul project -->
      <div class="mb-10 text-center md:text-left flex flex-col md:flex-row md:items-end justify-between gap-4">
        <h2 class="text-4xl md:text-5xl font-bold text-black">
          My
          <span class="text-yellow">Project</span>
        </h2>
        <p class="text-gray-600 max-w-md text-sm md:text-base">
          Daftar project personal terbaik saya.
        </p>
      </div>

      <!-- daftar kartu project -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <a
          v-for="project in projects"
          :href="project.link"
          :key="project.id"
          class="group relative flex flex-col justify-between border-2 border-ink rounded-2xl p-6 bg-white shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]"
        >
          <div>
            <!-- bagian atas kartu -->
            <div class="flex items-center justify-between mb-4">
              <span class="p-2 border-2 border-ink bg-cream rounded-xl text-ink">
                <Icon :icon="project.icon" class="text-xl" />
              </span>
              <span 
                v-if="project.featured" 
                class="px-2.5 py-0.5 text-xs font-bold bg-pink border-2 border-ink rounded-full text-ink shadow-[1px_1px_0px_0px_rgba(26,26,26,1)]"
              >
                Featured
              </span>
            </div>

            <!-- judul dan deskripsi -->
            <h3 class="text-xl font-bold text-ink mb-2 group-hover:text-yellow-600 transition-colors">
              {{ project.title }}
            </h3>
            <p class="text-sm text-gray-600 leading-relaxed mb-6">
              {{ project.desc }}
            </p>
          </div>

          <!-- bagian bawah kartu -->
          <div>
            <!-- label teknologi -->
            <div class="flex flex-wrap gap-1.5 mb-6">
              <span
                v-for="tech in project.tech"
                :key="tech"
                class="px-2 py-0.5 text-xs font-semibold rounded-md border border-ink bg-gray-50 text-ink"
              >
                {{ tech }}
              </span>
            </div>

            <div class="flex items-center pt-4 border-t border-gray-100">
              <!-- kategori project -->
              <div class="flex items-center gap-1.5 text-xs font-semibold text-gray-600">
                <Icon icon="line-md:hash" class="text-sm text-ink" />
                <span>{{ project.category }}</span>
              </div>
            </div>
          </div>
        </a>
      </div>

    </div>
  </section>
</template>
