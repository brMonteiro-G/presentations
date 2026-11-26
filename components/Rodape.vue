<!-- Rodapé institucional + paginação (SKILL.md §4) -->
<script setup lang="ts">
defineProps<{ institucional?: boolean }>()
</script>

<template>
  <footer class="rodape">
    <span v-if="institucional" class="inst">UFABC · {{ $slidev.configs.seminario }}</span>
    <span class="pag">{{ $nav.currentPage }} / {{ $nav.total }}</span>
  </footer>
</template>

<style scoped>
.rodape {
  position: absolute;
  left: var(--margem-x);
  right: 48px;
  bottom: 40px;
  display: flex;
  align-items: center;
  font-size: 18px;
  color: var(--tinta-suave);
  z-index: 5;
}
.pag {
  margin-left: auto;
  padding: 6px 18px;
  border-radius: 999px;
  background: color-mix(in srgb, var(--tinta-suave) 80%, transparent);
  color: var(--papel);
  font-weight: 600;
  font-size: 20px;
}
</style>
