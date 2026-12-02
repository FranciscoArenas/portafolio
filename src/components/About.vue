<template>
  <section class="bg-[#ebe6dc] text-[#0f172a] py-20 md:py-28 border-b border-[#0f172a]/12" id="about">
    <div class="max-w-[1360px] mx-auto px-5 sm:px-8 lg:px-12">
      <div class="flex flex-wrap items-baseline justify-between gap-4 mb-10">
        <div>
          <p class="font-mono-editorial text-[11px] font-medium tracking-[0.22em] uppercase text-[#0f766e] mb-2">
            Capítulo I · Prólogo
          </p>
          <h2 class="font-serif-editorial text-3xl sm:text-5xl font-extrabold tracking-tight text-[#0f172a]">
            Sobre Mí
          </h2>
        </div>
        <span class="font-mono-editorial text-xs tracking-[0.18em] uppercase text-[#475569]">
          Folio 01 — Perfil
        </span>
      </div>

      <!-- Open book spread -->
      <div class="relative bg-[#fcfaf5] rounded-sm border border-[#0f172a]/15 shadow-[0_20px_50px_-24px_rgba(15,23,42,0.22)] overflow-hidden">
        <div
          aria-hidden="true"
          class="hidden lg:block absolute inset-y-0 left-1/2 w-px bg-gradient-to-b from-transparent via-[#0f172a]/15 to-transparent"
        />

        <div class="grid grid-cols-1 lg:grid-cols-2 divide-y lg:divide-y-0 lg:divide-x divide-[#0f172a]/10">
          <div class="p-8 sm:p-12 flex flex-col justify-between">
            <div>
              <p class="font-mono-editorial text-xs tracking-[0.2em] uppercase text-[#475569] mb-4">
                Página I · Enfoque
              </p>
              <p class="font-serif-editorial text-xl sm:text-2xl font-semibold leading-snug text-[#0f172a] mb-6">
                Ingeniero en Informática con más de 8 años construyendo plataformas web, APIs y experiencias digitales
                de alto rendimiento.
              </p>
              <hr class="w-14 h-[2px] bg-[#0f766e] border-0 mb-6" />
              <p class="text-[#475569] leading-relaxed">
                Me especializo en unir arquitectura sólida de backend, interfaces modernas en Vue y React, e
                infraestructura en la nube con AWS. Disfruto transformar problemas complejos en productos claros,
                mantenibles y pensados para escalar.
              </p>
            </div>
            <p class="font-mono-editorial text-[11px] tracking-[0.18em] uppercase text-[#475569] mt-8">
              Santiago, Chile · Full Stack &amp; Cloud
            </p>
          </div>

          <div class="p-8 sm:p-12 flex flex-col justify-between">
            <div>
              <p class="font-mono-editorial text-xs tracking-[0.2em] uppercase text-[#475569] mb-6">
                Página II · Pilares de Trabajo
              </p>
              <div class="space-y-6">
                <div class="border-l-2 border-[#0f766e] pl-4">
                  <h3 class="font-semibold text-base text-[#0f172a]">Desarrollo Full Stack</h3>
                  <p class="text-sm text-[#475569] mt-1">
                    Frontend reactivo con Vue, React, Nuxt y Tailwind; backend en PHP/Symfony, Node.js, C# y Python.
                  </p>
                </div>
                <div class="border-l-2 border-[#b45309] pl-4">
                  <h3 class="font-semibold text-base text-[#0f172a]">E-Commerce &amp; Medios Digitales</h3>
                  <p class="text-sm text-[#475569] mt-1">
                    Implementación e integración de plataformas de suscripciones, VTEX, Shopify, PrestaShop y WordPress.
                  </p>
                </div>
                <div class="border-l-2 border-[#0f172a]/25 pl-4">
                  <h3 class="font-semibold text-base text-[#0f172a]">Cloud &amp; Datos en AWS</h3>
                  <p class="text-sm text-[#475569] mt-1">
                    Despliegue en S3, automatización, pipelines de datos y buenas prácticas de seguridad y observabilidad.
                  </p>
                </div>
              </div>
            </div>
            <div class="mt-8 pt-6 border-t border-[#0f172a]/10 flex items-center justify-between">
              <span class="font-mono-editorial text-[11px] tracking-[0.18em] uppercase text-[#475569]">+8 años exp.</span>
              <a
                href="#experience"
                class="font-mono-editorial text-xs font-medium tracking-[0.14em] uppercase text-[#0f766e] hover:underline"
              >
                Capítulo II →
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'PortfolioAbout',
}
</script>
