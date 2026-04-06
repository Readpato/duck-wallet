<script setup lang="ts">
import type { ToasterProps } from '@nuxt/ui'

const toaster: ToasterProps = { position: 'top-right' }
</script>

<template>
  <UApp :toaster>
    <NuxtPage class="page" />
  </UApp>
</template>

<style scoped>
.page {
  min-height: 100vh;
  min-height: 100dvh;
}
</style>
