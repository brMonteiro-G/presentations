<!-- Encerramento (SKILL.md §5.10). Frontmatter: eyebrow, contato -->
<template>
  <div class="slidev-layout u verde encerramento">
    <Motivo class="gigante" :size="1100" variante="mono" />
    <div class="area">
      <div class="eyebrow">{{ $frontmatter.eyebrow }}</div>
      <div class="frase"><slot /></div>
      <div class="filete" />
      <div class="contato">{{ $frontmatter.contato }}</div>
    </div>
    <div class="logo"><img src="/images/ufabc.png" alt="UFABC" /></div>
    <Rodape />
  </div>
</template>

<style scoped>
.gigante { position: absolute; right: -300px; top: 50%; transform: translateY(-45%); }
.area { justify-content: center; width: 58%; }
.frase :deep(h1) { font-size: 128px; line-height: 1.0; }
.frase :deep(p) { margin-top: 32px; font-size: 34px; }
.filete { margin: 72px 0 28px; }
.contato { font-family: var(--f-mono); font-size: 22px; letter-spacing: .12em; text-transform: uppercase; white-space: pre-line; line-height: 1.7; }
.logo { position: absolute; left: 96px; top: 64px; background: var(--papel); padding: 12px 16px; }
.logo img { height: 72px; display: block; }
</style>
