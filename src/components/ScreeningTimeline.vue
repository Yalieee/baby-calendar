<script setup>
import { computed, ref } from 'vue'

const props = defineProps({
  timeline: {
    type: Object,
    default: null,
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

const KIND_COLORS = {
  預防保健: '#00897b',
  發展篩檢: '#3949ab',
  自閉症篩檢: '#8e24aa',
  法定健診: '#e64a19',
  任意健診: '#78909c',
}

const SCALE_MARKS = [0, 6, 12, 18, 24]

const selected = ref(null)

const lanes = computed(() => props.timeline?.lanes ?? [])

function itemText(country, item) {
  return `${country} ${item.label}（${item.age}）`
}

function select(country, item) {
  selected.value = { country, ...item }
}

function isSelected(country, item) {
  return selected.value && itemText(country, item) === itemText(selected.value.country, selected.value)
}

function isHighlighted(country, item) {
  return props.highlightedText && itemText(country, item) === props.highlightedText
}

function barStyle(item) {
  const left = (Math.min(item.start, 24) / 24) * 100
  const width = Math.max(((Math.min(item.end, 24) - item.start) / 24) * 100, 2.5)
  return {
    left: `${left}%`,
    width: `${width}%`,
    background: KIND_COLORS[item.kind] ?? '#616161',
  }
}
</script>

<template>
  <v-card
    v-if="timeline"
    class="screening-timeline"
    :class="{ 'screening-timeline--highlighted': highlighted }"
    elevation="0"
    border
  >
    <v-card-item>
      <template #prepend>
        <v-avatar color="teal" variant="tonal" size="40">
          <v-icon icon="mdi-calendar-check" />
        </v-avatar>
      </template>
      <v-card-title class="text-subtitle-1 font-weight-bold">
        {{ timeline.title }}
      </v-card-title>
      <v-card-subtitle>{{ timeline.intro }}</v-card-subtitle>
    </v-card-item>
    <v-card-text>
      <div class="screening-scroll">
        <div class="screening-grid">
          <div class="screening-scale">
            <span
              v-for="mark in SCALE_MARKS"
              :key="mark"
              class="screening-scale__mark"
              :style="{ left: `${(mark / 24) * 100}%` }"
            >
              {{ mark }} 個月
            </span>
          </div>
          <div v-for="lane in lanes" :key="lane.country" class="screening-lane">
            <div class="screening-lane__head">
              <span class="screening-lane__country">{{ lane.country }}</span>
              <span class="screening-lane__source">{{ lane.source }}</span>
            </div>
            <div class="screening-track">
              <button
                v-for="(item, index) in lane.items"
                :key="index"
                type="button"
                class="screening-node"
                :class="{
                  'screening-node--selected': isSelected(lane.country, item),
                  'screening-node--highlighted': isHighlighted(lane.country, item),
                }"
                :style="barStyle(item)"
                :title="itemText(lane.country, item)"
                :aria-label="itemText(lane.country, item)"
                @click="select(lane.country, item)"
              />
            </div>
            <p v-if="lane.footnote" class="screening-lane__footnote">{{ lane.footnote }}</p>
          </div>
        </div>
      </div>

      <div class="screening-legend">
        <span v-for="(color, kind) in KIND_COLORS" :key="kind" class="screening-legend__item">
          <span class="screening-legend__swatch" :style="{ background: color }" />
          {{ kind }}
        </span>
      </div>

      <div v-if="selected" class="screening-detail">
        <p class="screening-detail__title">
          {{ selected.country }} · {{ selected.label }}（{{ selected.age }}）
        </p>
        <p class="screening-detail__note">{{ selected.note }}</p>
      </div>
      <p v-else class="screening-hint text-medium-emphasis">
        點時間軸上的節點，看該次檢查的說明。
      </p>

      <details class="screening-all">
        <summary>全部節點一覽</summary>
        <div v-for="lane in lanes" :key="lane.country" class="screening-all__lane">
          <p class="screening-all__country">{{ lane.country }}（{{ lane.source }}）</p>
          <ul>
            <li v-for="(item, index) in lane.items" :key="index">
              {{ item.age }}：{{ item.label }}
            </li>
          </ul>
        </div>
      </details>
    </v-card-text>
  </v-card>
</template>

<style scoped>
.screening-timeline {
  text-align: left;
  transition: box-shadow 0.3s ease;
}

.screening-timeline--highlighted {
  box-shadow: 0 0 0 2px rgba(var(--v-theme-primary), 0.45);
}

.screening-scroll {
  overflow-x: auto;
  padding-bottom: 4px;
}

.screening-grid {
  min-width: 520px;
  display: grid;
  gap: 14px;
}

.screening-scale {
  position: relative;
  height: 18px;
  margin-left: 0;
}

.screening-scale__mark {
  position: absolute;
  transform: translateX(-50%);
  font-size: 0.75rem;
  color: rgba(var(--v-theme-on-surface), 0.6);
  white-space: nowrap;
}

.screening-scale__mark:first-child {
  transform: none;
}

.screening-scale__mark:last-child {
  transform: translateX(-100%);
}

.screening-lane__head {
  display: flex;
  align-items: baseline;
  gap: 8px;
  margin-bottom: 6px;
}

.screening-lane__country {
  font-weight: 700;
}

.screening-lane__source {
  font-size: 0.75rem;
  color: rgba(var(--v-theme-on-surface), 0.6);
}

.screening-track {
  position: relative;
  height: 26px;
  border-radius: 8px;
  background: rgba(var(--v-theme-on-surface), 0.06);
}

.screening-node {
  position: absolute;
  top: 5px;
  height: 16px;
  min-width: 12px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  opacity: 0.75;
  padding: 0;
}

.screening-node:hover {
  opacity: 1;
}

.screening-node--selected,
.screening-node--highlighted {
  opacity: 1;
  box-shadow: 0 0 0 2px rgb(var(--v-theme-surface)), 0 0 0 4px rgba(var(--v-theme-primary), 0.7);
}

.screening-lane__footnote {
  margin: 6px 0 0;
  font-size: 0.8125rem;
  line-height: 1.5;
  color: rgba(var(--v-theme-on-surface), 0.7);
}

.screening-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 14px;
  font-size: 0.8125rem;
}

.screening-legend__item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.screening-legend__swatch {
  width: 18px;
  height: 10px;
  border-radius: 5px;
  display: inline-block;
}

.screening-detail {
  margin-top: 14px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(var(--v-theme-primary), 0.08);
}

.screening-detail__title {
  margin: 0 0 4px;
  font-weight: 700;
}

.screening-detail__note {
  margin: 0;
  line-height: 1.6;
}

.screening-hint {
  margin: 14px 0 0;
  font-size: 0.875rem;
}

.screening-all {
  margin-top: 16px;
  font-size: 0.875rem;
}

.screening-all summary {
  cursor: pointer;
  font-weight: 600;
}

.screening-all__lane {
  margin-top: 10px;
}

.screening-all__country {
  margin: 0 0 4px;
  font-weight: 600;
}

.screening-all ul {
  margin: 0;
  padding-left: 1.1rem;
  line-height: 1.6;
}
</style>
