<!-- pages/sendemail.vue -->
<template>
  <div class="min-h-screen bg-gradient-to-br from-pink-50 via-purple-50 to-blue-50">
    <!-- Header -->
    <header class="bg-white/70 backdrop-blur-sm shadow-sm sticky top-0 z-50 border-b border-gray-100">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center py-3">
          <NuxtLink to="/" class="flex items-center space-x-3">
            <div class="w-8 h-8 bg-gradient-to-r from-pink-400 to-purple-400 rounded-full flex items-center justify-center">
              <Icon name="lucide:sparkles" class="w-5 h-5 text-white" />
            </div>
            <span class="text-xl font-bold bg-gradient-to-r from-pink-500 to-purple-500 bg-clip-text text-transparent">
              Requi レキ
            </span>
          </NuxtLink>
          
          <div class="flex items-center space-x-4">
            <NuxtLink 
              to="/login"
              class="text-pink-600 hover:text-pink-700 font-medium transition-colors"
            >
              ログインに戻る
            </NuxtLink>
          </div>
        </div>
      </div>
    </header>

    <!-- Reset Password Form -->
    <div class="flex min-h-[calc(100vh-64px)] items-center justify-center py-12 px-4 sm:px-6 lg:px-8">
      <div class="w-full max-w-md">
        <!-- Title -->
        <div class="text-center mb-8">
          <div class="w-16 h-16 bg-gradient-to-r from-pink-400 to-purple-400 rounded-full flex items-center justify-center mx-auto mb-4">
            <Icon name="lucide:mail" class="w-8 h-8 text-white" />
          </div>
          <h1 class="text-3xl font-bold text-gray-900 mb-2">
            パスワードのリセット
          </h1>
          <p class="text-gray-600">
            登録したメールアドレスを入力してください
          </p>
        </div>

        <!-- Form Card -->
        <div class="bg-white rounded-2xl shadow-xl p-8">
          <form @submit.prevent="handleSendEmail" class="space-y-6">
            <!-- Email Input -->
            <div>
              <label for="email" class="block text-sm font-medium text-gray-700 mb-1">
                メールアドレス
              </label>
              <div class="relative">
                <Icon name="lucide:mail" class="absolute left-3 top-1/2 transform -translate-y-1/2 w-5 h-5 text-gray-400" />
                <input
                  id="email"
                  v-model="email"
                  type="email"
                  required
                  placeholder="you@example.com"
                  :disabled="isSubmitting || emailSent"
                  class="w-full pl-10 pr-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent disabled:bg-gray-50 disabled:cursor-not-allowed"
                />
              </div>
              <p class="mt-2 text-xs text-gray-500">
                アカウントに登録されているメールアドレスに、パスワードリセット用のリンクを送信します。
              </p>
            </div>

            <!-- Error Message -->
            <Transition
              enter-active-class="transition ease-out duration-200"
              enter-from-class="opacity-0 -translate-y-1"
              enter-to-class="opacity-100 translate-y-0"
              leave-active-class="transition ease-in duration-150"
              leave-from-class="opacity-100 translate-y-0"
              leave-to-class="opacity-0 -translate-y-1"
            >
              <div v-if="errorMessage" class="bg-red-50 border border-red-200 text-red-600 px-4 py-3 rounded-lg text-sm">
                <div class="flex items-center">
                  <Icon name="lucide:alert-circle" class="w-4 h-4 mr-2" />
                  {{ errorMessage }}
                </div>
              </div>
            </Transition>

            <!-- Success Message -->
            <Transition
              enter-active-class="transition ease-out duration-200"
              enter-from-class="opacity-0 -translate-y-1"
              enter-to-class="opacity-100 translate-y-0"
              leave-active-class="transition ease-in duration-150"
              leave-from-class="opacity-100 translate-y-0"
              leave-to-class="opacity-0 -translate-y-1"
            >
              <div v-if="emailSent" class="bg-green-50 border border-green-200 text-green-600 px-4 py-3 rounded-lg text-sm">
                <div class="flex items-center">
                  <Icon name="lucide:check-circle" class="w-4 h-4 mr-2" />
                  リセットメールを送信しました
                </div>
                <p class="mt-2 text-xs">
                  {{ email }} にパスワードリセット用のリンクを送信しました。メールをご確認ください。
                </p>
              </div>
            </Transition>

            <!-- Submit Button -->
            <div>
              <button
                type="submit"
                :disabled="isSubmitting || !email || emailSent"
                class="w-full bg-gradient-to-r from-pink-400 to-purple-400 text-white py-3 px-4 rounded-lg font-medium hover:shadow-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed"
              >
                <span v-if="!isSubmitting && !emailSent">リセットメールを送信</span>
                <span v-else-if="isSubmitting" class="flex items-center justify-center">
                  <Icon name="lucide:loader-2" class="w-5 h-5 mr-2 animate-spin" />
                  送信中...
                </span>
                <span v-else class="flex items-center justify-center">
                  <Icon name="lucide:check" class="w-5 h-5 mr-2" />
                  送信完了
                </span>
              </button>
            </div>

            <!-- Additional Actions -->
            <div v-if="emailSent" class="space-y-3">
              <button
                type="button"
                @click="resendEmail"
                :disabled="resendCooldown > 0"
                class="w-full text-pink-600 hover:text-pink-700 font-medium disabled:text-gray-400 disabled:cursor-not-allowed"
              >
                <span v-if="resendCooldown > 0">
                  再送信可能まで {{ resendCooldown }} 秒
                </span>
                <span v-else>
                  メールを再送信
                </span>
              </button>
            </div>
          </form>
        </div>

        <!-- Help Text -->
        <div class="mt-8 bg-white/70 backdrop-blur-sm rounded-lg p-4">
          <div class="space-y-2 text-sm text-gray-600">
            <div class="flex items-start">
              <Icon name="lucide:info" class="w-4 h-4 mr-2 mt-0.5 flex-shrink-0" />
              <p>メールが届かない場合は、迷惑メールフォルダをご確認ください。</p>
            </div>
            <div class="flex items-start">
              <Icon name="lucide:clock" class="w-4 h-4 mr-2 mt-0.5 flex-shrink-0" />
              <p>リセットリンクの有効期限は24時間です。</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onUnmounted } from 'vue'

const { resetPassword } = useAuth()

// Form data
const email = ref('')

// UI state
const isSubmitting = ref(false)
const emailSent = ref(false)
const errorMessage = ref('')
const resendCooldown = ref(0)

// Timer for resend cooldown
let cooldownInterval: NodeJS.Timeout | null = null

// Methods
const handleSendEmail = async () => {
  if (!email.value || emailSent.value) return
  
  errorMessage.value = ''
  isSubmitting.value = true
  
  const result = await resetPassword(email.value)
  
  if (result.success) {
    emailSent.value = true
    startResendCooldown()
  } else {
    errorMessage.value = result.error || 'メール送信に失敗しました。メールアドレスをご確認ください。'
  }
  
  isSubmitting.value = false
}

const resendEmail = async () => {
  if (resendCooldown.value > 0) return
  
  emailSent.value = false
  errorMessage.value = ''
  await handleSendEmail()
}

const startResendCooldown = () => {
  resendCooldown.value = 60 // 60秒のクールダウン
  
  cooldownInterval = setInterval(() => {
    resendCooldown.value--
    if (resendCooldown.value <= 0 && cooldownInterval) {
      clearInterval(cooldownInterval)
      cooldownInterval = null
    }
  }, 1000)
}

// Cleanup on unmount
onUnmounted(() => {
  if (cooldownInterval) {
    clearInterval(cooldownInterval)
  }
})
</script>

<style scoped>
.bg-clip-text {
  -webkit-background-clip: text;
  background-clip: text;
}
</style>