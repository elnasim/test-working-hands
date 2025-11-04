<script setup>
import { computed } from 'vue';
import CalendarCell from '@/components/CalendarCell.vue';

const props = defineProps({
  daysCount: Number,
  selectedDate: Object,
  currYear: Number,
  currMonth: Number,
});

const active = (day) => {
  return (
    day === props.selectedDate.day &&
    props.selectedDate.month === props.currMonth &&
    props.selectedDate.year === props.currYear
  );
};

const offset = computed(() => {
  const date = new Date(props.currYear, props.currMonth, 0).getDay();
  return date;
});
</script>

<template>
  <div class="calendar-body">
    <div
      v-for="(_, index) in offset"
      :key="index"
    />

    <CalendarCell
      v-for="day in daysCount"
      :key="day"
      :day="day"
      :active="active(day)"
      @click="$emit('click-cell', day)"
    />
  </div>
</template>

<style scoped lang="scss">
.calendar-body {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  grid-template-rows: repeat(6, 1fr);
  gap: 4px;
  flex: 1;
}
</style>
