<template>
  <section
    class="relative h-screen flex items-center justify-center bg-gray-50 scroll-smoot pt-4"
    id="home"
  >
    <div class="absolute inset-0 flex">
      <div class="w-1/2 bg-indigo-500 dark:bg-gray-900 hidden md:block"></div>
      <div class="w-1/2 bg-gray-50 hidden md:block"></div>
    </div>

    <div class="container relative mx-auto px-6 md:flex md:items-center md:justify-between">
      <div class="flex justify-center md:w-1/3 mb-8 md:mb-0 transform lg:translate-x-48">
        <img
          :src="profileImage"
          alt="Profile"
          @error="onImageError"
          class="rounded-full border-8 border-gray-100 shadow-lg"
        />
      </div>

      <div
        class="md:w-1/2 text-center md:text-left sm:w-full lg:w-1/2 mx-9 transform lg:translate-x-20"
      >
        <h1 class="text-5xl font-bold text-gray-800">Francisco Arenas</h1>
        <p class="mt-4 text-lg text-gray-600">
          Ingeniero en Informática | Desarrollador de Software
        </p>
        <p class="mt-4 text-sm text-gray-500 leading-relaxed max-w-lg">
          Soy un apasionado del desarrollo de software, con más de 8 años de experiencia en
          tecnologías modernas. Me gusta trabajar en proyectos desafiantes que me permitan crecer y
          contribuir al éxito del equipo.
        </p>
        <div class="mt-6 flex justify-center md:justify-start space-x-4">
          <a
            href="https://www.linkedin.com/in/francisco-arenas-pizarro-1694824a/"
            target="_blank"
            rel="noopener noreferrer"
          >
            <button
              class="px-6 py-2 bg-transparent border border-indigo-500 text-indigo-500 font-semibold rounded-full hover:bg-indigo-500 hover:text-white transition"
            >
              Contactar
            </button>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
const DEFAULT_PROFILE_IMAGE =
  'https://portafolio-bucket-010760344646-us-east-2-an.s3.us-east-2.amazonaws.com/profile.jpg'
const FALLBACK_IMAGE = '/profile.jpg'

export default {
  name: 'PortfolioHomeView',
  data() {
    return {
      // Imagen alojada en AWS S3 (configurable vía .env)
      profileImage: import.meta.env.VITE_PROFILE_IMAGE_URL || DEFAULT_PROFILE_IMAGE,
    }
  },
  methods: {
    onImageError() {
      if (this.profileImage !== FALLBACK_IMAGE) this.profileImage = FALLBACK_IMAGE
    },
  },
}
</script>

<style scoped>
body {
  font-family: 'Poppins', sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f8f8f8;
  color: #333;
  scroll-behavior: smooth;
}
</style>
