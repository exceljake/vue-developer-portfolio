<template>
  <section id="projects" class="min-h-screen p-8 bg-gradient-to-br from-gray-100 to-gray-200">
    <div class="max-w-7xl mx-auto">
      <h2 class="text-4xl font-bold text-center text-gray-900 mb-12">My Projects</h2>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div 
          v-for="project in sortedProjects" 
          :key="project.id"
          class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition-shadow duration-300 transform hover:-translate-y-2"
        >
          <img 
            :src="project.image" 
            :alt="project.name" 
            class="w-full h-48 object-cover"
          />
          <div class="p-6 space-y-4">
            <h3 class="text-xl font-semibold text-gray-900">{{ project.name }}</h3>
            <p class="text-gray-600">{{ project.description }}</p>
            <div class="flex flex-wrap gap-2">
              <a 
                :href="project.demo"
                class="flex items-center space-x-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg transition-colors duration-200 text-sm"
              >
                <ExternalLinkIcon />
                <span>Demo</span>
              </a>
              <a 
                :href="project.backend"
                class="flex items-center space-x-2 bg-gray-800 hover:bg-gray-900 text-white px-4 py-2 rounded-lg transition-colors duration-200 text-sm"
              >
                <GithubIcon />
                <span>BE Code</span>
              </a>
              <a 
                :href="project.frontend"
                class="flex items-center space-x-2 bg-gray-600 hover:bg-gray-700 text-white px-4 py-2 rounded-lg transition-colors duration-200 text-sm"
              >
                <GithubIcon />
                <span>FE Code</span>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import ExternalLinkIcon from '@/components/icons/ExternalLinkIcon.vue'
import GithubIcon from '@/components/icons/GithubIcon.vue'
import BankingImg from '@/assets/images/banking-app-img.png'
import CryptrackerImg from '@/assets/images/cryptracker-ss.png'
import JournalImg from '@/assets/images/journal-app-ss.png'
import LandingImg from '@/assets/images/landing-page-img.png'
import MomentumImg from '@/assets/images/momentum-app-img.png'
import StockImg from '@/assets/images/stock-ss.png'
import TictactoeImg from '@/assets/images/tictactoe-img.png'
import IMSImg from '@/assets/images/ims-img.png'
import SharecipeImg from '@/assets/images/sharecipe-img.png'
import PortfolioImg from '@/assets/images/portfolio-img.png'


export default {
  name: 'ProjectsSection',
  components: {
    ExternalLinkIcon,
    GithubIcon
  },
  computed: {
  sortedProjects() {
    // Creates a *copy* of the projects array and reverses the copy.
    // This ensures the original 'this.projects' data is not mutated.
    return [...this.projects].reverse();
  }
},
  data() {
    return {
      projects: [
  {
    id: 1,
    name: 'Landing Page',
    description: 'A Nike sandals landing page built with HTML and CSS.',
    image: LandingImg,
    demo: 'https://exceljake.github.io/landing-page/index.html',
    backend: '#',
    frontend: 'https://github.com/exceljake/exceljake.github.io/tree/main/landing-page'
  },
  {
    id: 2,
    name: 'Momentum App',
    description: 'A Momentum Chrome Extension clone.',
    image: MomentumImg,
    demo: 'https://exceljake.github.io/momentum-app/index.html',
    backend: '#',
    frontend: 'https://github.com/exceljake/exceljake.github.io/tree/main/momentum-app'
  }, 
  {
    id: 3,
    name: 'Tic Tac Toe',
    description: 'A tic-tac-toe game which tells users whose turn it is, as well as the restart button to restart the game. Will also display winner of the game, it is built with javascript.',
    image: TictactoeImg,
    demo: 'https://exceljake.github.io/tic-tac-toe/index.html',
    backend: '#',
    frontend: 'https://github.com/exceljake/exceljake.github.io/tree/main/tic-tac-toe'
  }, 
  {
    id: 4,
    name: 'Banking App',
    description: 'A banking and budgeting app to be able to deposit, withdraw, transfer and budget daily incomes and expenses. Built with javascript.',
    image: BankingImg,
    demo: '#',
    backend: '#',
    frontend: 'https://github.com/exceljake/exceljake.github.io/tree/main/frontend-banking-app'
  },
  {
    id: 5,
    name: 'Journal App',
    description: 'TinyThoughts is a web application where a user can input all his tasks for the day.',
    image: JournalImg,
    demo: '#',
    backend: 'https://github.com/exceljake/journal-app',
    frontend: 'https://github.com/exceljake/journal-app'
  },
  {
    id: 6,
    name: 'Stock Trading App',
    description: 'Eluder Stock Trading App is a platform where users buy and sell stocks.',
    image: StockImg,
    demo: '#',
    backend: 'https://github.com/RJAA-25/Stock-Trading-App',
    frontend: 'https://github.com/RJAA-25/Stock-Trading-App'
  },
  {
    id: 7,
    name: 'Cryptocurrency Tracker App',
    description: 'Cryptracker is an application wherein a user can track of all the cryptocurrencies that he/she owns.',
    image: CryptrackerImg,
    demo: 'https://crypto-tracker-ada97.web.app/',
    backend: 'https://github.com/exceljake/cryptotracker',
    frontend: 'https://github.com/Rojeenyus/crypto_tracker'
  },
  {
    id: 8,
    name: 'Developer Portfolio',
    description: 'My Developer Portfolio built with vue.js',
    image: PortfolioImg,
    demo: 'https://edcel-jake-aquino-dev-portfolio.vercel.app/',
    backend: 'https://github.com/exceljake/vue-developer-portfolio',
    frontend: 'https://github.com/exceljake/vue-developer-portfolio'
  },
  {
    id: 9,
    name: 'Inventory Management System',
    description: 'The Bodega IMS is an inventory management system focused on warehouses of small time shops built with mySQL, vue.js, and python flask.',
    image: IMSImg,
    demo: 'https://the-bodega-ims-frontend.vercel.app/',
    backend: 'https://github.com/exceljake/the_bodega_ims_be',
    frontend: 'https://github.com/MrGreenteaa/the_bodega_ims_frontend'
  }, 
  {
    id: 10,
    name: 'ShaRecipe Organizer',
    description: 'The app where you can share recipes with everyone, built with MERN stack.',
    image: SharecipeImg,
    demo: 'https://sharecipe-organizer.vercel.app/',
    backend: 'https://github.com/exceljake/recipe-organizer-mern-be',
    frontend: 'https://github.com/exceljake/recipe-organizer-mern-fe'
  }
]

    }
  }
}
</script>