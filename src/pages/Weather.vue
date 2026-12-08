<script setup>
import axios from 'axios';
import { onMounted, ref } from 'vue';
import ForecastDay from '../components/ForecastDay.vue';

const cities = [
    { name: 'Tallinn', latitude: 59.44, longitude: 24.75 },
    { name: 'Tartu', latitude: 58.38, longitude: 26.73 },
    { name: 'Pärnu', latitude: 58.39, longitude: 24.50 },
];
const selected = ref(cities[0]);
const days = ref([]);
const loading = ref(false);
const error = ref('');

async function loadForecast() {
    if (loading.value) return;
    loading.value = true;
    days.value = [];
    error.value = '';
    try {
        const { data } = await axios.get('https://api.open-meteo.com/v1/forecast', {
            timeout: 15000,
            params: {
                latitude: selected.value.latitude,
                longitude: selected.value.longitude,
                timezone: 'Europe/Tallinn',
                forecast_days: 7,
                daily: 'temperature_2m_max,temperature_2m_min,precipitation_sum',
            },
        });
        const daily = data.daily;
        days.value = daily.time.map((date, index) => ({
            date,
            minimum: daily.temperature_2m_min[index],
            maximum: daily.temperature_2m_max[index],
            rain: daily.precipitation_sum[index],
        }));
    } catch {
        error.value = 'Ilmaprognoosi laadimine ebaõnnestus.';
    } finally {
        loading.value = false;
    }
}

onMounted(loadForecast);
</script>

<template>
    <section class="container section">
        <h1 class="title">Nädala ilmaprognoos</h1>
        <div class="field">
            <label class="label" for="forecast-city">Linn</label>
            <div class="select">
                <select id="forecast-city" v-model="selected" :disabled="loading" @change="loadForecast">
                    <option v-for="city in cities" :key="city.name" :value="city">{{ city.name }}</option>
                </select>
            </div>
        </div>
        <p v-if="loading" role="status" class="notification is-info is-light">Laadin ilmaprognoosi…</p>
        <div v-else-if="error" class="notification is-danger is-light">
            <p role="alert">{{ error }}</p>
            <button class="button mt-2" @click="loadForecast">Proovi uuesti</button>
        </div>
        <div v-else class="columns is-multiline">
            <div v-for="day in days" :key="day.date" class="column is-half-tablet is-one-quarter-desktop">
                <ForecastDay v-bind="day" />
            </div>
        </div>
        <p>Ilmaandmed: <a href="https://open-meteo.com/">Open-Meteo</a></p>
    </section>
</template>
