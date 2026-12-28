<script setup lang="ts">
const props = defineProps<{
  title: string
  unit?: string
  max?: number
  rows: { label: string; value: number; display?: string; hint?: string }[]
}>()

function width(value: number) {
  const max = props.max ?? Math.max(...props.rows.map(row => row.value), 1)
  return `${Math.max(4, (value / max) * 100)}%`
}
</script>

<template>
  <figure class="hbar">
    <figcaption>{{ title }}</figcaption>
    <div v-for="row in rows" :key="row.label" class="hbar-row">
      <div class="hbar-label">
        <span>{{ row.label }}</span>
        <small v-if="row.hint">{{ row.hint }}</small>
      </div>
      <div class="hbar-track">
        <i :style="{ width: width(row.value) }" />
      </div>
      <b>{{ row.display ?? `${row.value}${unit ?? ''}` }}</b>
    </div>
  </figure>
</template>
