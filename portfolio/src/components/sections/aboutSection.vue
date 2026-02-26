<template>
    <section class="min-h-screen flex flex-col justify-center items-start p-6 md:p-12 bg-white gap-6">
        <div class="reveal">
            <h3 class="text-indigo-600 uppercase tracking-widest text-sm mb-2">QUI SUIS-JE?</h3>
            <p>
                Je suis <strong>MIAKO Jean Yves Arnold</strong>. De base je suis économiste spécialisé
                sur les questions de pauvreté et d'inégalité.
            </p>
        </div>

        <div class="reveal">
            <span class="text-gradient font-bold text-2xl">Après...</span>
            <p>
                Pendant ma licence II, je me suis intéressé aux applications.
                J'ai commencé à bidouiller du HTML et du CSS. Mais j'ai
                vite laissé tomber.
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
  const observerOptions = {
    threshold: 0.15 // L'animation se déclenche quand 15% de l'élément est visible
  };

  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('reveal-visible');
      }
    });
  }, observerOptions);

  // On observe tous les éléments qui ont la classe .reveal
  document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
});
</script>

<style scoped>
.text-gradient {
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
    color: #4b5563; /* Gris légèrement plus doux */
    line-height: 1.6;
    font-size: 1.25rem;
    max-width: 800px;
}

/* CSS des animations */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s ease-out;
}

.reveal-visible {
  opacity: 1;
  transform: translateY(0);
}
</style>