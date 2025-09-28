<template>
  <div class="fixed bottom-6 right-6">
    <button
      @click="$emit('scroll-to', 'about')"
      class="bg-gray-800 hover:bg-gray-900 text-white p-3 rounded-full shadow-lg transition-all duration-300 hover:scale-110"
    >
      <ChevronUpIcon />
    </button>
  </div>
</template>

<script>
import ChevronUpIcon from '@/components/icons/ChevronUpIcon.vue'

export default {
  name: 'ScrollButton',
  components: {
    ChevronUpIcon
  },
  emits: ['scroll-to']
}
</script>