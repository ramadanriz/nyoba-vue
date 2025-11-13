<template>
  <div class="font-display relative bg-linear-to-b from-green-50 to-green-100">
    <Navbar />
    <Hero />
  </div>
</template>

<script setup>
import { onMounted } from "vue";
import Hero from "./components/Hero.vue";
import Navbar from "./components/Navbar.vue";

import AOS from "aos";
import "aos/dist/aos.css";
onMounted(() => {
  AOS.init({
    duration: 100,
    easing: "ease-in-out",
    once: true,
    offset: 100,
  });
});
</script>
