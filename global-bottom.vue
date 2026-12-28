<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const { currentPage, total, currentSlideRoute } = useNav()

const hideFooter = computed(() => {
  const fm = currentSlideRoute.value?.meta?.slide?.frontmatter as Record<string, unknown> | undefined
  return Boolean(fm?.hideFooter) || currentPage.value === 1 || currentPage.value === total.value
})

const pageLabel = computed(() => {
  const cur = String(currentPage.value).padStart(2, '0')
  const all = String(total.value).padStart(2, '0')
  return `${cur} / ${all}`
})
</script>

<template>
  <footer v-if="!hideFooter" class="slide-footer">
    <span class="slide-footer-left">CamThink · 研发中心 · 2026 年终工作汇报 · 郑凌鹏</span>
    <span class="slide-footer-right">{{ pageLabel }}</span>
  </footer>
</template>
