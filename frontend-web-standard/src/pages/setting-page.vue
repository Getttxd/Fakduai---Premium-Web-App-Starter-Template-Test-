<script setup lang="ts">
import { useSEO } from '@/composables/useSEO'
import type { ThemeSwitcherTheme } from '@layouts/types'

// Configure SEO for this page
useSEO({
  title: 'Settings - Admin Dashboard',
  description: 'Manage your application settings, preferences, and configuration options.',
  keywords: ['settings', 'preferences', 'configuration', 'admin', 'dashboard'],
})
const themes: ThemeSwitcherTheme[] = [
  {
    name: 'system',
    icon: 'ri-macbook-line',
  },
  {
    name: 'light',
    icon: 'ri-sun-line',
  },
  {
    name: 'dark',
    icon: 'ri-moon-clear-line',
  },
]

const formData = reactive({
  appName: 'Fakduai Dashboard',
  theme: 'light',
  language: 'en',
  emailNotifications: true,
  pushNotifications: false,
  darkMode: false,
})

const saveSettings = async () => {
  // Add your save logic here
  console.log('Saving settings:', formData)
}
</script>

<template>
  <div class="settings-page">
    <!-- Header Section -->
    <div class="mb-6">
      <h1 class="text-3xl font-bold">Settings</h1>
      <p class="text-gray-600">Manage your application settings and preferences</p>
    </div>

    <!-- Settings Card -->
    <VCard class="mb-6">
      <VCardTitle>General Settings</VCardTitle>
      <VDivider />
      <VCardText class="pt-6">
        <div class="space-y-6">
         
          <!-- Theme Selection -->
          <div>
            <label class="block text-sm font-medium mb-2">Theme</label>
            <VSelect
              v-model="formData.theme"
              :items="['light', 'dark', 'System']"
              outlined
              dense
            />
            
          </div>

          <!-- Language Selection -->
          <div>
            <label class="block text-sm font-medium mb-2">Language</label>
            <VSelect
              v-model="formData.language"
              :items="['en', 'th', 'es']"
              outlined
              dense
            />
          </div>
        </div>
      </VCardText>
    </VCard>

    <!-- Actions -->
    <div >
      <VBtn
        color="primary"
        @click="saveSettings"
      >
        Save Settings
      </VBtn>
      <VBtn
        variant="outlined"
        to="/"
      >
        Cancel
      </VBtn>
    </div>
  </div>
</template>

<style scoped>
.settings-page {
  padding: 1.5rem;
}

.space-y-4 > div + div {
  margin-top: 1rem;
}

.space-y-6 > div + div {
  margin-top: 1.5rem;
}
</style>