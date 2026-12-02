<template>
  <section class="bg-[#ebe6dc] text-[#0f172a] py-20 md:py-28 border-b border-[#0f172a]/12" id="projects">
    <div class="max-w-[1360px] mx-auto px-5 sm:px-8 lg:px-12">
      <div class="flex flex-wrap items-baseline justify-between gap-4 mb-12">
        <div>
          <p class="font-mono-editorial text-[11px] font-medium tracking-[0.22em] uppercase text-[#0f766e] mb-2">
            Capítulo III · Obra &amp; Casos
          </p>
          <h2 class="font-serif-editorial text-3xl sm:text-5xl font-extrabold tracking-tight text-[#0f172a]">
            Proyectos Destacados
          </h2>
        </div>
        <span class="font-mono-editorial text-xs tracking-[0.18em] uppercase text-[#475569]">
          Archivo · {{ projects.length }} Proyectos
        </span>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <article
          v-for="(project, idx) in paginatedProjects"
          :key="project.id"
          class="group relative flex flex-col justify-between bg-[#fcfaf5] rounded-sm border border-[#0f172a]/15 p-6 sm:p-8 shadow-[0_16px_36px_-22px_rgba(15,23,42,0.22)] transition-all duration-300 hover:-translate-y-0.5 hover:border-[#0f766e]"
        >
          <div>
            <div class="flex items-center justify-between gap-3 mb-4">
              <span class="font-mono-editorial text-[11px] font-medium tracking-[0.2em] uppercase text-[#0f766e]">
                Folio {{ String((currentPage - 1) * itemsPerPage + idx + 1).padStart(2, '0') }}
              </span>
              <span
                v-if="project.enlaces === 'uso interno'"
                class="font-mono-editorial text-[10px] tracking-[0.16em] uppercase px-2.5 py-1 rounded-sm bg-[#ebe6dc] text-[#475569]"
              >
                Uso interno
              </span>
            </div>

            <h3 class="font-serif-editorial text-xl sm:text-2xl font-bold text-[#0f172a] tracking-tight">
              {{ project.nombre }}
            </h3>
            <p class="text-[#475569] leading-relaxed mt-3">
              {{ project.descripcion }}
            </p>
          </div>

          <div class="mt-6 pt-5 border-t border-[#0f172a]/10 flex items-center justify-between">
            <a
              v-if="project.enlaces !== 'uso interno'"
              :href="project.enlaces"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-4 py-2 rounded-sm bg-[#0f172a] text-[#f5f2eb] font-mono-editorial text-xs uppercase tracking-[0.14em] hover:bg-[#0f766e] transition-colors"
            >
              Ver Proyecto
              <span aria-hidden="true">↗</span>
            </a>
            <span v-else class="font-mono-editorial text-xs tracking-[0.14em] uppercase text-[#475569]">
              Proyecto privado / corporativo
            </span>
          </div>
        </article>
      </div>

      <!-- Editorial Pagination -->
      <div class="flex flex-wrap items-center justify-center gap-4 mt-12">
        <button
          type="button"
          class="px-5 py-2.5 rounded-sm border border-[#0f172a]/25 font-mono-editorial text-xs font-medium tracking-[0.14em] uppercase text-[#0f172a] transition hover:bg-[#0f172a] hover:text-[#f5f2eb] disabled:opacity-35 disabled:pointer-events-none"
          :disabled="currentPage === 1"
          @click="previousPage"
        >
          ← Anterior
        </button>
        <span class="font-mono-editorial text-xs tracking-[0.18em] uppercase text-[#475569] px-2">
          Página {{ String(currentPage).padStart(2, '0') }} / {{ String(totalPages).padStart(2, '0') }}
        </span>
        <button
          type="button"
          class="px-5 py-2.5 rounded-sm border border-[#0f172a]/25 font-mono-editorial text-xs font-medium tracking-[0.14em] uppercase text-[#0f172a] transition hover:bg-[#0f172a] hover:text-[#f5f2eb] disabled:opacity-35 disabled:pointer-events-none"
          :disabled="currentPage === totalPages"
          @click="nextPage"
        >
          Siguiente →
        </button>
      </div>
    </div>
  </section>
</template>

<script>
import projects from '../json/proyects.json'

export default {
  name: 'PortfolioProjects',
  data() {
    return {
      projects,
      itemsPerPage: 6,
      currentPage: 1,
    }
  },
  computed: {
    totalPages() {
      return Math.ceil(this.projects.length / this.itemsPerPage)
    },
    paginatedProjects() {
      const start = (this.currentPage - 1) * this.itemsPerPage
      const end = start + this.itemsPerPage
      return this.projects.slice(start, end)
    },
  },
  methods: {
    nextPage() {
      if (this.currentPage < this.totalPages) {
        this.currentPage++
      }
    },
    previousPage() {
      if (this.currentPage > 1) {
        this.currentPage--
      }
    },
  },
}
</script>
