<script setup>
import { computed, inject } from 'vue';
import { days } from '@/lib/translate.js';

const { lang } = inject('lang');

const daysList = computed(() => {
  return [
    days.monday[lang.value],
    days.tuesday[lang.value],
    days.wednesday[lang.value],
    days.thursday[lang.value],
    days.friday[lang.value],
    days.saturday[lang.value],
    days.sunday[lang.value],
  ];
});
</script>

<template>
  <div class="calendar-head">
    <div
      v-for="(day, index) in daysList"
      :key="index"
      class="calendar-head__item"
    >
      {{ day }}
    </div>
  </div>
</template>

<style scoped lang="scss">
.calendar-head {
  display: grid;
  grid-template-columns: repeat(7, 1fr);

  &__item {
    text-align: center;
  }
}
</style>
