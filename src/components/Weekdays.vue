<template>
  <div class="weekdays">
    <div v-for="(day, index) in weekday" :day="index" class="weekday">
      {{ day }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const weekday = computed(() => {
  const days = [
    'monday', 'tuesday', 'wednesday', 'thursday',
    'friday', 'saturday', 'sunday'
  ]

  return days.map(day => t(`calendar.weekdays.${day}`))
})
</script>

<style scoped>
.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}

.weekday {
  text-align: center;
  font-weight: bold;
  padding: 4px;
  font-size: 13px;
  text-transform: uppercase;
}
</style>
