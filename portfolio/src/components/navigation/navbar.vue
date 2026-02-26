<template>
  <nav class="w-full p-4 flex justify-between items-center bg-white shadow-sm fixed top-0 z-50">
    <div class="logo flex-shrink-0">
      <h3 class="font-bold text-xl tracking-tighter text-indigo-700">
        MIAKO <span class="text-gray-900 font-medium">Jean Yves Arnold</span>
      </h3>
    </div>

    <div class="items hidden md:flex space-x-8 items-center">
      <a v-for="link in links" :key="link.text" :href="link.url" 
         class="text-gray-600 hover:text-indigo-600 font-medium transition-colors">
        {{ link.text }}
      </a>
    </div>

    <div class="btn flex items-center gap-4">
      <a href="#contact" class="hidden sm:block bg-indigo-600 text-white px-5 py-2 rounded-full text-sm font-bold hover:bg-indigo-700 transition">
        Contactez-moi
      </a>

      <button @click="isMenuOpen = !isMenuOpen" class="md:hidden text-gray-700 transition-transform duration-300" :class="{'rotate-90': isMenuOpen}">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path v-if="!isMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
          <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <Transition name="slide-fade">
      <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-white border-t p-4 flex flex-col gap-4 md:hidden shadow-lg">
        <a v-for="link in links" :key="link.text" :href="link.url" @click="isMenuOpen = false"
           class="text-gray-700 font-medium py-2 hover:pl-2 transition-all duration-200">
          {{ link.text }}
        </a>
        <button class="w-full bg-indigo-600 text-white py-3 rounded-lg font-bold">
          Contactez-moi
        </button>
      </div>
    </Transition>
  </nav>
</template>

<script setup>
import { ref } from 'vue';

const isMenuOpen = ref(false);
const links = [
  { text: 'Accueil', url: '#' },
  { text: 'Projets', url: '#projects' },
  { text: 'Compétences', url: '#skills' },
  { text: 'Blog', url: '#blog' },
];
</script>

<style scoped>
/* Animation Slide + Fade */
.slide-fade-enter-active {
  transition: all 0.3s ease-out;
}

.slide-fade-leave-active {
  transition: all 0.2s cubic-bezier(1, 0.5, 0.8, 1);
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateY(-20px);
  opacity: 0;
}
</style>