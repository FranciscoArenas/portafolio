<template>
  <section class="bg-[#f5f2eb] text-[#0f172a] py-20 md:py-28" id="skills">
    <div class="max-w-[1360px] mx-auto px-5 sm:px-8 lg:px-12">
      <div class="flex flex-wrap items-baseline justify-between gap-4 mb-12">
        <div>
          <p class="font-mono-editorial text-[11px] font-medium tracking-[0.22em] uppercase text-[#0f766e] mb-2">
            Capítulo IV · Herramientas &amp; Certificaciones
          </p>
          <h2 class="font-serif-editorial text-3xl sm:text-5xl font-extrabold tracking-tight text-[#0f172a]">
            Habilidades &amp; Certificaciones
          </h2>
        </div>
        <span class="font-mono-editorial text-xs tracking-[0.18em] uppercase text-[#475569]">
          {{ skills.length }} Categorías · {{ certifications.length }} Certificaciones AWS
        </span>
      </div>

      <!-- AWS Certifications from Credly -->
      <div class="mb-12">
        <div class="flex items-center justify-between border-b border-[#0f172a]/12 pb-3 mb-6">
          <h3 class="font-serif-editorial text-2xl font-bold text-[#0f172a] tracking-tight">
            Certificaciones Oficiales AWS
          </h3>
          <a
            href="https://www.credly.com/users/francisco-arenas.66344ced"
            target="_blank"
            rel="noopener noreferrer"
            class="font-mono-editorial text-xs uppercase tracking-[0.14em] text-[#0f766e] hover:underline"
          >
            Ver perfil Credly ↗
          </a>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <a
            v-for="cert in certifications"
            :key="cert.name"
            :href="cert.url"
            target="_blank"
            rel="noopener noreferrer"
            class="group flex items-center gap-5 bg-[#fcfaf5] rounded-sm border border-[#0f172a]/15 p-5 sm:p-6 shadow-[0_14px_34px_-22px_rgba(15,23,42,0.2)] transition-all duration-200 hover:-translate-y-0.5 hover:border-[#0f766e]"
          >
            <img
              :src="cert.badge"
              :alt="cert.name"
              loading="lazy"
              class="w-20 h-20 sm:w-24 sm:h-24 shrink-0 object-contain"
            />
            <div class="min-w-0">
              <p class="font-mono-editorial text-[10px] uppercase tracking-[0.18em] text-[#b45309] mb-1">
                Amazon Web Services · {{ cert.issued }}
              </p>
              <h4 class="font-serif-editorial text-lg sm:text-xl font-bold text-[#0f172a] group-hover:text-[#0f766e] transition-colors">
                {{ cert.name }}
              </h4>
              <p class="font-mono-editorial text-xs text-[#475569] mt-2">
                Verificar credencial en Credly ↗
              </p>
            </div>
          </a>
        </div>
      </div>

      <!-- Technical Skills Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="categoria in skills"
          :key="categoria.categoria"
          class="h-full bg-[#fcfaf5] rounded-sm border border-[#0f172a]/15 p-6 shadow-[0_14px_34px_-22px_rgba(15,23,42,0.2)] flex flex-col"
        >
          <div class="flex items-center justify-between border-b border-[#0f172a]/10 pb-3 mb-5">
            <h3 class="font-serif-editorial text-lg font-bold text-[#0f172a] tracking-tight">
              {{ categoria.categoria }}
            </h3>
            <span class="w-2 h-2 rounded-full bg-[#0f766e]" aria-hidden="true" />
          </div>

          <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
            <div
              v-for="tecnologia in categoria.tecnologias"
              :key="tecnologia.nombre"
              class="bg-[#f5f2eb] border border-[#0f172a]/10 p-3.5 text-center rounded-sm transition-all duration-200 hover:-translate-y-0.5 hover:border-[#0f766e]"
            >
              <img
                :src="tecnologia.icono"
                :alt="tecnologia.nombre"
                loading="lazy"
                class="w-10 h-10 mx-auto mb-2 object-contain"
              />
              <p class="text-xs font-medium text-[#0f172a] truncate">{{ tecnologia.nombre }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import skills from '../json/skills.json'

export default {
  name: 'PortfolioSkills',
  data() {
    return {
      skills,
      certifications: [
        {
          name: 'AWS Certified AI Practitioner',
          issued: '2026',
          badge: 'https://portafolio-bucket-010760344646-us-east-2-an.s3.us-east-2.amazonaws.com/badges/aws-ai-practitioner.png',
          url: 'https://www.credly.com/badges/790f61fb-ed24-47be-83c5-002b6692de4d',
        },
        {
          name: 'AWS Certified Cloud Practitioner',
          issued: '2026',
          badge: 'https://portafolio-bucket-010760344646-us-east-2-an.s3.us-east-2.amazonaws.com/badges/aws-cloud-practitioner.png',
          url: 'https://www.credly.com/badges/62e63e17-3e89-4420-9f7c-ebf78c222803',
        },
      ],
    }
  },
}
</script>
