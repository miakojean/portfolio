<template>
  <section class="min-h-screen flex flex-col justify-center items-start px-8 md:px-24 py-24 bg-white relative overflow-hidden">

    <!-- Background subtil cohérent avec les autres sections -->
    <div class="absolute inset-0 bg-[linear-gradient(rgba(0,0,0,0.018)_1px,transparent_1px),linear-gradient(90deg,rgba(0,0,0,0.018)_1px,transparent_1px)] bg-[size:80px_80px] pointer-events-none"></div>
    <div class="absolute top-0 right-0 w-[700px] h-[700px] bg-[radial-gradient(circle,rgba(234,179,8,0.06),transparent_70%)] pointer-events-none"></div>

    <div class="relative z-10 max-w-5xl w-full">

      <!-- Label intro -->
      <p class="hero-label font-mono text-xs tracking-[0.35em] uppercase text-yellow-600/70 mb-10">
        — Portfolio / Côte d'Ivoire
      </p>

      <!-- Headline principale -->
      <h1 class="font-black leading-[0.92] tracking-tight text-zinc-900 mb-10" style="font-size: clamp(3rem, 9vw, 6.5rem)">
        Le dev<br/>
        <span class="relative inline-block">
          <span class="relative z-10 text-yellow-500">le plus</span>
        </span><br/>
        <span class="text-zinc-900">atypique</span>
        <span class="text-zinc-200">.</span>
      </h1>

      <!-- Sous-titre -->
      <div class="flex items-center gap-5 mb-14 hero-sub">
        <span class="inline-block w-12 h-px bg-yellow-400"></span>
        <p class="text-zinc-500 text-lg italic font-light tracking-wide">
          Scrolle — je te dis pourquoi.
        </p>
      </div>

      <!-- CTA + stat décorative -->
      <div class="flex items-end gap-12 flex-wrap hero-cta">
        <moreButton />
        <div class="flex flex-col">
          <span class="font-black text-5xl text-zinc-900 leading-none">2+</span>
          <span class="text-zinc-400 text-xs font-mono tracking-widest uppercase mt-1">ans d'expérience</span>
        </div>
        <div class="flex flex-col">
          <span class="font-black text-5xl text-zinc-900 leading-none">Full</span>
          <span class="text-zinc-400 text-xs font-mono tracking-widest uppercase mt-1">Stack dev</span>
        </div>
      </div>

    </div>

    <!-- Élément décoratif bas de page -->
    <div class="absolute bottom-10 right-10 md:right-24 flex flex-col items-center gap-3 opacity-30">
      <span class="font-mono text-[10px] tracking-[0.3em] uppercase text-zinc-400 rotate-90 origin-center translate-y-6">Scroll</span>
      <div class="w-px h-16 bg-gradient-to-b from-zinc-300 to-transparent"></div>
    </div>

  </section>
</template>

<script setup>
import { onMounted } from 'vue';
import moreButton from '../buttons/moreButton.vue';

onMounted(() => {
  // Staggered entrance
  const els = [
    document.querySelector('.hero-label'),
    document.querySelector('h1'),
    document.querySelector('.hero-sub'),
    document.querySelector('.hero-cta'),
  ];

  els.forEach((el, i) => {
    if (!el) return;
    el.style.opacity = '0';
    el.style.transform = 'translateY(28px)';
    el.style.transition = `opacity 0.9s cubic-bezier(0.17,0.55,0.55,1) ${i * 0.15}s, transform 0.9s cubic-bezier(0.17,0.55,0.55,1) ${i * 0.15}s`;
    requestAnimationFrame(() => requestAnimationFrame(() => {
      el.style.opacity = '1';
      el.style.transform = 'translateY(0)';
    }));
  });
});
</script>

<style scoped>
/* Curseur personnalisé sur le titre */
h1 {
  cursor: default;
}

/* Underline animé sur "le plus" au hover */
h1:hover .text-yellow-500 {
  text-decoration-line: underline;
  text-decoration-color: #facc15;
  text-underline-offset: 6px;
  text-decoration-thickness: 3px;
}
</style>