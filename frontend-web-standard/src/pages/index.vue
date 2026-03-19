<script setup lang="ts">
import { useSEO } from '@/composables/useSEO'

// Configure SEO for this page
useSEO({
  title: 'Home',
  description: 'Welcome to Fakduai - A modern Vue 3 + Vuetify admin template. Everything you need to build your next big thing starts here.',
  keywords: ['home', 'dashboard', 'admin panel', 'vue3'],
  // image: '/images/home-og.png', // Optional: custom OG image for this page
})
</script>

<template>
  <div>
    <VCard class="mb-6" title="Welcome to Fakduai Template! 🚀">
      <VCardText>Everything you need to build your next big thing starts here.</VCardText>
      <VCardText>
        Ready to customize? Start by editing the theme settings in <code>themeConfig.ts</code> and explore the pre-built
        components to accelerate your development.
      </VCardText>
    </VCard>

    <VCard title="Want to integrate JWT? 🔒">
      <VCardText>We carefully crafted JWT flow so you can implement JWT with ease and with minimum efforts.</VCardText>
      <VCardText>Please read our JWT Documentation to get more out of JWT authentication.</VCardText>
    </VCard>
  </div>
</template>
