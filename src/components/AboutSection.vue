<template>
  <section id="about" class="min-h-screen p-8 flex items-center">
    <div class="max-w-7xl mx-auto w-full">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
        <!-- Left Side -->
        <div class="space-y-8">
          <div class="text-center lg:text-left">
            <h1 class="text-5xl font-bold text-gray-900 mb-4">{{ profile.name }}</h1>
            <div class="w-64 h-64 mx-auto lg:mx-0 rounded-full overflow-hidden shadow-2xl mb-6">
              <img 
                :src="profile.image" 
                :alt="profile.name" 
                class="w-full h-full object-cover"
              />
            </div>
            <div class="bg-white p-6 rounded-xl shadow-lg">
              <h3 class="text-xl font-semibold text-gray-800 mb-3">Profile Summary</h3>
              <p class="text-gray-600 leading-relaxed">{{ profile.summary }}</p>
            </div>
          </div>
        </div>

        <!-- Right Side -->
        <div class="space-y-8">
          <!-- Work Experience -->
          <div class="bg-white p-6 rounded-xl shadow-lg">
            <h3 class="text-2xl font-semibold text-gray-800 mb-4">Work Experience</h3>
            <div class="space-y-4">
              <div 
                v-for="(job, index) in workExperience" 
                :key="index"
                :class="getBorderClass(job.color)"
              >
                <h4 class="font-semibold text-lg">{{ job.title }}</h4>
                <p class="text-gray-600">{{ job.company }} • {{ job.period }}</p>
                <p class="text-gray-700 mt-2">{{ job.description }}</p>
              </div>
            </div>
          </div>

          <!-- Education -->
          <div class="bg-white p-6 rounded-xl shadow-lg">
            <h3 class="text-2xl font-semibold text-gray-800 mb-4">Education</h3>
            <div class="space-y-4">
              <div 
                v-for="(edu, index) in education" 
                :key="index"
                :class="getBorderClass(edu.color)"
              >
                <h4 class="font-semibold text-lg">{{ edu.degree }}</h4>
                <p class="text-gray-600">{{ edu.school }} • {{ edu.period }}</p>
                <p class="text-gray-700 mt-2">{{ edu.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Scroll Button -->
      <div class="flex justify-end mt-8">
        <button
          @click="$emit('scroll-to', 'skills')"
          class="bg-blue-600 hover:bg-blue-700 text-white px-8 py-3 rounded-full shadow-lg transition-all duration-300 flex items-center space-x-2 group"
        >
          <span>Click me to scroll down to skills and certifications</span>
          <ChevronDownIcon />
        </button>
      </div>
    </div>
  </section>
</template>

<script>
import ChevronDownIcon from '@/components/icons/ChevronDownIcon.vue'
import userPhoto from '../../src/assets/images/profile_pic.jpg';

export default {
  name: 'AboutSection',
  components: {
    ChevronDownIcon
  },
  emits: ['scroll-to'],
  data() {
    return {
      profile: {
        name: 'Edcel Jake Aquino',
        image: userPhoto,
        summary: "Hi! I'm Edcel, or Ed. I'm a passionate Ruby on Rails developer with 3 years of experience who loves owning the whole process. I don't just write code; I design the Database and build the APIs that power the system. I ensure reliability using TDD and OOP best practices, and I'm comfortable managing deployment environments from Git to Linux and basic cloud tasks on AWS. If you need a full-stack developer who delivers polished, reliable features, let's talk!"
      },
      workExperience: [
        {
          title: 'Software Developer',
          company: 'iRipple Inc.',
          period: '2022 - Present',
          description: "Designed, deployed, and maintained full-stack Ruby on Rails applications. Resolved bugs, developed features, managed APIs and servers, and collaborated to ensure reliable system performance.",
          color: 'blue'
        },
        {
          title: 'A.I. Data Annotator',
          company: 'Remotasks',
          period: '2020 - 2022',
          description: "Specialized in 2D and 3D data annotation (road environments) for self-driving car systems. Provided precise data to enhance AI accuracy and collaborated with teams to meet critical project goals.",
          color: 'green'
        }
      ],
      education: [
        {
          degree: 'Software Engineering Bootcamp',
          school: 'Avion School',
          period: 'Feb. 2022 - Sep. 2022',
          description: "Project-based Full-Stack Bootcamp focused on modern front-end (JS/React) and back-end (Ruby/Rails) technologies, emphasizing the full development lifecycle and best practices.",
          color: 'purple'
        },
        {
          degree: 'Bachelor of Science in Information Technology',
          school: 'Quezon City University',
          period: '2021',
          description: 'Undergraduate in Information Technology',
          color: 'orange'
        }
      ]
    }
  },
  methods: {
    getBorderClass(color) {
      // Map color strings to complete Tailwind class names
      const colorMap = {
        'blue': 'border-l-4 border-blue-500 pl-4',
        'green': 'border-l-4 border-green-500 pl-4',
        'purple': 'border-l-4 border-purple-500 pl-4',
        'orange': 'border-l-4 border-orange-500 pl-4',
        'red': 'border-l-4 border-red-500 pl-4',
        'yellow': 'border-l-4 border-yellow-500 pl-4',
        'pink': 'border-l-4 border-pink-500 pl-4',
        'indigo': 'border-l-4 border-indigo-500 pl-4',
        'gray': 'border-l-4 border-gray-500 pl-4'
      }
      
      return colorMap[color] || 'border-l-4 border-gray-500 pl-4'
    }
  }
}
</script>