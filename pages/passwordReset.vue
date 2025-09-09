<!-- pages/passwordReset.vue -->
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
        </div>
      </div>
    </header>

    <!-- Password Reset Form -->
    <div class="flex min-h-[calc(100vh-64px)] items-center justify-center py-12 px-4 sm:px-6 lg:px-8">
      <div class="w-full max-w-md">
        <!-- Title -->
        <div class="text-center mb-8">
          <div class="w-16 h-16 bg-gradient-to-r from-pink-400 to-purple-400 rounded-full flex items-center justify-center mx-auto mb-4">
            <Icon name="lucide:key" class="w-8 h-8 text-white" />
          </div>
          <h1 class="text-3xl font-bold text-gray-900 mb-2">
            新しいパスワードを設定
          </h1>
          <p class="text-gray-600">
            セキュアな新しいパスワードを入力してください
          </p>
        </div>

        <!-- Form Card -->
        <div class="bg-white rounded-2xl shadow-xl p-8">
          <form @submit.prevent="handleResetPassword" class="space-y-6">
            <!-- New Password -->
            <div>
              <label for="password" class="block text-sm font-medium text-gray-700 mb-1">
                新しいパスワード
              </label>
              <div class="relative">
                <Icon name="lucide:lock" class="absolute left-3 top-1/2 transform -translate-y-1/2 w-5 h-5 text-gray-400" />
                <input
                  id="password"
                  v-model="password"
                  :type="showPassword ? 'text' : 'password'"
                  required
                  placeholder="8文字以上"
                  class="w-full pl-10 pr-10 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
                />
                <button
                  type="button"
                  @click="showPassword = !showPassword"
                  class="absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-gray-600"
                >
                  <Icon :name="showPassword ? 'lucide:eye-off' : 'lucide:eye'" class="w-5 h-5" />
                </button>
              </div>
            </div>

            <!-- Confirm Password -->
            <div>
              <label for="confirmPassword" class="block text-sm font-medium text-gray-700 mb-1">
                パスワードの確認
              </label>
              <div class="relative">
                <Icon name="lucide:lock" class="absolute left-3 top-1/2 transform -translate-y-1/2 w-5 h-5 text-gray-400" />
                <input
                  id="confirmPassword"
                  v-model="confirmPassword"
                  :type="showConfirmPassword ? 'text' : 'password'"
                  required
                  placeholder="パスワードを再入力"
                  class="w-full pl-10 pr-10 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-500 focus:border-transparent"
                />
                <button
                  type="button"
                  @click="showConfirmPassword = !showConfirmPassword"
                  class="absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-gray-600"
                >
                  <Icon :name="showConfirmPassword ? 'lucide:eye-off' : 'lucide:eye'" class="w-5 h-5" />
                </button>
              </div>
              <p v-if="confirmPassword && password !== confirmPassword" class="mt-1 text-sm text-red-600">
                パスワードが一致しません
              </p>
            </div>

            <!-- Password Strength Indicator -->
            <div>
              <div class="flex items-center space-x-2 mb-2">
                <div class="flex-1 bg-gray-200 rounded-full h-2">
                  <div 
                    :class="`h-2 rounded-full transition-all ${passwordStrengthClass}`"
                    :style="{ width: `${passwordStrength}%` }"
                  ></div>
                </div>
                <span class="text-xs text-gray-500">{{ passwordStrengthText }}</span>
              </div>
              <ul class="space-y-1 text-xs text-gray-500">
                <li class="flex items-center">
                  <Icon 
                    :name="password.length >= 8 ? 'lucide:check-circle' : 'lucide:circle'" 
                    :class="password.length >= 8 ? 'text-green-500' : 'text-gray-400'"
                    class="w-3 h-3 mr-2" 
                  />
                  8文字以上
                </li>
                <li class="flex items-center">
                  <Icon 
                    :name="hasUpperAndLower ? 'lucide:check-circle' : 'lucide:circle'" 
                    :class="hasUpperAndLower ? 'text-green-500' : 'text-gray-400'"
                    class="w-3 h-3 mr-2" 
                  />
                  大文字と小文字を含む
                </li>
                <li class="flex items-center">
                  <Icon 
                    :name="hasNumber ? 'lucide:check-circle' : 'lucide:circle'" 
                    :class="hasNumber ? 'text-green-500' : 'text-gray-400'"
                    class="w-3 h-3 mr-2" 
                  />
                  数字を含む
                </li>
                <li class="flex items-center">
                  <Icon 
                    :name="hasSpecial ? 'lucide:check-circle' : 'lucide:circle'" 
                    :class="hasSpecial ? 'text-green-500' : 'text-gray-400'"
                    class="w-3 h-3 mr-2" 
                  />
                  特殊文字を含む（推奨）
                </li>
              </ul>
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

            <!-- Submit Button -->
            <div>
              <button
                type="submit"
                :disabled="isSubmitting || !isFormValid"
                class="w-full bg-gradient-to-r from-pink-400 to-purple-400 text-white py-3 px-4 rounded-lg font-medium hover:shadow-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed"
              >
                <span v-if="!isSubmitting">パスワードをリセット</span>
                <span v-else class="flex items-center justify-center">
                  <Icon name="lucide:loader-2" class="w-5 h-5 mr-2 animate-spin" />
                  処理中...
                </span>
              </button>
            </div>
          </form>
        </div>

        <!-- Help Text -->
        <div class="mt-8 text-center">
          <p class="text-sm text-gray-600">
            問題が解決しない場合は
            <NuxtLink to="/contact" class="text-pink-600 hover:text-pink-700 underline">
              サポートまでお問い合わせください
            </NuxtLink>
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'

const { updatePassword } = useAuth()
const router = useRouter()

// Form data
const password = ref('')
const confirmPassword = ref('')

// UI state
const showPassword = ref(false)
const showConfirmPassword = ref(false)
const isSubmitting = ref(false)
const errorMessage = ref('')

// Password validation
const hasUpperAndLower = computed(() => 
  /[a-z]/.test(password.value) && /[A-Z]/.test(password.value)
)

const hasNumber = computed(() => /[0-9]/.test(password.value))

const hasSpecial = computed(() => /[^A-Za-z0-9]/.test(password.value))

// Password strength calculation
const passwordStrength = computed(() => {
  if (!password.value) return 0
  
  let strength = 0
  if (password.value.length >= 8) strength += 25
  if (password.value.length >= 12) strength += 25
  if (hasUpperAndLower.value) strength += 25
  if (hasNumber.value) strength += 12.5
  if (hasSpecial.value) strength += 12.5
  
  return Math.min(100, strength)
})

const passwordStrengthClass = computed(() => {
  const strength = passwordStrength.value
  if (strength < 33) return 'bg-red-500'
  if (strength < 67) return 'bg-yellow-500'
  return 'bg-green-500'
})

const passwordStrengthText = computed(() => {
  const strength = passwordStrength.value
  if (strength < 33) return '弱い'
  if (strength < 67) return '普通'
  return '強い'
})

// Form validation
const isFormValid = computed(() => {
  return (
    password.value.length >= 8 &&
    password.value === confirmPassword.value &&
    hasUpperAndLower.value &&
    hasNumber.value
  )
})

// Check if the page was accessed via a valid reset link
onMounted(() => {
  // Supabase will automatically handle the access token from the email link
  // If there's no valid token, we should redirect to the login page
  const hashParams = new URLSearchParams(window.location.hash.substring(1))
  const accessToken = hashParams.get('access_token')
  
  if (!accessToken) {
    // No valid reset token, redirect to send email page
    router.push('/sendemail')
  }
})

// Methods
const handleResetPassword = async () => {
  if (!isFormValid.value) return
  
  errorMessage.value = ''
  isSubmitting.value = true
  
  try {
    const result = await updatePassword(password.value)
    
    if (result.success) {
      // Redirect to login with success message
      await router.push('/login?message=password_reset')
    } else {
      errorMessage.value = result.error || 'パスワードのリセットに失敗しました'
    }
  } catch (error: any) {
    console.error('Password reset error:', error)
    errorMessage.value = 'パスワードのリセットに失敗しました。もう一度お試しください。'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
.bg-clip-text {
  -webkit-background-clip: text;
  background-clip: text;
}
</style>