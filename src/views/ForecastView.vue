<script setup>
defineProps(['weather'])
</script>

<template>
  <div class="card">
    <h2>3 Day Forecast</h2>

    <table v-if="weather" class="forecast-table">
      <thead>
        <tr>
          <th>Date</th>
          <th>Condition</th>
          <th>High</th>
          <th>Low</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="day in weather.forecast.forecastday" :key="day.date">
          <td>{{ day.date }}</td>
          <td>{{ day.day.condition.text }}</td>
          <td>{{ day.day.maxtemp_f }}°F</td>
          <td>{{ day.day.mintemp_f }}°F</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.card {
  background: rgba(255, 255, 255, 0.92);
  color: black;
  border-radius: 12px;
  padding: 20px;
  margin: 20px auto 0;
  max-width: 1000px;
}

.forecast-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

.forecast-table th,
.forecast-table td {
  border: 1px solid #ddd;
  padding: 12px;
}
</style>