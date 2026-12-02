<script setup>
import axios from 'axios';
import { onMounted, ref } from 'vue';
import CharacterCard from '../components/CharacterCard.vue';

const characters = ref([]);
const nextPage = ref('https://rickandmortyapi.com/api/character');
const loading = ref(false);
const error = ref('');

async function loadPage() {
    if (loading.value || !nextPage.value) return;
    loading.value = true;
    error.value = '';

    try {
        const { data } = await axios.get(nextPage.value);
        characters.value = data.results;
        nextPage.value = data.info.next;
    } catch {
        error.value = 'Tegelaste laadimine ebaõnnestus.';
    } finally {
        loading.value = false;
    }
}

onMounted(loadPage);
</script>

<template>
    <section class="container content mt-3">
        <h1>Rick and Morty</h1>
        <p v-if="error" role="alert">{{ error }}</p>
        <p v-if="loading" role="status">Laadin tegelasi…</p>
        <button v-if="nextPage" class="button is-primary mb-4"
                type="button" :disabled="loading" @click="loadPage">
            {{ error ? 'Proovi uuesti' : 'Järgmine' }}
        </button>
        <div class="columns is-multiline">
            <div v-for="character in characters" :key="character.id"
                 class="column is-half-tablet is-one-quarter-desktop">
                <CharacterCard :character="character" />
            </div>
        </div>
    </section>
</template>
