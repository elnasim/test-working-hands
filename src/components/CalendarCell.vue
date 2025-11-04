<script setup>
import { computed } from 'vue';

const props = defineProps({
  day: Number,
  active: Boolean,
});

const classes = computed(() => {
  return {
    'calendar-cell_active': props.active,
  };
});
</script>

<template>
  <div
    class="calendar-cell"
    :class="classes"
  >
    {{ day }}
  </div>
</template>

<style scoped lang="scss">
.calendar-cell {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  border: 1px solid #000;
  cursor: pointer;

  &_active {
    border-color: red;
  }
}
</style>
