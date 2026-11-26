<script setup lang="ts">
defineProps<{ titulo: string }>()
</script>

<template>
  <div class="card">
    <Motivo :size="72" />
    <h3>{{ titulo }}</h3>
    <div class="corpo"><slot /></div>
  </div>
</template>

<style scoped>
.card {
  background: var(--creme-card);
  border-top: 6px solid var(--ufabc-verde);
  padding: 44px 40px;
  display: flex;
  flex-direction: column;
  gap: 28px;
}
.corpo {
  font-size: 26px;
  color: var(--tinta-suave);
}
</style>
