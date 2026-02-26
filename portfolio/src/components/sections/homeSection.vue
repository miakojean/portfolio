<template>
  <section class="min-h-screen flex flex-col justify-center items-start p-6 md:p-12 bg-white">
    
    <h1 class="font-black leading-tight tracking-tight">
      Bienvenu sur le portfolio du 
      <span class="text-gradient">dev le plus atypique</span> de 
      Côte d'Ivoire.
    </h1>

    <h3 class="mt-6 text-gray-600 font-semibold italic">
      Scrolle je te dis pourquoi !!!
    </h3>
    <moreButton/>
  </section>
</template>

<script>
import moreButton from '../buttons/moreButton.vue';

export default{
    components:{
        moreButton
    }
}

</script>

<style scoped>
/* Le dégradé Bleu-Violet */
.text-gradient {
  background: linear-gradient(to right, #2563eb, #7c3aed); /* Blue-600 vers Violet-600 */
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  display: inline-block; /* Assure que le dégradé se calcule bien sur le texte */
}

h1 {
  font-size: clamp(2.5rem, 8vw, 4.5rem); /* Taille adaptative : min 2.5rem, max 4.5rem */
  max-width: 900px;
}

h3 {
  font-size: 1.8rem;
}
</style>