<script setup>
import NavBar from './components/NavBar.vue';
import HomeView from './components/Home.vue';
import QueHacemosView from './components/QueHacemos.vue';
import MejorarAuto from './components/MejorarAuto.vue';
import Packs from './components/Packs.vue';
import Testimonios from './components/Testimonios.vue';
import Faqs from './components/Faqs.vue';
import Footer from './components/Footer.vue';
</script>

<template>
    
    <div class="min-h-screen bg-neutral-950 text-white">
        <NavBar/>
        <HomeView/>
        <QueHacemosView/>
        <MejorarAuto/>
        <Packs/>
        <Testimonios/>
        <Faqs/>
        <Footer/>
    </div>


</template>

<style scoped></style>
