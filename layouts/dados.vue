<!-- Dados / gráfico (SKILL.md §5.9). Frontmatter: eyebrow, fonte. Slot: # título + gráfico -->
<template>
  <div class="slidev-layout u dados">
    <div class="area">
      <Eyebrow :texto="$frontmatter.eyebrow" />
      <div class="corpo"><slot /></div>
      <div v-if="$frontmatter.fonte" class="fonte">Fonte: {{ $frontmatter.fonte }}</div>
    </div>
    <Rodape institucional />
  </div>
</template>

<style scoped>
.corpo { flex: 1; display: flex; flex-direction: column; gap: 40px; }
.corpo :deep(.placeholder) { flex: 1; }
.fonte { margin-top: 24px; font-family: var(--f-mono); font-size: 18px; color: var(--tinta-suave); }
</style>
