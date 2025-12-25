<script setup>
import { ref, onMounted } from 'vue'

// Control showing message
const showMessage = ref(false)

// Christmas message
const christmasMessage = `
🎄 Merry Christmas! 🎁

Dear friends and family,

May your heart be filled with joy, your home with laughter, and your days with warmth and love this Christmas. ✨

As we celebrate this magical season, I want to send each of you a special gift not just in presents, but in memories, smiles, and moments that make life truly wonderful. May the new year bring you endless happiness, good health, and all the dreams you hope for. 

Thank you for being a part of my life. I'm so grateful for every smile, every laugh, and every shared moment. Let's make this holiday season unforgettable! ❄️☃️

With all my love,
iamjohnelly ✨

🎅🎄🎁❄️🎉
`

// Play audio and show message
function revealMessage() {
  showMessage.value = true

  // Play jingle
  const audio = new Audio('/jingle.mp3') // place jingle.mp3 in public folder
  audio.play()
}

// Optional: snowflakes generation
const snowflakes = ref([])

onMounted(() => {
  for (let i = 0; i < 50; i++) {
    snowflakes.value.push({
      id: i,
      left: Math.random() * 100,
      delay: Math.random() * 5
    })
  }
})
</script>

<template>
  <div class="relative min-h-screen mt-3 rounded-t-4xl bg-linear-to-b from-blue-300 to-white overflow-hidden flex flex-col items-center justify-center p-6">
    
    <!-- Snowflakes -->
    <div v-for="flake in snowflakes" :key="flake.id" 
         class="absolute text-white text-xl animate-fall" 
         :style="{ left: flake.left + 'vw', animationDelay: flake.delay + 's' }">
      ❄️
    </div>

    <!-- Gift Button -->
    <button
      class="bg-red-600 text-white px-6 py-3 rounded-full shadow-lg hover:scale-105 transition-transform animate-bounce z-10"
      @click="revealMessage"
    >
      Click for your Christmas Gift! 🎁
    </button>

    <!-- Christmas Message -->
    <div v-if="showMessage" 
         class="mt-8 bg-white/80 p-6 rounded-lg shadow-lg max-w-xl text-center text-gray-800 text-lg animate-fade-in whitespace-pre-line z-10">
      {{ christmasMessage }}
    </div>
  </div>
</template>

<style scoped>
@keyframes fall {
  0% { transform: translateY(-10px); opacity: 0; }
  50% { opacity: 1; }
  100% { transform: translateY(110vh); opacity: 0; }
}

.animate-fall {
  animation: fall 8s linear infinite;
}

@keyframes fadeIn {
  0% { opacity: 0; transform: translateY(-20px); }
  100% { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 2s ease forwards;
}
</style>
