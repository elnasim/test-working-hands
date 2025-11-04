<script setup>
import Calendar from '@/components/Calendar.vue';
</script>

<template>
  <Calendar
    initDate="2025-11-01"
    @change="(e) => console.log(e)"
  />
</template>

<style scoped></style>
