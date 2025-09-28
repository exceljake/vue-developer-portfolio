<template>
  <div class="min-h-screen bg-gradient-to-br from-gray-50 to-gray-100">
    <AboutSection @scroll-to="scrollToSection" />
    <SkillsSection @scroll-to="scrollToSection" />
    <ProjectsSection />
    <ScrollButton @scroll-to="scrollToSection" />
  </div>
</template>

<script>
import AboutSection from '@/components/AboutSection.vue'
import SkillsSection from '@/components/SkillsSection.vue'
import ProjectsSection from '@/components/ProjectsSection.vue'
import ScrollButton from '@/components/ScrollButton.vue'

export default {
  name: 'Portfolio',
  components: {
    AboutSection,
    SkillsSection,
    ProjectsSection,
    ScrollButton
  },
  methods: {
    scrollToSection(sectionId) {
      const element = document.getElementById(sectionId);
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' });
      }
    }
  }
}
</script>