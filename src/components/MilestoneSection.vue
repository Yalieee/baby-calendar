<script setup>
import { computed } from 'vue'

const props = defineProps({
  milestones: {
    type: Array,
    default: () => [],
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

const DOMAIN_ORDER = ['粗大動作', '精細動作', '語言', '認知', '社交情緒']

const groupedMilestones = computed(() => {
  const groups = []
  for (const domain of DOMAIN_ORDER) {
    const items = props.milestones.filter((milestone) => milestone.domain === domain)
    if (items.length) {
      groups.push({ domain, items })
    }
  }
  const other = props.milestones.filter((milestone) => !DOMAIN_ORDER.includes(milestone.domain))
  if (other.length) {
    groups.push({ domain: '其他', items: other })
  }
  return groups
})

function isHighlightedMilestone(milestone) {
  return props.highlightedText && milestone.skill === props.highlightedText
}
</script>

<template>
  <v-card
    class="milestone-section"
    :class="{ 'milestone-section--highlighted': highlighted }"
    elevation="0"
    border
  >
    <v-card-item>
      <template #prepend>
        <v-avatar color="indigo" variant="tonal" size="40">
          <v-icon icon="mdi-timeline" />
        </v-avatar>
      </template>
      <v-card-title class="text-subtitle-1 font-weight-bold">成長里程碑</v-card-title>
    </v-card-item>
    <v-card-text>
      <div v-if="groupedMilestones.length" class="milestone-groups">
        <div
          v-for="group in groupedMilestones"
          :key="group.domain"
          class="milestone-group"
        >
          <v-chip color="indigo" size="small" variant="tonal">
            {{ group.domain }}
          </v-chip>
          <ul class="milestone-list">
            <li
              v-for="(milestone, index) in group.items"
              :key="index"
              :class="{ 'milestone-list__item--highlighted': isHighlightedMilestone(milestone) }"
            >
              <p class="milestone-skill">{{ milestone.skill }}</p>
              <p v-if="milestone.note" class="milestone-note">
                約 {{ milestone.typical_by_month }} 個月前：{{ milestone.note }}
              </p>
            </li>
          </ul>
        </div>
      </div>
      <p v-else class="text-medium-emphasis mb-0">本月暫無相關內容。</p>
      <p class="milestone-footnote text-medium-emphasis">
        「約 X 個月前」是指約 75% 的孩子在這個月齡前會做到，不是平均月齡，也不是死線；每個孩子的步調都不同。
      </p>
    </v-card-text>
  </v-card>
</template>

<style scoped>
.milestone-section {
  text-align: left;
  transition: box-shadow 0.3s ease;
}

.milestone-section--highlighted {
  box-shadow: 0 0 0 2px rgba(var(--v-theme-primary), 0.45);
}

.milestone-groups {
  display: grid;
  gap: 16px;
}

.milestone-group {
  display: grid;
  gap: 8px;
  align-content: start;
}

.milestone-list {
  margin: 0;
  padding-left: 1.1rem;
  display: grid;
  gap: 10px;
  line-height: 1.6;
}

.milestone-list__item--highlighted {
  padding: 2px 4px;
  margin-left: -4px;
  border-radius: 6px;
  background: rgba(var(--v-theme-primary), 0.12);
  font-weight: 600;
}

.milestone-skill {
  margin: 0;
}

.milestone-note {
  margin: 2px 0 0;
  font-size: 0.8125rem;
  color: rgba(var(--v-theme-on-surface), 0.7);
  line-height: 1.5;
}

.milestone-footnote {
  margin: 16px 0 0;
  font-size: 0.8125rem;
  line-height: 1.6;
}
</style>
