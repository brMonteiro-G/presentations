<!-- Três cards (SKILL.md §5.6). Frontmatter: eyebrow. Slot: # título + <Card> x3 -->
<template>
  <div class="slidev-layout u cards">
    <div class="area">
      <Eyebrow :texto="$frontmatter.eyebrow" />
      <div class="corpo"><slot /></div>
    </div>
    <Rodape institucional />
  </div>
</template>

<style scoped>
.corpo { flex: 1; display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: auto 1fr; column-gap: 56px; }
.corpo :deep(h1) { grid-column: 1 / -1; margin-bottom: 56px; }
</style>
