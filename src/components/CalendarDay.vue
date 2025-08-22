<template>
  <div
    :class="[
      'day',
      {
        'current-month': isCurrentMonth,
        'selected': isSelected,
        'today': isToday
      }
    ]"
    @click="handleClick"
  >
    {{ date.getDate() }}
  </div>
</template>

<script setup lang="ts">
interface Props {
  date: Date
  isCurrentMonth: boolean
  isSelected: boolean
  isToday: boolean
}

interface Emits {
  (event: 'select-date', date: Date): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

const handleClick = () => {
  if (props.isCurrentMonth) {
    emit('select-date', props.date)
  }
}
</script>

<style scoped>
.day {
  padding: 8px;
  text-align: center;
  cursor: pointer;
  min-height: 35px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
}

.day:hover {
  background-color: #f0f0f0;
}

.day.current-month {
  color: #000000;
}

.day:not(.current-month) {
  color: #cccccc;
}

.day.selected {
  background-color: #cd545c;
  color: white;
}

.day.today {
  border: 2px solid #c73338;
  font-weight: bold;
}
</style>
