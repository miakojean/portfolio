<template>
    <div class="main">
        <navbar/>
        <homeSection/>
        <aboutSection/>
        <skillSection/>
    </div>
</template>

<script>
import navbar from '@/components/navigation/navbar.vue';
import homeSection from '@/components/sections/homeSection.vue';
import aboutSection from '@/components/sections/aboutSection.vue';
import skillSection from '@/components/sections/skillSection.vue';
export default{
    components:{
        navbar,
        homeSection,
        aboutSection,
        skillSection
    }
}
</script>

<style></style>