<template>
  <div class="month">
    <CalendarHeader
      :current-date="currentDate"
      @prev="$emit('prev')"
      @next="$emit('next')"
    />

    <Weekdays />

    <div class="days">
      <CalendarDay
        v-for="(day, index) in calendarDays"
        :key="index"
        :date="day.date"
        :is-current-month="day.isCurrentMonth"
        :is-selected="isSelected(day.date)"
        :is-today="isToday(day.date)"
        @select-date="$emit('select-date', $event)"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import {
  startOfMonth,
  endOfMonth,
  startOfWeek,
  endOfWeek,
  addDays,
  isSameMonth,
  isSameDay
} from 'date-fns'

import CalendarHeader from './CalendarHeader.vue'
import Weekdays from './Weekdays.vue'
import CalendarDay from './CalendarDay.vue'

interface Props {
  currentDate: Date
  selectedDate: Date | null
}

const props = defineProps<Props>()

defineEmits<{
  (event: 'prev'): void
  (event: 'next'): void
  (event: 'select-date', date: Date): void
}>()

interface CalendarDay {
  date: Date
  isCurrentMonth: boolean
}

const calendarDays = computed((): CalendarDay[] => {
  const monthStart = startOfMonth(props.currentDate)
  const monthEnd = endOfMonth(props.currentDate)
  const startDate = startOfWeek(monthStart, { weekStartsOn: 1 }) // Начинаем неделю с понедельника
  const endDate = endOfWeek(monthEnd, { weekStartsOn: 1 })

  const days: CalendarDay[] = []
  let currentDay = startDate

  while (currentDay <= endDate) {
    days.push({
      date: new Date(currentDay),
      isCurrentMonth: isSameMonth(currentDay, props.currentDate)
    })
    currentDay = addDays(currentDay, 1)
  }

  return days
})

const isToday = (date: Date): boolean => {
  return isSameDay(date, new Date())
}

const isSelected = (date: Date): boolean => {
  return props.selectedDate !== null && isSameDay(date, props.selectedDate)
}
</script>

<style scoped>
.month {
  max-width: 300px;
  margin: 0 auto;
}

.days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
}
</style>
