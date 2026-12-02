<template>
  <footer class="bg-[#0f172a] text-[#f5f2eb] py-12 border-t border-[#0f172a]">
    <div class="max-w-[1360px] mx-auto px-5 sm:px-8 lg:px-12 flex flex-col sm:flex-row items-center justify-between gap-4">
      <div>
        <p class="font-serif-editorial text-xl font-bold tracking-tight text-[#f5f2eb]">
          Francisco <span class="italic text-[#2dd4bf]">Arenas</span>
        </p>
        <p class="font-mono-editorial text-xs tracking-[0.14em] uppercase text-[#f5f2eb]/65 mt-1">
          © {{ year }} · Ingeniería de Software · Santiago, Chile
        </p>
      </div>

      <div class="flex items-center gap-4 font-mono-editorial text-xs tracking-[0.14em] uppercase">
        <a
          href="https://www.linkedin.com/in/francisco-arenas-pizarro-1694824a/"
          target="_blank"
          rel="noopener noreferrer"
          class="hover:text-[#2dd4bf] transition-colors"
        >
          LinkedIn
        </a>
        <span class="text-[#2dd4bf]">/</span>
        <a
          href="https://github.com/FranciscoArenas"
          target="_blank"
          rel="noopener noreferrer"
          class="hover:text-[#2dd4bf] transition-colors"
        >
          GitHub
        </a>
        <span class="text-[#2dd4bf]">/</span>
        <a href="#top" class="hover:text-[#2dd4bf] transition-colors">
          Volver arriba ↑
        </a>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'PortfolioFooter',
  data() {
    return {
      year: new Date().getFullYear(),
    }
  },
}
</script>
