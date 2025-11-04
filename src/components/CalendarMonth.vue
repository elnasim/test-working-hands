<script setup>
defineProps({
  month: String,
  year: Number,
});
</script>

<template>
  <div class="calendar-month">
    <button
      class="calendar-month__button"
      @click="$emit('click-prev')"
    >
      ←
    </button>

    <button
      class="calendar-month__date"
      @click="$emit('click-current')"
    >
      {{ month }} {{ year }}
    </button>

    <button
      class="calendar-month__button"
      @click="$emit('click-next')"
    >
      →
    </button>
  </div>
</template>

<style scoped lang="scss">
.calendar-month {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}
</style>
