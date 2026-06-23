<script setup>
import { computed, onMounted, ref } from 'vue'

const city = ref('')
const foundCity = ref('')
const currentWeather = ref(null)
const errorMessage = ref('')
const isLoading = ref(false)

const fishingForecast = computed(() => {
  if (!currentWeather.value) return null

  const temp = currentWeather.value.apparent_temperature
  const wind = currentWeather.value.wind_speed_10m

  if (temp >= 12 && temp <= 22 && wind < 5) {
    return { status: 'GOATED', color: 'aquamarine', emoji: '🟩' }
  }

  if (temp > 28 || wind > 8) {
    return { status: 'Just go home (Too hot / windy)', color: 'red', emoji: '🟥' }
  }

  if (temp < 5) {
    return { status: "It's freezing", color: 'grey', emoji: '🟦' }
  }

  return { status: 'Okay', color: 'orange', emoji: '🟧' }
})

async function loadWeather(cityName = 'Warsaw') {
  try {
    isLoading.value = true
    errorMessage.value = ''
    currentWeather.value = null

    const geoUrl = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityName)}&count=1&language=en&format=json`
    const geoResponse = await fetch(geoUrl)
    const geoData = await geoResponse.json()

    if (!geoData.results || geoData.results.length === 0) {
      errorMessage.value = 'City not found...'
      return
    }

    const { latitude, longitude, name } = geoData.results[0]
    foundCity.value = name

    const weatherUrl = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,relative_humidity_2m,apparent_temperature,wind_speed_10m&wind_speed_unit=ms`
    const weatherResponse = await fetch(weatherUrl)
    const data = await weatherResponse.json()

    currentWeather.value = data.current
  } catch (error) {
    console.error(error)
    errorMessage.value = 'Failed to load weather'
  } finally {
    isLoading.value = false
  }
}

function searchWeather() {
  const cityName = city.value.trim()
  if (!cityName) return
  loadWeather(cityName)
}

onMounted(() => loadWeather())
</script>

<template>
  <aside class="left-panel">
    <div class="weather-panel">
      <h3>Current Weather</h3>

      <div class="weather-search">
        <input
          v-model="city"
          type="text"
          placeholder="Enter city..."
          @keyup.enter="searchWeather"
        />
        <button @click="searchWeather">🔍︎</button>
      </div>

      <div id="weather-container">
        <p v-if="isLoading">Loading...</p>
        <p v-else-if="errorMessage" class="weather-error">{{ errorMessage }}</p>

        <template v-else-if="currentWeather">
          <div class="weather-city">{{ foundCity }}</div>

          <div class="weather-main-row">
            <span class="weather-temp">{{ currentWeather.apparent_temperature }}°C</span>
          </div>

          <div class="weather-data-row">
            <span>Humidity:</span>
            <span class="weather-value">{{ currentWeather.relative_humidity_2m }}%</span>
          </div>

          <div class="weather-data-row">
            <span>Wind:</span>
            <span class="weather-value">{{ currentWeather.wind_speed_10m }} m/s</span>
          </div>
        </template>
      </div>

      <div v-if="fishingForecast" id="fishing-conditions" class="fishing-conditions">
        <div class="fishing-label">Fishing Forecast:</div>
        <div class="fishing-status" :style="{ color: fishingForecast.color }">
          {{ fishingForecast.emoji }} {{ fishingForecast.status }}
        </div>
      </div>
    </div>
  </aside>
</template>
