<script setup>
import { computed, onMounted, ref, toRaw } from 'vue';
import VContainer from '@/components/ui/VContainer.vue';
import CalendarHead from '@/components/CalendarHead.vue';
import CalendarMonth from '@/components/CalendarMonth.vue';
import CalendarBody from '@/components/CalendarBody.vue';

const date = new Date();

const emit = defineEmits(['change']);
const props = defineProps({
  initDate: String,
});

const currYear = ref(date.getFullYear());
const currMonth = ref(date.getMonth());
const selectedDate = ref({
  day: 0,
  month: 0,
  year: 0,
});

onMounted(() => {
  initDate();
});

const daysCount = computed(() => {
  return new Date(currYear.value, currMonth.value + 1, 0).getDate();
});

const monthText = computed(() => {
  const months = [
    'Январь',
    'Февраль',
    'Март',
    'Апрель',
    'Май',
    'Июнь',
    'Июль',
    'Август',
    'Сентябрь',
    'Октябрь',
    'Ноябрь',
    'Декабрь',
  ];

  return months[currMonth.value];
});

const onClickCell = (e) => {
  selectedDate.value = {
    day: e,
    month: currMonth.value,
    year: currYear.value,
  };

  emit('change', toRaw(selectedDate.value));
};

const onClickPrev = () => {
  if (currMonth.value === 0) {
    currMonth.value = 11;
    currYear.value--;

    return;
  }
  currMonth.value--;
};

const onClickNext = () => {
  if (currMonth.value === 11) {
    currMonth.value = 0;
    currYear.value++;

    return;
  }
  currMonth.value++;
};

const onClickCurrent = () => {
  currMonth.value = date.getMonth();
  currYear.value = date.getFullYear();
};

const initDate = () => {
  if (!props.initDate) return;

  const [year, month, day] = props.initDate.split('-').map(Number);

  if (year && month && day) {
    currYear.value = year;
    currMonth.value = month - 1;

    selectedDate.value = {
      day: day,
      month: month - 1,
      year: year,
    };
  }
};
</script>

<template>
  <VContainer>
    <div class="calendar">
      <CalendarMonth
        :month="monthText"
        :year="currYear"
        @click-prev="onClickPrev"
        @click-next="onClickNext"
        @click-current="onClickCurrent"
      />

      <CalendarHead />

      <CalendarBody
        :daysCount="daysCount"
        :selectedDate="selectedDate"
        :currYear="currYear"
        :currMonth="currMonth"
        @click-cell="onClickCell"
      />
    </div>
  </VContainer>
</template>

<style scoped lang="scss">
.calendar {
  display: flex;
  flex-direction: column;
  gap: 20px;
  min-height: 100vh;
  padding: 20px;
}
</style>
