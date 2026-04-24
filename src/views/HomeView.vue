<script setup>
defineProps(['weather', 'saveLocation'])
</script>

<template>
  <div v-if="weather" class="card">
    <h2>{{ weather.location.name }}</h2>
    <h3>{{ weather.current.temp_f }}°F</h3>
    <p>{{ weather.current.condition.text }}</p>

    <p>High: {{ weather.forecast.forecastday[0].day.maxtemp_f }}°F</p>
    <p>Low: {{ weather.forecast.forecastday[0].day.mintemp_f }}°F</p>

    <button @click="saveLocation">Save Location</button>
  </div>
</template>