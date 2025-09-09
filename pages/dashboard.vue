<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Header with User Info -->
    <header class="bg-white shadow-sm sticky top-0 z-50 border-b border-gray-100">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center py-3">
          <div class="flex items-center space-x-3">
            <NuxtLink to="/" class="flex items-center space-x-3">
              <div class="w-8 h-8 bg-gradient-to-r from-pink-400 to-purple-400 rounded-full flex items-center justify-center">
                <Icon name="lucide:sparkles" class="w-5 h-5 text-white" />
              </div>
              <span class="text-xl font-bold bg-gradient-to-r from-pink-500 to-purple-500 bg-clip-text text-transparent">
                Requi レキ
              </span>
            </NuxtLink>
          </div>

          <div class="flex items-center space-x-4">
            <!-- User Menu -->
            <div class="relative">
              <button
                @click="showUserMenu = !showUserMenu"
                class="flex items-center space-x-2 text-gray-700 hover:text-pink-500 transition-colors"
              >
                <div class="w-8 h-8 bg-gradient-to-r from-pink-400 to-purple-400 rounded-full flex items-center justify-center">
                  <Icon name="lucide:user" class="w-5 h-5 text-white" />
                </div>
                <span class="font-medium">{{ displayName }}</span>
                <Icon name="lucide:chevron-down" class="w-4 h-4" />
              </button>

              <Transition
                enter-active-class="transition ease-out duration-200"
                enter-from-class="opacity-0 translate-y-1"
                enter-to-class="opacity-100 translate-y-0"
                leave-active-class="transition ease-in duration-150"
                leave-from-class="opacity-100 translate-y-0"
                leave-to-class="opacity-0 translate-y-1"
              >
                <div
                  v-show="showUserMenu"
                  class="absolute right-0 mt-2 w-56 bg-white rounded-lg shadow-xl border border-gray-100 py-2 z-50"
                >
                  <div class="px-4 py-2 border-b border-gray-100">
                    <p class="text-sm font-medium text-gray-900">{{ profile?.username }}</p>
                    <p class="text-xs text-gray-500">{{ profile?.email }}</p>
                  </div>
                  
                  <NuxtLink
                    to="/settings/profile"
                    class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50"
                  >
                    <Icon name="lucide:settings" class="w-4 h-4 inline mr-2" />
                    設定
                  </NuxtLink>
                  
                  <button
                    @click="handleLogout"
                    class="w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-red-50"
                  >
                    <Icon name="lucide:log-out" class="w-4 h-4 inline mr-2" />
                    ログアウト
                  </button>
                </div>
              </Transition>
            </div>
          </div>
        </div>
      </div>
    </header>

    <!-- Main Content -->
    <main class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <!-- Welcome Message -->
      <div class="bg-white rounded-lg shadow-sm p-6 mb-6">
        <h1 class="text-2xl font-bold text-gray-900 mb-2">
          ようこそ、{{ displayName }}さん！
        </h1>
        <p class="text-gray-600">
          アカウントタイプ: 
          <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-pink-100 text-pink-800">
            {{ profile?.account_type === 'creator' ? 'クリエイター' : 'クライアント' }}
          </span>
        </p>
      </div>

      <!-- Dashboard Content -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <!-- Stats Cards -->
        <div class="bg-white rounded-lg shadow-sm p-6">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-lg font-semibold text-gray-900">フォロワー</h2>
            <Icon name="lucide:users" class="w-5 h-5 text-gray-400" />
          </div>
          <p class="text-3xl font-bold text-pink-600">{{ profile?.follower_count || 0 }}</p>
        </div>

        <div class="bg-white rounded-lg shadow-sm p-6">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-lg font-semibold text-gray-900">フォロー中</h2>
            <Icon name="lucide:user-plus" class="w-5 h-5 text-gray-400" />
          </div>
          <p class="text-3xl font-bold text-purple-600">{{ profile?.following_count || 0 }}</p>
        </div>

        <div class="bg-white rounded-lg shadow-sm p-6">
          <div class="flex items-center justify-between mb-4">
            <h2 class="text-lg font-semibold text-gray-900">登録日</h2>
            <Icon name="lucide:calendar" class="w-5 h-5 text-gray-400" />
          </div>
          <p class="text-lg font-medium text-gray-700">
            {{ formatDate(profile?.created_at) }}
          </p>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Middleware: 認証必須
definePageMeta({
  middleware: 'auth'
})

const { logout, profile, displayName } = useSupabaseAuth()

// UI state
const showUserMenu = ref(false)

// Methods
const handleLogout = async () => {
  await logout()
}

const formatDate = (dateString) => {
  if (!dateString) return '-'
  const date = new Date(dateString)
  return date.toLocaleDateString('ja-JP', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
}

// 外部クリックでメニューを閉じる
onMounted(() => {
  const handleClickOutside = (event) => {
    if (!event.target.closest('.user-menu-container')) {
      showUserMenu.value = false
    }
  }
  document.addEventListener('click', handleClickOutside)

  onUnmounted(() => {
    document.removeEventListener('click', handleClickOutside)
  })
})
</script>