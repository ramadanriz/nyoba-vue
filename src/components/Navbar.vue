<template>
  <nav class="fixed w-full bg-gray-50 top-0 left-0 right-0 z-50">
    <div
      class="max-w-7xl mx-auto px-4 sm:px-6 md:px-12 lg:px-20 py-3 md:py-4 flex items-center justify-between"
    >
      <!-- logo -->

      <img src="/public/gm.png" alt="" class="w-1/2 md:w-1/4" />

      <!-- navbar list -->
      <ul
        class="hidden md:flex items-center gap-6 lg:gap-8 text-gray-700 font-medium"
      >
        <li
          v-for="item in navbarItems"
          :key="item.name"
          class="hover:text-red-600 cursor-pointer transition-colors"
        >
          <a :href="item.path">{{ item.name }}</a>
        </li>
      </ul>

      <!-- hamburger menu -->
      <div class="md:hidden">
        <button
          @click="toggleMenu"
          class="p-1 rounded-md focus:outline-none focus:ring-2 focus:ring-pink-500"
        >
          <component
            :is="isMenuOpen ? X : Menu"
            class="w-6 h-6 text-gray-700"
          />
        </button>
      </div>
    </div>

    <!-- mobile menu -->
    <div
      v-if="isMenuOpen"
      class="md:hidden bg-white shadow-lg border-t border-gray-200"
    >
      <div class="px-4 py-3 space-y-3">
        <a
          v-for="item in navbarItems"
          :key="item.name"
          :href="item.path"
          class="block py-2 px-4 text-gray-600 rounded-lg"
          >{{ item.name }}</a
        >
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from "vue";
import { X, Menu } from "lucide-vue-next";
const isMenuOpen = ref(false);

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};

const navbarItems = [
  {
    name: "Home",
    path: "#",
  },
  {
    name: "About",
    path: "#about",
  },
  {
    name: "Company",
    path: "#company",
  },
  {
    name: "Services",
    path: "#services",
  },
  {
    name: "Contact",
    path: "#contact",
  },
];
</script>
