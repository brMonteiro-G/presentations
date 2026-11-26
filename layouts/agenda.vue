<!-- Agenda split escuro/creme (SKILL.md §5.3). Frontmatter: titulo, descricao. Slot: lista ordenada -->
<template>
  <div class="slidev-layout u agenda">
    <aside class="u escuro">
      <h1>{{ $frontmatter.titulo ?? 'Agenda' }}</h1>
      <p class="desc">{{ $frontmatter.descricao }}</p>
      <Motivo class="m" :size="260" variante="escuro" />
    </aside>
    <div class="lista lista-num"><slot /></div>
    <Rodape />
  </div>
</template>

<style scoped>
.agenda { display: grid; grid-template-columns: 36% 64%; }
aside { position: relative; padding: 0 96px; display: flex; flex-direction: column; justify-content: center; }
aside h1 { font-size: 104px !important; }
.desc { margin-top: 24px !important; font-size: 26px; opacity: .85 !important; }
.m { position: absolute; left: 96px; bottom: 80px; }
.lista { padding: 100px 120px 120px 96px; display: flex; flex-direction: column; justify-content: center; }
.lista :deep(li:last-child) { border-bottom-color: var(--ufabc-verde); }
</style>
