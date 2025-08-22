<template>
  <div class="header">
    <button
      class="header__button"
      :title="$t('calendar.prevMonth')"
      @click="$emit('prev')"
    >
      &lt;
    </button>

    <h2 class="header__title">
      {{ monthName }} {{ currentDate.getFullYear() }}
    </h2>

    <button
      class="header__button"
      :title="$t('calendar.nextMonth')"
      @click="$emit('next')"
    >
      &gt;
    </button>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

interface Props {
  currentDate: Date
}

interface Emits {
  (event: 'prev'): void
  (event: 'next'): void
}

const props = defineProps<Props>()
defineEmits<Emits>()
const { t } = useI18n()

const monthNames = [
  'january', 'february', 'march', 'april', 'may', 'june',
  'july', 'august', 'september', 'october', 'november', 'december'
]

const monthName = computed(() => {
  const monthIndex = props.currentDate.getMonth()
  return t(`calendar.months.${monthNames[monthIndex]}`)
})
</script>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  padding: 0 8px;
}

.header__button {
  background: #007bff;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.header__button:hover {
  background: #0056b3;
}

.header__title {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}
</style>
