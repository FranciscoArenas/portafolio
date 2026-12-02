<template>
  <section
    id="top"
    class="relative min-h-screen bg-[#f5f2eb] text-[#0f172a] flex flex-col justify-between overflow-hidden border-b border-[#0f172a]/12"
  >
    <!-- Subtle archival grid lines -->
    <div
      aria-hidden="true"
      class="pointer-events-none absolute inset-0 opacity-[0.035]"
      style="
        background-image: linear-gradient(to right, #0f172a 1px, transparent 1px),
          linear-gradient(to bottom, #0f172a 1px, transparent 1px);
        background-size: 64px 64px;
      "
    />

    <!-- Top Masthead -->
    <header class="relative z-10 max-w-[1360px] w-full mx-auto px-5 sm:px-8 lg:px-12 pt-6 pb-4">
      <nav aria-label="Navegación principal" class="flex items-center justify-between gap-4 border-b border-[#0f172a]/12 pb-4">
        <a href="#top" class="flex items-center gap-3 group">
          <span
            class="grid place-items-center w-9 h-9 rounded-sm bg-[#0f172a] text-[#f5f2eb] font-serif-editorial font-extrabold text-base tracking-tight transition-colors group-hover:bg-[#0f766e]"
          >
            FA
          </span>
          <div class="hidden sm:block">
            <p class="font-mono-editorial text-[11px] uppercase tracking-[0.2em] text-[#0f172a] font-medium">
              Francisco Arenas
            </p>
            <p class="font-mono-editorial text-[10px] uppercase tracking-[0.16em] text-[#475569] flex items-center gap-1.5">
              <span class="inline-block w-1.5 h-1.5 rounded-full bg-[#0f766e] animate-pulse" />
              Santiago, CL · Disponible
            </p>
          </div>
        </a>

        <ul class="hidden md:flex items-center gap-7 font-mono-editorial text-xs uppercase tracking-[0.14em] text-[#475569]">
          <li><a href="#about" class="hover:text-[#0f766e] transition-colors">01. Prólogo</a></li>
          <li><a href="#experience" class="hover:text-[#0f766e] transition-colors">02. Trayectoria</a></li>
          <li><a href="#projects" class="hover:text-[#0f766e] transition-colors">03. Obra</a></li>
          <li><a href="#skills" class="hover:text-[#0f766e] transition-colors">04. Stack</a></li>
        </ul>

        <a
          href="https://www.linkedin.com/in/francisco-arenas-pizarro-1694824a/"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-2 px-4 py-2 rounded-sm bg-[#0f172a] text-[#f5f2eb] font-mono-editorial text-xs uppercase tracking-[0.14em] hover:bg-[#0f766e] transition-colors"
        >
          Contactar
          <span aria-hidden="true">↗</span>
        </a>
      </nav>
    </header>

    <!-- Frontispiece 2-Column Spread -->
    <div class="relative z-10 max-w-[1360px] w-full mx-auto px-5 sm:px-8 lg:px-12 py-10 lg:py-14 flex-1 flex items-center">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center w-full">
        <!-- Left Column: Title & Manifesto -->
        <div class="lg:col-span-7 space-y-6">
          <div class="inline-flex items-center gap-3 px-3 py-1.5 rounded-sm bg-[#ebe6dc] border border-[#0f172a]/10">
            <span class="font-mono-editorial text-[11px] uppercase tracking-[0.2em] text-[#0f766e] font-medium">
              IA Engineering · Cloud AWS · Ed. 2026
            </span>
          </div>

          <h1 class="font-serif-editorial text-5xl sm:text-6xl lg:text-7xl xl:text-[5.25rem] font-extrabold leading-[0.95] tracking-tight text-[#0f172a]">
            Francisco
            <span class="block italic font-semibold text-[#0f766e] mt-1">Arenas</span>
          </h1>

          <p class="font-mono-editorial text-xs sm:text-sm uppercase tracking-[0.16em] text-[#b45309] font-medium">
            IA Engineer · Automatización Cloud &amp; Sistemas
          </p>

          <p class="text-base sm:text-lg text-[#475569] leading-relaxed max-w-xl font-normal">
            Diseño flujos inteligentes, microservicios y arquitecturas en la nube con Python, Rust, TypeScript y AWS.
            Respaldado por certificaciones oficiales AWS AI Practitioner &amp; Cloud Practitioner.
          </p>

          <div class="flex flex-wrap items-center gap-4 pt-2">
            <a
              href="#about"
              class="inline-flex items-center gap-2.5 px-6 py-3 rounded-sm bg-[#0f766e] text-[#fcfaf5] font-mono-editorial text-xs uppercase tracking-[0.15em] font-medium hover:bg-[#0f172a] transition-colors shadow-sm"
            >
              Leer capítulos
              <span aria-hidden="true">↓</span>
            </a>
            <a
              href="https://github.com/FranciscoArenas"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-5 py-3 rounded-sm border border-[#0f172a]/25 text-[#0f172a] font-mono-editorial text-xs uppercase tracking-[0.15em] hover:border-[#0f766e] hover:text-[#0f766e] transition-colors"
            >
              GitHub ↗
            </a>
            <a
              href="https://profiles.wordpress.org/franciscoarenasp/"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-4 py-3 font-mono-editorial text-xs uppercase tracking-[0.15em] text-[#475569] hover:text-[#0f766e] transition-colors"
            >
              WordPress ↗
            </a>
          </div>
        </div>

        <!-- Right Column: Interactive Archival Book Plate -->
        <div class="lg:col-span-5">
          <div class="relative bg-[#fcfaf5] border border-[#0f172a]/15 rounded-sm shadow-[0_24px_60px_-24px_rgba(15,23,42,0.28)] overflow-hidden">
            <!-- Left bound spine rib -->
            <div aria-hidden="true" class="absolute inset-y-0 left-0 w-2.5 bg-gradient-to-b from-[#0f766e] via-[#0f766e] to-[#b45309]" />

            <div class="pl-6 pr-5 pt-5 pb-5">
              <!-- Plate header -->
              <div class="flex items-center justify-between border-b border-[#0f172a]/10 pb-3 mb-4">
                <span class="font-mono-editorial text-[10px] uppercase tracking-[0.2em] text-[#475569]">
                  Lámina 01 · Retrato
                </span>
                <div class="flex gap-1.5">
                  <button
                    v-for="tab in dossierTabs"
                    :key="tab.id"
                    type="button"
                    @click="activeTab = tab.id"
                    :class="[
                      'px-2.5 py-1 rounded-sm font-mono-editorial text-[10px] uppercase tracking-[0.12em] transition-colors',
                      activeTab === tab.id
                        ? 'bg-[#0f172a] text-[#f5f2eb]'
                        : 'bg-[#ebe6dc] text-[#475569] hover:text-[#0f172a]',
                    ]"
                  >
                    {{ tab.label }}
                  </button>
                </div>
              </div>

              <!-- Portrait -->
              <div class="relative aspect-[4/4.3] w-full overflow-hidden rounded-sm bg-[#ebe6dc] border border-[#0f172a]/10">
                <img
                  :src="profileImage"
                  alt="Francisco Arenas"
                  class="w-full h-full object-cover object-top"
                />
                <div
                  class="absolute bottom-3 left-3 right-3 bg-[#fcfaf5]/95 backdrop-blur-sm border border-[#0f172a]/12 p-3.5 rounded-sm"
                >
                  <p class="font-mono-editorial text-[10px] uppercase tracking-[0.18em] text-[#0f766e] mb-1">
                    {{ currentTab.eyebrow }}
                  </p>
                  <p class="text-xs sm:text-sm text-[#0f172a] font-medium leading-snug">
                    {{ currentTab.text }}
                  </p>
                </div>
              </div>

              <!-- Plate footer -->
              <div class="mt-3.5 flex items-center justify-between font-mono-editorial text-[10px] uppercase tracking-[0.16em] text-[#475569]">
                <span>F. Arenas P.</span>
                <span>Folio 00 / Intro</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Bottom Book Index Bar -->
    <div class="relative z-10 bg-[#ebe6dc]/80 border-t border-[#0f172a]/12">
      <div class="max-w-[1360px] w-full mx-auto px-5 sm:px-8 lg:px-12 py-4 grid grid-cols-2 lg:grid-cols-4 gap-4">
        <a href="#about" class="group flex items-baseline gap-2.5">
          <span class="font-mono-editorial text-xs text-[#0f766e] font-medium">I.</span>
          <span class="text-sm font-semibold text-[#0f172a] group-hover:text-[#0f766e] transition-colors">Sobre Mí</span>
        </a>
        <a href="#experience" class="group flex items-baseline gap-2.5">
          <span class="font-mono-editorial text-xs text-[#0f766e] font-medium">II.</span>
          <span class="text-sm font-semibold text-[#0f172a] group-hover:text-[#0f766e] transition-colors">Experiencia</span>
        </a>
        <a href="#projects" class="group flex items-baseline gap-2.5">
          <span class="font-mono-editorial text-xs text-[#0f766e] font-medium">III.</span>
          <span class="text-sm font-semibold text-[#0f172a] group-hover:text-[#0f766e] transition-colors">Proyectos</span>
        </a>
        <a href="#skills" class="group flex items-baseline gap-2.5">
          <span class="font-mono-editorial text-xs text-[#0f766e] font-medium">IV.</span>
          <span class="text-sm font-semibold text-[#0f172a] group-hover:text-[#0f766e] transition-colors">Habilidades</span>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed, ref } from 'vue'

const profileImage =
  import.meta.env.VITE_PROFILE_IMAGE_URL ||
  'https://portafolio-bucket-010760344646-us-east-2-an.s3.us-east-2.amazonaws.com/profile.jpg'

const activeTab = ref('perfil')

const dossierTabs = [
  {
    id: 'perfil',
    label: 'IA',
    eyebrow: 'IA & Automatización',
    text: 'Orquestación de flujos inteligentes en AWS con Python, TypeScript, Docker y CI/CD en Zerviz Group.',
  },
  {
    id: 'cloud',
    label: 'AWS',
    eyebrow: 'Certificaciones 2026',
    text: 'AWS Certified AI Practitioner & Cloud Practitioner. Infraestructura, S3 y despliegue automatizado.',
  },
  {
    id: 'stack',
    label: 'Core',
    eyebrow: 'Sistemas & Datos',
    text: 'Microservicios y herramientas de alto rendimiento con Python, Rust, TypeScript, SQL y contenedores.',
  },
]

const currentTab = computed(() => dossierTabs.find((t) => t.id === activeTab.value) || dossierTabs[0])
</script>
