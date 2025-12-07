<template>
  <section id="home" class="relative w-full bg-[#009FE3] py-12">

    <!-- CARROUSEL -->
    <div class="relative w-full max-w-4xl mx-auto h-80 overflow-hidden rounded-xl shadow-lg">
      <!-- Slides -->
      <div
        v-for="(image, index) in images"
        :key="index"
        class="absolute top-0 left-0 w-full h-full transition-opacity duration-700 ease-in-out"
        :class="current === index ? 'opacity-100' : 'opacity-0'"
      >
        <img
          :src="image"
          alt="Slide"
          class="w-full h-full object-cover"
        />
      </div>

      <!-- Boutons navigation -->
      <button
        @click="prev"
        class="absolute left-2 top-1/2 transform -translate-y-1/2 bg-[#F39200] text-white p-2 rounded-full shadow hover:bg-[#d37e00]"
      >
        ‹
      </button>
      <button
        @click="next"
        class="absolute right-2 top-1/2 transform -translate-y-1/2 bg-[#F39200] text-white p-2 rounded-full shadow hover:bg-[#d37e00]"
      >
        ›
      </button>

      <!-- Indicateurs -->
      <div class="absolute bottom-3 w-full flex justify-center space-x-2">
        <span
          v-for="(image, index) in images"
          :key="index"
          @click="current = index"
          class="w-3 h-3 rounded-full cursor-pointer"
          :class="current === index ? 'bg-[#F39200]' : 'bg-white'"
        ></span>
      </div>
    </div>

    <!-- CONTENU HERO -->
    <div class="mt-10 text-center text-white">
      <h2 class="text-4xl md:text-6xl font-bold">SMART TECH</h2>
      <p class="mt-4 text-lg md:text-xl font-light">
        Électricité – Infographie générale – Import & Export<br />
        Situé à la montée du lycée de Ndiendam.
      </p>
      <a
        href="#services"
        class="mt-6 inline-block bg-[#F39200] text-white px-8 py-3 rounded-xl shadow-lg text-lg font-semibold
        hover:bg-[#d37e00] transition duration-300"
      >
        Découvrir nos services
      </a>
    </div>

  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";

const images = [
  "/img/hero1.jpg",
  "/img/hero2.jpeg",
  "/img/hero3.jpg",
];

const current = ref(0);

function next() {
  current.value = (current.value + 1) % images.length;
}
function prev() {
  current.value = (current.value - 1 + images.length) % images.length;
}

onMounted(() => {
  setInterval(() => {
    next();
  }, 4000); // défilement auto toutes les 4s
});
</script>
