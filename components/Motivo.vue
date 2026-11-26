<!-- Motivo UFABC: três anéis em trevo + faixa diagonal (SKILL.md §3) -->
<script setup lang="ts">
const props = withDefaults(defineProps<{
  size?: number
  variante?: 'claro' | 'escuro' | 'mono'
}>(), { size: 80, variante: 'claro' })

const cores = {
  claro: { anel: 'var(--ufabc-verde)', faixa: 'var(--ufabc-amarelo)' },
  escuro: { anel: 'var(--papel)', faixa: 'var(--ufabc-amarelo)' },
  mono: { anel: 'var(--ufabc-verde-escuro)', faixa: 'var(--ufabc-verde-escuro)' },
}
const c = cores[props.variante]
</script>

<template>
  <svg class="motivo" viewBox="0 0 100 100" :width="size" :height="size" aria-hidden="true">
    <circle cx="50" cy="26" r="18" fill="none" :stroke="c.anel" stroke-width="7" />
    <circle cx="28" cy="68" r="18" fill="none" :stroke="c.anel" stroke-width="7" />
    <circle cx="72" cy="68" r="18" fill="none" :stroke="c.anel" stroke-width="7" />
    <path d="M10 30 L17 22 L74 60 L67 68 Z" :fill="c.faixa" />
  </svg>
</template>
