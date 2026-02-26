<template>
  <section class="min-h-screen flex flex-col justify-center items-start px-8 md:px-24 py-24 bg-white relative overflow-hidden">
    
    <!-- Atmospheric background -->
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_80%_60%_at_10%_60%,rgba(234,179,8,0.07),transparent)]"></div>
    <div class="absolute bottom-0 right-0 w-[600px] h-[600px] bg-[radial-gradient(circle,rgba(234,179,8,0.05),transparent_70%)]"></div>
    <!-- Subtle grid texture -->
    <div class="absolute inset-0 bg-[linear-gradient(rgba(0,0,0,0.025)_1px,transparent_1px),linear-gradient(90deg,rgba(0,0,0,0.025)_1px,transparent_1px)] bg-[size:80px_80px]"></div>

    <div class="max-w-4xl z-10 w-full">

      <!-- Header -->
      <div class="reveal mb-16">
        <p class="text-yellow-600/70 font-mono text-xs tracking-[0.35em] uppercase mb-6">
          — Qui suis-je ?
        </p>
        <h2 class="font-black text-5xl md:text-7xl text-zinc-900 leading-[0.95] tracking-tight">
          MIAKO
          <span class="text-yellow-500">Jean Yves</span>
          Arnold
        </h2>
        <p class="mt-8 text-zinc-500 text-lg border-l-2 border-yellow-400/60 pl-6 italic max-w-xl">
          Économiste de formation, développeur par passion.
        </p>
      </div>

      <!-- Timeline -->
      <div class="relative ml-2 md:ml-4 border-l border-zinc-200">
        
        <div class="reveal relative pl-8 md:pl-14 pb-14 group" style="transition-delay: 0.15s">
          <div class="absolute -left-[5px] top-1.5 w-2.5 h-2.5 bg-yellow-400 rounded-full ring-4 ring-white group-hover:scale-150 transition-transform duration-300"></div>
          <span class="font-black text-3xl md:text-4xl text-zinc-900 tracking-tight block mb-3 group-hover:text-yellow-500 transition-colors duration-300">
            L'Origine
          </span>
          <p class="text-zinc-500 text-base leading-relaxed max-w-lg">
            Spécialisé sur les questions de <em class="text-zinc-800 not-italic font-medium">pauvreté et d'inégalité</em>, j'ai appris à analyser les structures complexes.
          </p>
        </div>

        <div class="reveal relative pl-8 md:pl-14 pb-14 group" style="transition-delay: 0.3s">
          <div class="absolute -left-[5px] top-1.5 w-2.5 h-2.5 bg-zinc-300 rounded-full ring-4 ring-white group-hover:bg-yellow-400 group-hover:scale-150 transition-all duration-300"></div>
          <span class="font-black text-3xl md:text-4xl text-zinc-900 tracking-tight block mb-3 group-hover:text-yellow-500 transition-colors duration-300">
            L'Étincelle
          </span>
          <p class="text-zinc-500 text-base leading-relaxed max-w-lg">
            En Licence II, la curiosité m'a poussé vers le web. Les débuts en HTML/CSS étaient timides, presque une fausse note avant le grand saut.
          </p>
        </div>

        <div class="reveal relative pl-8 md:pl-14 group" style="transition-delay: 0.45s">
          <div class="absolute -left-[5px] top-1.5 w-2.5 h-2.5 bg-yellow-400 rounded-full ring-4 ring-white group-hover:scale-150 transition-transform duration-300"></div>
          <span class="font-black text-3xl md:text-4xl text-zinc-900 tracking-tight block mb-3 group-hover:text-yellow-500 transition-colors duration-300">
            La Révélation
          </span>
          <p class="text-zinc-500 text-base leading-relaxed max-w-lg">
            C'est grâce à <em class="text-zinc-800 not-italic font-medium">STATA</em> en Licence III que la logique du code a pris tout son sens. Aujourd'hui, je construis des solutions <em class="text-zinc-800 not-italic font-medium">Full Stack</em> avec la rigueur de l'économiste.
          </p>
        </div>
      </div>

      <div class="reveal mt-16 ml-8 md:ml-14" style="transition-delay: 0.6s">
        <moreButton />
      </div>
    </div>
  </section>
</template>

<style scoped>
.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.8s cubic-bezier(0.17, 0.55, 0.55, 1),
              transform 0.8s cubic-bezier(0.17, 0.55, 0.55, 1);
}

.reveal-visible {
  opacity: 1;
  transform: translateY(0);
}
</style>