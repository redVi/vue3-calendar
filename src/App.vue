<template>
  <div class="app">
    <h1>{{ $t('app.title') }}</h1>

    <div class="controls">
      <label>
        {{ $t('app.selectLanguage') }}:
        <select v-model="currentLocale">
          <option value="en">English</option>
          <option value="ru">Русский</option>
        </select>
      </label>

      <label>
        {{ $t('app.initialDate') }}:
        <input type="date" v-model="initialDate" />
      </label>
    </div>

    <Calendar v-model="selectedDate" />
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'
import { format } from 'date-fns'
import { useI18n } from 'vue-i18n'
import type { AvailableLocales } from './i18n'

import Calendar from './components/Calendar.vue'

const { locale } = useI18n()

const selectedDate = ref<string>(format(new Date(), 'yyyy-MM-dd'))
const initialDate = ref<string>(format(new Date(), 'yyyy-MM-dd'))
const currentLocale = ref<AvailableLocales>('en')

watch(initialDate, (newValue) => {
  if (newValue) {
    selectedDate.value = newValue
  }
})

watch(currentLocale, (newLocale) => {
  locale.value = newLocale
})
</script>

<style>
.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.controls {
  margin-bottom: 20px;
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.controls label {
  display: flex;
  flex-direction: column;
  gap: 5px;
}
</style>
