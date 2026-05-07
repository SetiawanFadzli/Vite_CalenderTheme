<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps<{
  year: number;
  month: number; // 0-11
  textColor?: string;
}>();

const monthNames = [
  "January", "February", "March", "April", "May", "June",
  "July", "August", "September", "October", "November", "December"
];

const monthName = computed(() => monthNames[props.month]);

const days = computed(() => {
  const date = new Date(props.year, props.month, 1);
  const daysInMonth = [];
  
  // Fill empty days for previous month
  const firstDayIndex = date.getDay(); // 0 (Sun) - 6 (Sat)
  for (let i = 0; i < firstDayIndex; i++) {
    daysInMonth.push(null);
  }

  // Fill days of the current month
  while (date.getMonth() === props.month) {
    daysInMonth.push(date.getDate());
    date.setDate(date.getDate() + 1);
  }

  return daysInMonth;
});
</script>

<template>
  <div class="calendar-month">
    <h3>{{ monthName }}</h3>
    <div class="days-grid is-header">
      <span>Su</span><span>Mo</span><span>Tu</span><span>We</span><span>Th</span><span>Fr</span><span>Sa</span>
    </div>
    <div class="days-grid">
      <span v-for="(day, index) in days" :key="index" :class="{ 'empty': day === null }" :style="{ color: textColor }">
        {{ day }}
      </span>
    </div>
  </div>
</template>

<style scoped>
.calendar-month {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 8px;
  padding: 10px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

h3 {
  margin: 0 0 10px 0;
  color: #333;
  font-size: 1.1em;
}

.days-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
  font-size: 0.8em;
}

.days-grid.is-header {
  font-weight: bold;
  margin-bottom: 5px;
  color: #555;
}

.days-grid span {
  padding: 4px;
}

.empty {
  visibility: hidden;
}
</style>
