<!-- Apresentador(a) (SKILL.md §5.2). Frontmatter: eyebrow, imagem, filiacao -->
<template>
  <div class="slidev-layout u apresentador">
    <div class="texto">
      <Motivo :size="96" />
      <div class="eyebrow">{{ $frontmatter.eyebrow }}</div>
      <div class="nome"><slot /></div>
      <div class="filete" />
      <div class="filiacao">{{ $frontmatter.filiacao }}</div>
    </div>
    <div class="foto">
      <img v-if="$frontmatter.imagem" :src="$frontmatter.imagem" alt="" />
      <div v-else class="placeholder">[ Retrato ]</div>
    </div>
    <Rodape institucional />
  </div>
</template>

<style scoped>
.apresentador { display: grid; grid-template-columns: 58% 42%; }
.texto { padding: 120px 96px; display: flex; flex-direction: column; justify-content: center; }
.texto .eyebrow { margin: 48px 0 20px; }
.nome :deep(h1) { font-size: 104px; line-height: 1.05; }
.nome :deep(p) { margin-top: 32px; color: var(--tinta-suave); max-width: 820px; }
.filete { margin: 48px 0 24px; }
.filiacao { font-family: var(--f-mono); font-size: 22px; letter-spacing: 0.12em; text-transform: uppercase; }
.foto { border-left: 8px solid var(--ufabc-verde); }
.foto img, .foto .placeholder { width: 100%; height: 100%; object-fit: cover; border: 0; }
</style>
