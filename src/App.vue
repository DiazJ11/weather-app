<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
} from 'chart.js'
import { Line } from 'vue-chartjs'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale
)

const apiKey = '9ee24c12e40a43c6b6e125712262004'

const city = ref('')
const weather = ref(null)
const errorMessage = ref('')
const loading = ref(false)
const savedLocations = ref([])

onMounted(() => {
  const saved = localStorage.getItem('savedLocations')

  if (saved) {
    savedLocations.value = JSON.parse(saved)
  }
})

watch(savedLocations, (newLocations) => {
  localStorage.setItem('savedLocations', JSON.stringify(newLocations))
}, { deep: true })

const getWeather = async () => {
  if (!city.value.trim()) {
    errorMessage.value = 'Enter a city'
    weather.value = null
    return
  }

  loading.value = true
  errorMessage.value = ''

  try {
    const res = await fetch(
      `https://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=${city.value}&days=3&aqi=no&alerts=no`
    )
    const data = await res.json()

    if (data.error) {
      errorMessage.value = data.error.message
      weather.value = null
    } else {
      weather.value = data
    }
  } catch {
    errorMessage.value = 'Error fetching weather'
    weather.value = null
  } finally {
    loading.value = false
  }
}

const saveLocation = () => {
  if (!weather.value) return

  const locationName = weather.value.location.name

  if (!savedLocations.value.includes(locationName)) {
    savedLocations.value.push(locationName)
  }
}

const loadLocation = async (locationName) => {
  city.value = locationName
  await getWeather()
}

const deleteLocation = (locationName) => {
  savedLocations.value = savedLocations.value.filter((loc) => loc !== locationName)
}

const hourlyData = computed(() => {
  if (!weather.value) return []
  return weather.value.forecast.forecastday[0].hour
})

const chartData = computed(() => {
  return {
    labels: hourlyData.value.map((hour) => hour.time.split(' ')[1]),
    datasets: [
      {
        label: 'Temperature (°F)',
        data: hourlyData.value.map((hour) => hour.temp_f),
        borderWidth: 2,
        tension: 0.3,
      },
      {
        label: 'Rain (in)',
        data: hourlyData.value.map((hour) => hour.precip_in),
        borderWidth: 2,
        tension: 0.3,
      },
    ],
  }
})

const chartOptions = computed(() => {
  return {
    responsive: true,
    maintainAspectRatio: false,
    plugins: {
      legend: {
        display: true,
      },
      title: {
        display: true,
        text: 'Hourly Temperature and Rainfall',
      },
    },
    scales: {
      y: {
        beginAtZero: true,
      },
    },
  }
})

const backgroundClass = computed(() => {
  if (!weather.value) return 'clear'

  const condition = weather.value.current.condition.text.toLowerCase()

  if (weather.value.current.is_day === 0) return 'night'
  if (condition.includes('rain') || condition.includes('drizzle')) return 'rain'
  if (condition.includes('cloud') || condition.includes('overcast')) return 'cloud'

  return 'clear'
})
</script>

<template>
  <div :class="['app', backgroundClass]">
    <h1>Weather App</h1>

    <div class="search-box">
      <input v-model="city" placeholder="Enter city" @keyup.enter="getWeather" />
      <button @click="getWeather">Search</button>
    </div>

    <nav class="nav-links">
      <button @click="$router.push('/')">Home</button>
      <button @click="$router.push('/hourly')">Hourly</button>
      <button @click="$router.push('/forecast')">3 Day Forecast</button>
    </nav>

    <p v-if="loading">Loading...</p>
    <p v-if="errorMessage" class="error">{{ errorMessage }}</p>

    <router-view
      :weather="weather"
      :saveLocation="saveLocation"
      :chartData="chartData"
      :chartOptions="chartOptions"
    />

    <div class="saved-section">
      <h2>Saved Locations</h2>

      <p v-if="savedLocations.length === 0">No saved locations yet.</p>

      <div v-for="loc in savedLocations" :key="loc" class="saved-item">
        <span>{{ loc }}</span>
        <div class="saved-buttons">
          <button @click="loadLocation(loc)">View</button>
          <button @click="deleteLocation(loc)">Delete</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
}

.app {
  min-height: 100vh;
  padding: 30px 20px;
  text-align: center;
  transition: background 0.4s ease;
}

.app.clear {
  background: linear-gradient(rgba(0,0,0,0.15), rgba(0,0,0,0.15)), url('./images/clear.jpg');
  background-size: cover;
  background-position: center;
}

.app.rain {
  background: linear-gradient(rgba(0,0,0,0.35), rgba(0,0,0,0.35)), url('./images/rain.jpg');
  background-size: cover;
  background-position: center;
}

.app.cloud {
  background: linear-gradient(rgba(0,0,0,0.25), rgba(0,0,0,0.25)), url('./images/cloud.jpg');
  background-size: cover;
  background-position: center;
}

.app.night {
  background: linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.45)), url('./images/night.jpg');
  background-size: cover;
  background-position: center;
  color: white;
}

h1 {
  font-size: 42px;
  margin-bottom: 25px;
}

.search-box {
  margin-bottom: 20px;
}

input {
  padding: 12px;
  width: 280px;
  margin-right: 10px;
  font-size: 16px;
  border-radius: 8px;
  border: none;
}

button {
  padding: 12px 18px;
  font-size: 16px;
  cursor: pointer;
  border: none;
  border-radius: 8px;
  background: #ffffff;
  color: #222;
  font-weight: bold;
}

button:hover {
  background: #eaf4ff;
}

.nav-links {
  display: flex;
  justify-content: center;
  gap: 12px;
  margin: 20px 0;
}

.nav-links button {
  background: rgba(255, 255, 255, 0.9);
}

.current-weather,
.forecast-section,
.chart-section,
.saved-section,
.card {
  background: rgba(255, 255, 255, 0.9);
  color: black;
  border-radius: 20px;
  padding: 25px;
  margin: 25px auto 0;
  max-width: 1000px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.18);
}

.forecast-cards {
  display: flex;
  gap: 18px;
  justify-content: center;
  flex-wrap: wrap;
}

.forecast-card {
  border-radius: 16px;
  padding: 18px;
  width: 210px;
  background: #f8fbff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.chart-wrapper,
.chart {
  height: 420px;
  margin-top: 20px;
}

.save-btn {
  margin-top: 15px;
}

.saved-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  border-radius: 14px;
  padding: 14px;
  margin-top: 12px;
  background: #f8fbff;
}

.saved-buttons {
  display: flex;
  gap: 10px;
}

.forecast-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

.forecast-table th,
.forecast-table td {
  border: 1px solid #ddd;
  padding: 14px;
}

.error {
  color: red;
  font-weight: bold;
}

  
.current-weather h3 {
  font-size: 48px;
  margin: 10px 0;
}

.current-weather img {
  width: 80px;
}

.nav-links button {
  transition: all 0.2s ease;
}

.nav-links button:hover {
  transform: translateY(-2px);
}

.current-weather,
.forecast-card,
.saved-item,
.card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.current-weather:hover,
.forecast-card:hover,
.saved-item:hover,
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgba(0,0,0,0.25);
}

.current-weather,
.forecast-section,
.chart-section,
.saved-section,
.card {
  backdrop-filter: blur(8px);
}
</style>