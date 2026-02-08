<template>
  <div>
    <h1>Weather Forecast!</h1>
    <button @click="fetchWeather" class="refresh-button" :disabled="loading">
      {{ loading ? 'Loading...' : 'Refresh' }}
    </button>
    
    <div v-if="error" class="error">
      {{ error }}
    </div>
    
    <div v-else-if="loading" class="loading">
      Loading weather data...
    </div>
    
    <div v-else class="weather-container">
      <div 
        v-for="forecast in forecasts" 
        :key="forecast.date"
        class="weather-card"
      >
        <div class="weather-date">{{ formatDate(forecast.date) }}</div>
        <div 
          class="temperature"
          :style="{ color: getTemperatureColor(forecast.temperatureC) }"
        >
          {{ forecast.temperatureC }}<span class="temperature-celsius">°C</span>
        </div>
        <div class="weather-summary">{{ forecast.summary }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const forecasts = ref([])
const loading = ref(false)
const error = ref(null)

// API URL - use environment variable or fallback to localhost for development
const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:6601'

const fetchWeather = async () => {
  loading.value = true
  error.value = null
  
  try {
    const response = await fetch(`${API_URL}/WeatherForecast`)
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    const data = await response.json()
    forecasts.value = data
  } catch (err) {
    error.value = `Failed to fetch weather data: ${err.message}`
    console.error('Error fetching weather:', err)
  } finally {
    loading.value = false
  }
}

const formatDate = (dateString) => {
  const date = new Date(dateString)
  return date.toLocaleDateString('en-US', { 
    weekday: 'long', 
    year: 'numeric', 
    month: 'long', 
    day: 'numeric' 
  })
}

// Color gradient from blue (cold) to red (hot)
// Temperature range: -20°C to 55°C
const getTemperatureColor = (temp) => {
  // Normalize temperature to 0-1 range (-20 to 55)
  const minTemp = -20
  const maxTemp = 55
  const normalized = Math.max(0, Math.min(1, (temp - minTemp) / (maxTemp - minTemp)))
  
  // Blue (cold) to Red (hot) gradient
  // Blue: rgb(0, 100, 255) -> Red: rgb(255, 0, 0)
  const red = Math.round(255 * normalized)
  const blue = Math.round(255 * (1 - normalized))
  const green = Math.round(100 * (1 - normalized))
  
  return `rgb(${red}, ${green}, ${blue})`
}

onMounted(() => {
  fetchWeather()
})
</script>
