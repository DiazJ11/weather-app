<script setup>
import { Line } from 'vue-chartjs'
defineProps(['chartData', 'chartOptions'])
</script>

<template>
  <div class="card">
    <h2>Hourly Weather</h2>

    <div class="chart">
      <Line :data="chartData" :options="chartOptions" />
    </div>
  </div>
</template>