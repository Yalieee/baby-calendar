<script setup>
const props = defineProps({
  redFlag: {
    type: String,
    default: '',
  },
  highlighted: {
    type: Boolean,
    default: false,
  },
  highlightedText: {
    type: String,
    default: '',
  },
})

function isHighlighted() {
  return props.highlightedText && props.redFlag === props.highlightedText
}
</script>

<template>
  <v-card
    class="red-flag-section"
    :class="{
      'red-flag-section--highlighted': highlighted || isHighlighted(),
    }"
    elevation="0"
    border
  >
    <v-card-item>
      <template #prepend>
        <v-avatar color="error" variant="tonal" size="40">
          <v-icon icon="mdi-alert-octagon-outline" />
        </v-avatar>
      </template>
      <v-card-title class="text-subtitle-1 font-weight-bold">就醫警訊</v-card-title>
    </v-card-item>
    <v-card-text>
      <p v-if="redFlag" class="red-flag-text mb-0">{{ redFlag }}</p>
      <p v-else class="text-medium-emphasis mb-0">本月暫無相關內容。</p>
      <p class="red-flag-footnote text-medium-emphasis">
        內容為參考資訊，不是醫療診斷；個別差異很大，有疑問請問小兒科醫師。
      </p>
    </v-card-text>
  </v-card>
</template>

<style scoped>
.red-flag-section {
  text-align: left;
  border-color: rgba(var(--v-theme-error), 0.4);
  transition: box-shadow 0.3s ease;
}

.red-flag-section--highlighted {
  box-shadow: 0 0 0 2px rgba(var(--v-theme-primary), 0.45);
}

.red-flag-text {
  line-height: 1.6;
  font-weight: 600;
}

.red-flag-footnote {
  margin: 12px 0 0;
  font-size: 0.8125rem;
  line-height: 1.6;
}
</style>
