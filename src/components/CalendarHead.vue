<script setup>
const days = ['ПН', 'ВТ', 'СР', 'ЧТ', 'ПТ', 'СБ', 'ВС'];
</script>

<template>
  <div class="calendar-head">
    <div
      v-for="day in days"
      :key="day"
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
