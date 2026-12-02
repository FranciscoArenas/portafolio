<template>
  <section class="bg-[#f5f2eb] text-[#0f172a] py-20 md:py-28 border-b border-[#0f172a]/12" id="experience">
    <div class="max-w-[1360px] mx-auto px-5 sm:px-8 lg:px-12">
      <div class="flex flex-wrap items-baseline justify-between gap-4 mb-12">
        <div>
          <p class="font-mono-editorial text-[11px] font-medium tracking-[0.22em] uppercase text-[#0f766e] mb-2">
            Capítulo II · Trayectoria
          </p>
          <h2 class="font-serif-editorial text-3xl sm:text-5xl font-extrabold tracking-tight text-[#0f172a]">
            Experiencia Profesional
          </h2>
        </div>
        <span class="font-mono-editorial text-xs tracking-[0.18em] uppercase text-[#475569]">
          {{ jobs.length }} Registros
        </span>
      </div>

      <div class="space-y-5">
        <article
          v-for="(job, idx) in reversedJobs"
          :key="job.id"
          class="group relative bg-[#fcfaf5] rounded-sm border border-[#0f172a]/15 p-6 sm:p-8 shadow-[0_14px_34px_-22px_rgba(15,23,42,0.22)] transition-all duration-300 hover:-translate-y-0.5 hover:border-[#0f766e]"
        >
          <div
            aria-hidden="true"
            class="absolute inset-y-0 left-0 w-1 bg-[#0f172a]/15 transition-colors duration-300 group-hover:bg-[#0f766e]"
          />

          <div class="flex items-baseline gap-4">
            <span class="font-mono-editorial text-xs font-medium tracking-[0.18em] text-[#0f766e]">
              {{ String(idx + 1).padStart(2, '0') }}
            </span>
            <div>
              <h3 class="font-serif-editorial text-xl sm:text-2xl font-bold text-[#0f172a] tracking-tight">
                {{ job.empresa }}
              </h3>
              <p class="font-mono-editorial text-xs sm:text-sm uppercase tracking-[0.12em] text-[#b45309] mt-1">
                {{ job.cargo }}
              </p>
            </div>
          </div>

          <p class="text-[#475569] leading-relaxed mt-4 pl-0 md:pl-8 max-w-4xl">
            {{ job.descripcion }}
          </p>
        </article>
      </div>
    </div>
  </section>
</template>

<script>
import jobs from '../json/experience.json'

export default {
  name: 'PortfolioExperience',
  data() {
    return {
      jobs,
    }
  },
  computed: {
    reversedJobs() {
      return this.jobs.slice().reverse()
    },
  },
}
</script>
