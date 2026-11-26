<!-- Impacto / abertura de seção / conclusão, fundo verde (SKILL.md §5.8). Frontmatter: eyebrow, assinatura -->
<template>
  <div class="slidev-layout u verde impacto">
    <Motivo class="gigante" :size="1100" variante="mono" />
    <div class="area">
      <div class="eyebrow">{{ $frontmatter.eyebrow }}</div>
      <div class="frase"><slot /></div>
      <div class="filete" />
      <div class="assinatura">{{ $frontmatter.assinatura ?? $slidev.configs.seminario }}</div>
    </div>
    <Rodape />
  </div>
</template>

<style scoped>
.gigante { position: absolute; right: -300px; top: 50%; transform: translateY(-45%); }
.area { justify-content: center; width: 58%; }
.frase :deep(h1) { font-size: 112px; line-height: 1.05; }
.filete { margin: 72px 0 28px; }
.assinatura { font-weight: 600; font-size: 28px; }
</style>
