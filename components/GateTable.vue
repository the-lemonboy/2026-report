<script setup lang="ts">
withDefaults(defineProps<{
  headers?: [string, string, string]
  rows: { name: string; value: string; note: string }[]
}>(), {
  headers: () => ['维度', '关键项', '落地说明'],
})
</script>

<template>
  <table class="gate-table">
    <thead>
      <tr>
        <th>{{ headers[0] }}</th>
        <th>{{ headers[1] }}</th>
        <th>{{ headers[2] }}</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="row in rows" :key="row.name">
        <td>{{ row.name }}</td>
        <td>{{ row.value }}</td>
        <td>{{ row.note }}</td>
      </tr>
    </tbody>
  </table>
</template>
