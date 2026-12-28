<script setup lang="ts">
defineProps<{
  items: { value: string; label: string; note?: string }[]
}>()
</script>

<template>
  <div class="kpi-strip" :style="{ gridTemplateColumns: `repeat(${items.length}, minmax(0, 1fr))` }">
    <div v-for="item in items" :key="item.label" class="kpi-item">
      <strong>{{ item.value }}</strong>
      <span>{{ item.label }}</span>
      <small v-if="item.note">{{ item.note }}</small>
    </div>
  </div>
</template>
