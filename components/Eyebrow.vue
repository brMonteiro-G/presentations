<script setup lang="ts">
defineProps<{ texto?: string; variante?: 'claro' | 'escuro' }>()
</script>

<template>
  <div v-if="texto" class="eyebrow">
    <Motivo :size="26" :variante="variante ?? 'claro'" />
    <span>{{ texto }}</span>
  </div>
</template>
