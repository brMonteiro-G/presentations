<!-- Citação, fundo escuro (SKILL.md §5.7). Frontmatter: atribuicao. Slot: a citação -->
<template>
  <div class="slidev-layout u escuro citacao">
    <div class="area">
      <Motivo :size="120" variante="escuro" />
      <blockquote><slot /></blockquote>
      <div class="filete" />
      <div class="atrib">{{ $frontmatter.atribuicao }}</div>
    </div>
    <div class="vertical" />
    <Rodape />
  </div>
</template>

<style scoped>
.area { right: 560px !important; }
blockquote { margin: 64px 0 96px; padding: 0; border: 0; background: none; }
blockquote :deep(p) { font-family: var(--f-serif); font-weight: 600; font-size: 72px; line-height: 1.15; color: var(--papel); opacity: 1; }
.atrib { margin-top: 28px; font-family: var(--f-mono); font-size: 22px; letter-spacing: .12em; text-transform: uppercase; color: var(--ufabc-amarelo-suave); }
.vertical { position: absolute; right: 300px; top: 100px; bottom: 100px; width: 2px; background: var(--ufabc-amarelo-suave); opacity: .6; }
</style>
