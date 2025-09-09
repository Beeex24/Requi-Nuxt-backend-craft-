<!-- pages/logout.vue -->
<template>
  <div class="min-h-screen bg-gradient-to-br from-pink-50 via-purple-50 to-blue-50 flex items-center justify-center">
    <div class="text-center">
      <!-- Loading Spinner -->
      <div class="w-16 h-16 bg-white rounded-full flex items-center justify-center mx-auto mb-4 shadow-lg">
        <Icon name="lucide:loader-2" class="w-8 h-8 text-pink-500 animate-spin" />
      </div>
      
      <h1 class="text-2xl font-bold text-gray-900 mb-2">
        ログアウト中...
      </h1>
      
      <p class="text-gray-600">
        しばらくお待ちください
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'
import { useRouter } from 'vue-router'

const { signOut } = useAuth()
const router = useRouter()

// Automatically sign out when the page loads
onMounted(async () => {
  try {
    await signOut()
    
    // Small delay for better UX
    setTimeout(() => {
      router.push('/')
    }, 500)
  } catch (error) {
    console.error('Logout error:', error)
    // Even if there's an error, redirect to home
    router.push('/')
  }
})
</script>