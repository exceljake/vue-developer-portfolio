<template>
  <section id="skills" class="min-h-screen p-8 bg-white">
    <div class="max-w-7xl mx-auto">
      <h2 class="text-4xl font-bold text-center text-gray-900 mb-12">Skills & Certifications</h2>
      
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
        <!-- Skills - Left Side -->
        <div>
         <h3 class="text-2xl font-semibold text-gray-800 mb-6">Technical Skills</h3>
          <div class="grid grid-cols-3 sm:grid-cols-4 gap-6">
            <div 
              v-for="skill in skills" 
              :key="skill.name"
              class="flex flex-col items-center space-y-2 p-4 bg-gray-50 rounded-lg hover:bg-gray-100 transition-colors duration-200 cursor-pointer transform hover:scale-105"
            >
            <a
              :href="skill.url"
              target="_blank"
              rel="noopener noreferrer"
              class="w-12 h-12 rounded-lg flex items-center justify-center text-white font-bold"
              :class="skill.bgColor"
              aria-label="Open {{ skill.name }} docs"
            >
              {{ skill.icon }}
            </a>
              <span class="text-sm font-medium text-gray-700 text-center">{{ skill.name }}</span>
            </div>
          </div>
        </div>

        <!-- Certifications - Right Side -->
        <div>
          <h3 class="text-2xl font-semibold text-gray-800 mb-6">Certifications</h3>
          <div class="space-y-6">
            <div 
              v-for="cert in certifications" 
              :key="cert.name"
              class="bg-gray-50 p-6 rounded-lg hover:shadow-md transition-shadow duration-200"
            >
              <img 
                :src="cert.image" 
                :alt="cert.name" 
                class="w-full h-32 object-cover rounded mb-4"
              />
              <h4 class="font-semibold text-lg">
                <a 
                  :href="cert.url" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="text-blue-600 hover:text-blue-800 hover:underline transition-colors duration-200 flex items-center gap-2"
                >
                  <span>{{ cert.name }}</span>
                  <svg class="w-4 h-4 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"></path>
                  </svg>
                </a>
              </h4>
              <p class="text-gray-600">{{ cert.issuer }}</p>
            </div>
           </div>
          </div>
        </div>

      <!-- Scroll Button -->
      <div class="flex justify-center mt-12">
        <button
          @click="$emit('scroll-to', 'projects')"
          class="bg-green-600 hover:bg-green-700 text-white px-8 py-3 rounded-full shadow-lg transition-all duration-300 flex items-center space-x-2 group"
        >
          <span>View My Projects</span>
          <ChevronDownIcon />
        </button>
      </div>
    </div>
  </section>
</template>

<script>
import ChevronDownIcon from '@/components/icons/ChevronDownIcon.vue'
import cert1 from '../../src/assets/images/attract_digital_marketing_cert.png'
import cert2 from '../../src/assets/images/foundations_digital_marketing_cert.png'
import cert3 from '../../src/assets/images/avion_cert.png'

export default {
  name: 'SkillsSection',
  components: {
    ChevronDownIcon
  },
  emits: ['scroll-to'],
  data() {
    return {
      skills: [
        { name: 'Ruby', icon: 'Rb', bgColor: 'bg-red-500', url: 'https://www.ruby-lang.org/' },
        { name: 'Ruby on Rails', icon: 'RoR', bgColor: 'bg-red-700', url: 'https://rubyonrails.org/' },
        { name: 'Javascript', icon: 'JS', bgColor: 'bg-yellow-500', url: 'https://developer.mozilla.org/en-US/docs/Web/JavaScript' },
        { name: 'React.js', icon: '⚛️', bgColor: 'bg-blue-500', url: 'https://react.dev/' },
        { name: 'Python', icon: 'Py', bgColor: 'bg-blue-600', url: 'https://www.python.org/' },
        { name: 'Flask', icon: 'Fl', bgColor: 'bg-gray-800', url: 'https://flask.palletsprojects.com/' },
        { name: 'SQL', icon: '🗄️', bgColor: 'bg-orange-500', url: 'https://www.w3schools.com/sql/' },
        { name: 'Vue.js', icon: 'V', bgColor: 'bg-green-500', url: 'https://vuejs.org/' },
        { name: 'Node.js', icon: '🟢', bgColor: 'bg-green-600', url: 'https://nodejs.org/' },
        { name: 'Database', icon: '🗃️', bgColor: 'bg-purple-500', url: 'https://en.wikipedia.org/wiki/Database' },
        { name: 'Linux', icon: '🐧', bgColor: 'bg-gray-900', url: 'https://www.linux.org/' },
        { name: 'API', icon: '🌐', bgColor: 'bg-indigo-500', url: 'https://en.wikipedia.org/wiki/API' },
        { name: 'RESTful API', icon: '🔗', bgColor: 'bg-indigo-600', url: 'https://restfulapi.net/' },
        { name: 'AWS', icon: '☁️', bgColor: 'bg-orange-400', url: 'https://aws.amazon.com/' },
        { name: 'Git', icon: '📦', bgColor: 'bg-gray-700', url: 'https://git-scm.com/' },
        { name: 'TDD', icon: '🧪', bgColor: 'bg-teal-500', url: 'https://martinfowler.com/bliki/TestDrivenDevelopment.html' },
        { name: 'OOP', icon: '📝', bgColor: 'bg-pink-500', url: 'https://en.wikipedia.org/wiki/Object-oriented_programming' },
        { name: 'DevOps', icon: '⚙️', bgColor: 'bg-blue-700', url: 'https://aws.amazon.com/devops/what-is-devops/' }
      ],
      certifications: [
        {
          name: 'Attract and Engage Customers with Digital Marketing',
          issuer: 'Google • 2025',
          image: cert1,
          url: 'https://www.coursera.org/account/accomplishments/verify/FODV2DRTDWIF'
        },
        {
          name: 'Foundations of Digital Marketing and E-commerce',
          issuer: 'Google • 2025',
          image: cert2,
          url: 'https://www.coursera.org/account/accomplishments/verify/I2P6H00TZZO5'
        },
        {
          name: 'Full Stack Web Development',
          issuer: 'Avion School • 2022',
          image: cert3,
          url: 'https://www.avionschool.com/'
        }
      ]
    }
  }
}
</script>