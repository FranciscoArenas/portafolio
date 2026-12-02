<template>
  <div id="app">
    <main>
      <PortfolioHomeView />
      <PortfolioAbout />
      <PortfolioExperience />
      <PortfolioProjects />
      <PortfolioSkills />
      <PortfolioFooter />
    </main>
  </div>
</template>

<script>
import PortfolioHomeView from './views/HomeView.vue'
import PortfolioAbout from './components/About.vue'
import PortfolioExperience from './components/Experience.vue'
import PortfolioProjects from './components/Projects.vue'
import PortfolioSkills from './components/Skills.vue'
import PortfolioFooter from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    PortfolioHomeView,
    PortfolioAbout,
    PortfolioExperience,
    PortfolioProjects,
    PortfolioSkills,
    PortfolioFooter,
  },
  mounted() {
    localStorage.theme = 'light'
  },
}
</script>

<style>
html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Plus Jakarta Sans', ui-sans-serif, system-ui, sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f5f2eb;
  color: #0f172a;
  scroll-behavior: smooth;
}

.font-serif-editorial {
  font-family: 'Fraunces', Georgia, serif;
}

.font-mono-editorial {
  font-family: 'JetBrains Mono', ui-monospace, monospace;
}
</style>
