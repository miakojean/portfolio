<template>
  <section class="min-h-screen flex flex-col justify-center items-start px-8 md:px-24 py-24 bg-white relative overflow-hidden">

    <!-- Background texture subtile -->
    <div class="absolute inset-0 bg-[linear-gradient(rgba(0,0,0,0.018)_1px,transparent_1px),linear-gradient(90deg,rgba(0,0,0,0.018)_1px,transparent_1px)] bg-[size:80px_80px] pointer-events-none"></div>
    <div class="absolute top-0 left-0 w-[500px] h-[500px] bg-[radial-gradient(circle,rgba(234,179,8,0.05),transparent_70%)] pointer-events-none"></div>

    <div class="max-w-5xl z-10 w-full gap-4">

      <!-- Label section -->
      <div class="reveal mb-16">
        <p class="text-yellow-600/70 font-mono text-xs tracking-[0.35em] uppercase mb-6">— Ma stack</p>
        <h2 class="font-black text-5xl md:text-6xl text-zinc-900 leading-[0.95] tracking-tight max-w-xl">
          Les outils<br/>
          <span class="text-yellow-500">qui me définissent.</span>
        </h2>
      </div>

      <!-- Stack cards — layout asymétrique -->
      <div class="reveal grid grid-cols-1 md:grid-cols-2 gap-6 mb-20" style="transition-delay: 0.15s">

        <!-- Vue.js card -->
        <div class="stack-card group relative border border-zinc-100 rounded-2xl p-8 hover:border-yellow-300 transition-all duration-500 hover:shadow-[0_8px_40px_rgba(234,179,8,0.1)] overflow-hidden">
          <div class="absolute inset-0 bg-gradient-to-br from-yellow-50/0 to-yellow-50/0 group-hover:from-yellow-50/60 group-hover:to-transparent transition-all duration-500 rounded-2xl"></div>
          <div class="relative z-10">
            <div class="flex items-start justify-between mb-6">
              <span class="tech-badge">Frontend</span>
              <span class="text-zinc-200 font-black text-6xl leading-none select-none group-hover:text-yellow-100 transition-colors duration-500">01</span>
            </div>
            <h3 class="font-black text-3xl text-zinc-900 mb-3 group-hover:text-yellow-500 transition-colors duration-300">Vue.js</h3>
            <p class="text-zinc-500 text-sm leading-relaxed">
              Framework JavaScript pour construire des interfaces réactives de façon organisée et sereine. Mon outil de prédilection côté front.
            </p>
            <div class="mt-6 flex items-center gap-2 text-yellow-500 text-xs font-mono tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity duration-300">
              <span class="inline-block w-8 h-px bg-yellow-400"></span>
              Maîtrisé
            </div>
          </div>
        </div>

        <!-- Django card -->
        <div class="stack-card group relative border border-zinc-100 rounded-2xl p-8 md:mt-12 hover:border-yellow-300 transition-all duration-500 hover:shadow-[0_8px_40px_rgba(234,179,8,0.1)] overflow-hidden">
          <div class="absolute inset-0 bg-gradient-to-br from-yellow-50/0 to-yellow-50/0 group-hover:from-yellow-50/60 group-hover:to-transparent transition-all duration-500 rounded-2xl"></div>
          <div class="relative z-10">
            <div class="flex items-start justify-between mb-6">
              <span class="tech-badge">Backend</span>
              <span class="text-zinc-200 font-black text-6xl leading-none select-none group-hover:text-yellow-100 transition-colors duration-500">02</span>
            </div>
            <h3 class="font-black text-3xl text-zinc-900 mb-3 group-hover:text-yellow-500 transition-colors duration-300">Django</h3>
            <p class="text-zinc-500 text-sm leading-relaxed">
              Framework Python basé sur l'architecture MVT. Robuste, structuré, pensé pour aller vite sans sacrifier la rigueur.
            </p>
            <div class="mt-6 flex items-center gap-2 text-yellow-500 text-xs font-mono tracking-widest uppercase opacity-0 group-hover:opacity-100 transition-opacity duration-300">
              <span class="inline-block w-8 h-px bg-yellow-400"></span>
              Maîtrisé
            </div>
          </div>
        </div>
      </div>

      <!-- CTA -->
      <div class="reveal" style="transition-delay: 0.6s">
        <moreButton />
      </div>

    </div>
  </section>
</template>

<script setup>
import { onMounted } from 'vue';
import moreButton from '../buttons/moreButton.vue';

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => entries.forEach(e => e.isIntersecting && e.target.classList.add('reveal-visible')),
    { threshold: 0.15 }
  );
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
});
</script>

<style scoped>
.reveal {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity 0.8s cubic-bezier(0.17, 0.55, 0.55, 1),
              transform 0.8s cubic-bezier(0.17, 0.55, 0.55, 1);
}

.reveal-visible {
  opacity: 1;
  transform: translateY(0);
}

.tech-badge {
  display: inline-block;
  font-size: 0.65rem;
  font-family: monospace;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #a16207;
  background: #fef9c3;
  border: 1px solid #fde047;
  padding: 3px 10px;
  border-radius: 999px;
}

.stack-card {
  background: #fafafa;
}
</style>