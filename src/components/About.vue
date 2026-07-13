<script setup>
import { Icon } from '@iconify/vue'

const profil = {
  nama: "Aryyy",
  umur: 17,
  jurusan: "Web Developer",
  tentang: "saya sedang belajar vue",
  img: "../assets/image/cik.jpg"
}

const skills = [
  { nama: "Html", icon: "logos:html-5" },
  { nama: "CSS", icon: "logos:css-3" },
  { nama: "Vue", icon: "logos:vue" },
  { nama: "Tailwind", icon: "logos:tailwindcss-icon" },
  { nama: "Figma", icon: "logos:figma" },
]

const sosial = [
  { nama: "GitHub", icon: "logos:github-icon", link: "https://github.com/arywiguna2" },
  { nama: "Instagram", icon: "logos:instagram-icon", link: "https://instagram.com/coklarr" },
]
</script>

<template>
  <!-- bagian tentang saya -->
  <section id="about" class="relative pt-10 md:pt-14 pb-6 overflow-hidden">
    <div class="relative z-10 max-w-6xl mx-auto px-6">
      <div class="border-2 border-ink rounded-2xl p-6 md:p-8 bg-white shadow-[4px_4px_0px_0px_rgba(26,26,26,1)]">
        <h2 class="text-3xl md:text-4xl font-bold text-black mb-4">
          Tentang <span class="text-yellow">Saya</span>
        </h2>
        <p class="text-gray-700 leading-relaxed text-sm md:text-base mb-4">
          Halo, perkenalkan nama saya <strong>{{ profil.nama }}</strong>. Saya adalah seorang <strong>{{ profil.jurusan }}</strong> berusia {{ profil.umur }} tahun. Saat ini saya sedang aktif mendalami dan mempelajari framework Vue.js serta Tailwind CSS untuk membangun antarmuka website yang modern, responsif, dan interaktif.
        </p>
        <p class="text-gray-700 leading-relaxed text-sm md:text-base">
          Fokus utama saya adalah mengembangkan coding logic dan layouting web yang bersih, rapi, serta berorientasi pada pengalaman pengguna yang baik. Saya selalu antusias untuk terus belajar hal baru dan mengasah keterampilan programming saya lewat berbagai proyek latihan.
        </p>
      </div>
    </div>
  </section>

  <!-- bagian skill saya -->
  <section id="skills" class="relative pt-6 md:pt-10 pb-10 overflow-hidden">
    <div class="relative z-10 max-w-6xl mx-auto px-6">
      
      <!-- judul skill -->
      <div class="mb-10 text-center md:text-left flex flex-col md:flex-row md:items-end justify-between gap-4">
        <h2 class="text-4xl md:text-5xl font-bold text-black">
          My
          <span class="text-yellow">Skills</span>
        </h2>
        <p class="text-gray-600 max-w-md text-sm md:text-base">
          Teknologi dan tools yang biasa saya gunakan untuk mengembangkan website.
        </p>
      </div>

      <!-- daftar kartu skill -->
      <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-6">
        <div
          v-for="skill in skills"
          :key="skill.nama"
          class="group relative flex flex-col items-center justify-center gap-4 border-2 border-ink rounded-2xl p-6 bg-white shadow-[4px_4px_0px_0px_rgba(26,26,26,1)] cursor-pointer"
        >
          <!-- ikon skill -->
          <span class="p-3.5 border-2 border-ink bg-cream rounded-xl text-ink">
            <Icon :icon="skill.icon" class="text-3xl md:text-4xl" />
          </span>
          <span class="text-sm md:text-base font-bold text-ink">{{ skill.nama }}</span>
        </div>
      </div>

    </div>
  </section>
</template>