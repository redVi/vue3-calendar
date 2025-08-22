<template>
  <CalendarMonth
    :current-date="currentDate"
    :selected-date="selectedDate"
    @prev="prevMonth"
    @next="nextMonth"
    @select-date="selectDate"
  />
  <p>Выбранная дата: {{ selectedDate ? format(selectedDate, 'dd-MM-yyyy') : '' }}</p>
</template>

<script setup lang="ts">
import { ref, watch, onMounted } from 'vue'
import { parseISO, addMonths, subMonths, format } from 'date-fns'

import CalendarMonth from './CalendarMonth.vue'

interface Props {
  modelValue?: string | null
}

interface Emits {
  (event: 'update:modelValue', value: string): void
  (event: 'date-selected', value: string): void
}

const props = withDefaults(defineProps<Props>(), {
  modelValue: null
})

const emit = defineEmits<Emits>()

const currentDate = ref<Date>(new Date())
const selectedDate = ref<Date | null>(null)

// Установить первоначальную дату
onMounted(() => {
  if (props.modelValue) {
    try {
      selectedDate.value = parseISO(props.modelValue)
      currentDate.value = new Date(selectedDate.value)
    } catch (error) {
      console.error(error)
      selectedDate.value = new Date()
    }
  } else {
    selectedDate.value = new Date()
  }
})

watch(() => props.modelValue, (newValue) => {
  if (newValue) {
    try {
      selectedDate.value = parseISO(newValue)
      currentDate.value = new Date(selectedDate.value)
    } catch (error) {
      console.error(error)
    }
  } else {
    selectedDate.value = null
  }
})

const selectDate = (date: Date) => {
  selectedDate.value = date
  const formattedDate = format(date, 'yyyy-MM-dd')

  emit('update:modelValue', formattedDate)
  emit('date-selected', formattedDate)
}

const nextMonth = () => {
  currentDate.value = addMonths(currentDate.value, 1)
}

const prevMonth = () => {
  currentDate.value = subMonths(currentDate.value, 1)
}
</script>
