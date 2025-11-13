<template>
  <section
    class="lg:grid h-screen lg:place-content-center pt-20 md:pt-0 overflow-hidden"
  >
    <div
      class="mx-auto w-screen max-w-7xl px-4 py-16 sm:px-6 sm:py-24 md:grid md:grid-cols-2 md:items-center md:gap-4 lg:px-8 lg:py-32"
    >
      <div class="max-w-prose text-left">
        <h1 class="text-2xl font-bold text-gray-900 lg:text-5xl uppercase">
          selamat datang di
          <strong class="text-rose-600"> smk </strong>
          gajah mada
        </h1>

        <p class="mt-4 text-base text-pretty text-gray-700 sm:text-lg/relaxed">
          Tempat terbaik bagi siswa untuk belajar, berprestasi, dan membangun
          karakter menuju kesuksesan masa depan.
        </p>

        <div class="mt-4 flex gap-4 sm:mt-6">
          <a
            class="inline-block rounded border border-rose-600 bg-rose-600 px-5 py-3 font-medium text-white shadow-sm transition-colors hover:bg-rose-700 capitalize"
            href="#about"
          >
            kenali sekolah kami
          </a>
        </div>
      </div>

      <img src="../assets/hero.svg" alt="hero" class="hidden md:block w-full" />
    </div>
  </section>
</template>

<script setup></script>
