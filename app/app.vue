<script setup lang="ts">
import type { ToasterProps } from '@nuxt/ui'

const toaster: ToasterProps = { position: 'top-right' }
</script>

<template>
  <UApp :toaster>
    <NuxtPage />
  </UApp>
</template>
