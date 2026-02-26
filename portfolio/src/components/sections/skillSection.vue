<template>
    <section class="min-h-screen flex flex-col justify-center items-start p-6 md:p-12 bg-white gap-6">
        <div class="reveal">
            <h3 class="text-indigo-600 uppercase tracking-widest text-sm mb-2">Ma stack</h3>
            <p class="mb-4">
                Je suis de base spécialisé sur :
            </p>
            <ul>
                <li class="stack-item">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6 text-indigo-500">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" />
                    </svg>
                    <span>Vue.js</span>
                </li>
                <li class="stack-item">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6 text-indigo-500">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" />
                    </svg>
                    <span>Django</span>
                </li>
            </ul>
        </div>

        <div class="reveal">
            <span class="text-gradient font-bold text-2xl text-gradient-style">Vue.js</span>
            <p>
                Vue.js est un framework javascript qu i permet de construire des applications
                coté front de façon très sereine et surtout de façon organisée.
            </p>
        </div>

        <div class="reveal">
            <span class="text-gradient font-bold text-2xl text-gradient-style">
                Django
            </span>
            <p>
                Django est un framework python qui se base sur l'architecture MVT
                (Model Vue Template).
            </p>
        </div>

        <div class="reveal">
            <h3>Licence III</h3>
            <p>
                L'année où l'amour du code est né. On a fait <strong>STATA</strong> en classe.
                J'ai très vite accroché et recommencé à me former sur du code
                jusqu'aujourd'hui où je suis développeur web full stack.
            </p>
        </div>
        
        <moreButton class="reveal" />
    </section>
</template>

<script setup>
import { onMounted } from 'vue';
import moreButton from '../buttons/moreButton.vue';

onMounted(() => {
  const observerOptions = { threshold: 0.15 };
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('reveal-visible');
      }
    });
  }, observerOptions);

  document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
});
</script>

<style scoped>
/* Dégradé réutilisable */
.text-gradient-style {
  background: linear-gradient(to right, #2563eb, #7c3aed);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  display: inline-block;
}

h3 {
    font-size: 1.5rem;
    font-weight: 600;
}

p {
    color: #4b5563;
    line-height: 1.6;
    font-size: 1.25rem;
    max-width: 800px;
}

/* Animations au Scroll */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.reveal-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Style de la liste avec flèches */
ul {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
    padding-top: 1rem;
}

.stack-item {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 1.4rem;
    color: #374151;
    font-weight: 500;
    transition: transform 0.3s ease;
}

/* Petit effet interactif au survol */
.stack-item:hover {
    transform: translateX(10px);
    color: #4f46e5;
}

/* Optionnel : animation de la flèche au survol */
.stack-item:hover svg {
    animation: bounceRight 0.6s infinite alternate;
}

@keyframes bounceRight {
    from { transform: translateX(0); }
    to { transform: translateX(5px); }
}
</style>