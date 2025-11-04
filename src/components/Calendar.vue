<script setup>
import { computed, onMounted, ref, toRaw, provide } from 'vue';
import { months } from '@/lib/translate.js';
import VContainer from '@/components/ui/VContainer.vue';
import CalendarHead from '@/components/CalendarHead.vue';
import CalendarMonth from '@/components/CalendarMonth.vue';
import CalendarBody from '@/components/CalendarBody.vue';

const date = new Date();

const emit = defineEmits(['change']);
const props = defineProps({
  initDate: String,
});

const lang = ref('ru');
const currYear = ref(date.getFullYear());
const currMonth = ref(date.getMonth());
const selectedDate = ref({
  day: 0,
  month: 0,
  year: 0,
});

provide('lang', { lang });

onMounted(() => {
  initDate();
});

const daysCount = computed(() => {
  return new Date(currYear.value, currMonth.value + 1, 0).getDate();
});

const monthText = computed(() => {
  const monthsList = [
    months.january[lang.value],
    months.february[lang.value],
    months.march[lang.value],
    months.april[lang.value],
    months.may[lang.value],
    months.june[lang.value],
    months.july[lang.value],
    months.august[lang.value],
    months.september[lang.value],
    months.november[lang.value],
    months.december[lang.value],
  ];

  return monthsList[currMonth.value];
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

const handleClickLang = (payload) => {
  lang.value = payload;
};
</script>

<template>
  <VContainer>
    <div class="calendar">
      <div class="calendar__lang">
        <button @click="handleClickLang('ru')">ru</button>
        <button @click="handleClickLang('en')">en</button>
      </div>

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

  &__lang {
    display: flex;
    gap: 10px;
  }
}
</style>
