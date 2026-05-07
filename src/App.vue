<script setup lang="ts">
import { ref, computed } from 'vue';
import html2canvas from 'html2canvas';
import CalendarMonth from './components/CalendarMonth.vue';

const currentYear = new Date().getFullYear();
const year = ref(currentYear);
const bgImage = ref<string | null>(null);
const textColor = ref("#000000");
const calendarRef = ref<HTMLElement | null>(null);
const viewMode = ref<'year' | 'month'>('year');
const currentMonth = ref(0);

const monthNames = [
  "January", "February", "March", "April", "May", "June",
  "July", "August", "September", "October", "November", "December"
];

const visibleMonths = computed(() => {
    if (viewMode.value === 'year') {
        return Array.from({ length: 12 }, (_, i) => i);
    } else {
        return [currentMonth.value];
    }
});

const nextMonth = () => {
    if (currentMonth.value < 11) currentMonth.value++;
};

const prevMonth = () => {
    if (currentMonth.value > 0) currentMonth.value--;
};

const handleFileUpload = (event: Event) => {
  const target = event.target as HTMLInputElement;
  if (target.files && target.files[0]) {
    const reader = new FileReader();
    reader.onload = (e) => {
      bgImage.value = e.target?.result as string;
    };
    reader.readAsDataURL(target.files[0]);
  }
};

const exportToPng = async () => {
  if (calendarRef.value) {
    try {
      const canvas = await html2canvas(calendarRef.value, {
        useCORS: true,
        scale: 2, // Better quality
        backgroundColor: null,
      });
      const link = document.createElement('a');
      link.download = `calendar-${year.value}.png`;
      link.href = canvas.toDataURL('image/png');
      link.click();
    } catch (error) {
      console.error('Export failed:', error);
      alert('Failed to export image.');
    }
  }
};
</script>

<template>
  <div class="container">
    <div class="controls">
      <div class="control-group">
        <label for="year">Year:</label>
        <input id="year" type="number" v-model="year" />
      </div>
      

      <div class="control-group">
        <label for="bg-upload">Background Image:</label>
        <input id="bg-upload" type="file" accept="image/*" @change="handleFileUpload" />
      </div>

      <div class="control-group">
        <label for="color-picker">Text Color:</label>
        <input id="color-picker" type="color" v-model="textColor" />
      </div>

      <div class="control-group">
        <label>View Mode:</label>
        <select v-model="viewMode">
          <option value="year">Full Year</option>
          <option value="month">Single Month</option>
        </select>
      </div>

      <div v-if="viewMode === 'month'" class="control-group">
        <button @click="prevMonth" :disabled="currentMonth === 0">&lt;</button>
        <span>{{ monthNames[currentMonth] }}</span>
        <button @click="nextMonth" :disabled="currentMonth === 11">&gt;</button>
      </div>

      <button @click="exportToPng" class="export-btn">Export PNG</button>
    </div>

    <div class="calendar-preview-wrapper">
        <div ref="calendarRef" class="calendar-preview" :style="{ backgroundImage: bgImage ? `url(${bgImage})` : 'none' }">
        <h1 class="calendar-title">{{ year }}</h1>
        <div class="months-grid" :class="{ 'single-month': viewMode === 'month' }">
            <CalendarMonth v-for="month in visibleMonths" :key="month" :year="year" :month="month" :text-color="textColor" />
        </div>
        </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.controls {
  display: flex;
  gap: 20px;
  margin-bottom: 30px;
  padding: 20px;
  background: #f5f5f5;
  border-radius: 8px;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.control-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

input[type="number"] {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  width: 80px;
}

input[type="file"] {
  padding: 5px;
}

.export-btn {
  padding: 10px 20px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s;
}

.export-btn:hover {
  background-color: #45a049;
}

.calendar-preview-wrapper {
    overflow: auto; /* Allow scrolling if too big */
    border: 1px solid #ddd;
}

.calendar-preview {
  padding: 40px;
  background-color: #fff; /* Default background if no image */
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  min-height: 800px; /* Ensure 16:9 like ratio or similar */
  position: relative;
}

.calendar-title {
  text-align: center;
  font-size: 4em;
  margin-bottom: 40px;
  color: #333;
  text-shadow: 2px 2px 4px rgba(255, 255, 255, 0.8);
  background: rgba(255,255,255,0.6);
  display: inline-block;
  padding: 10px 40px;
  border-radius: 50px;
  position: relative;
  left: 50%;
  transform: translateX(-50%);
}

.months-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

@media (max-width: 900px) {
  .months-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 600px) {
  .months-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

.months-grid.single-month {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100%;
}

.months-grid.single-month .calendar-month {
    transform: scale(1.5); /* Make it bigger */
    margin-top: 50px;
}
</style>
