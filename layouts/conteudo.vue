<!-- Conteúdo + destaque (SKILL.md §5.5). Frontmatter: eyebrow. Slots: default (título + bullets), ::destaque:: -->
<template>
  <div class="slidev-layout u conteudo">
    <div class="area">
      <Eyebrow :texto="$frontmatter.eyebrow" />
      <div class="grid" :class="{ sem: !$slots.destaque }">
        <div class="principal"><slot /></div>
        <div v-if="$slots.destaque" class="destaque">
          <Motivo :size="88" />
          <slot name="destaque" />
        </div>
      </div>
    </div>
    <Rodape institucional />
  </div>
</template>

<style scoped>
.grid { flex: 1; display: grid; grid-template-columns: 62% 38%; }
.grid.sem { grid-template-columns: 1fr; }
.principal :deep(h1) { margin-bottom: 48px; }
.destaque {
  border-left: 3px solid var(--ufabc-verde);
  padding: 140px 0 0 56px;
  display: flex;
  flex-direction: column;
  gap: 32px;
}
.destaque :deep(p) { font-family: var(--f-serif); font-weight: 700; font-size: 48px; line-height: 1.15; }
</style>
