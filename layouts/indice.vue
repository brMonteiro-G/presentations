<!-- Índice em duas colunas (SKILL.md §5.4). Frontmatter: eyebrow. Slot: # título + lista ordenada -->
<template>
  <div class="slidev-layout u indice">
    <div class="area">
      <Eyebrow :texto="$frontmatter.eyebrow" />
      <div class="corpo lista-num"><slot /></div>
    </div>
    <Rodape institucional />
  </div>
</template>

<style scoped>
.corpo :deep(h1) { margin-bottom: 48px; }
.corpo :deep(ol) { column-count: 2; column-gap: 96px; column-rule: 2px solid var(--linha); }
.corpo :deep(li) { break-inside: avoid; }
</style>
