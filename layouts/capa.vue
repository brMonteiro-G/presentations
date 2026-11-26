<!-- Capa split com foto (SKILL.md §5.1). Frontmatter: eyebrow, imagem, local, data -->
<template>
  <div class="slidev-layout u capa">
    <div class="texto">
      <Motivo :size="96" />
      <div class="eyebrow">{{ $frontmatter.eyebrow }}</div>
      <div class="titulo"><slot /></div>
      <div class="meta">
        <div>{{ $frontmatter.local }}</div>
        <div>{{ $frontmatter.data }}</div>
      </div>
      <img class="logo" src="/images/ufabc.png" alt="UFABC" />
    </div>
    <div class="foto">
      <img v-if="$frontmatter.imagem" :src="$frontmatter.imagem" alt="" />
      <div v-else class="placeholder">[ Foto ]</div>
    </div>
    <Rodape />
  </div>
</template>

<style scoped>
.capa { display: grid; grid-template-columns: 50% 50%; }
.texto {
  position: relative;
  padding: 120px 96px 80px;
  display: flex;
  flex-direction: column;
}
.texto .eyebrow { margin: 48px 0 20px; }
.titulo :deep(h1) { font-size: 136px; line-height: 1.0; }
.titulo :deep(p) { margin-top: 48px; font-size: 32px; color: var(--tinta-suave); max-width: 720px; }
.meta {
  margin-top: auto;
  font-family: var(--f-mono);
  font-size: 22px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}
.logo { position: absolute; right: 64px; bottom: 80px; height: 90px; }
.foto { border-left: 8px solid var(--ufabc-verde); }
.foto img, .foto .placeholder { width: 100%; height: 100%; object-fit: cover; border: 0; }
</style>
