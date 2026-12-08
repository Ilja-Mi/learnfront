<script setup>
import axios from 'axios';
import { onMounted, ref } from 'vue';
import CharacterCard from '../components/CharacterCard.vue';

const characters = ref([]);
const firstPage = 'https://rickandmortyapi.com/api/character';
const previousPage = ref(null);
const nextPage = ref(null);
const requestedPage = ref(firstPage);
const loading = ref(false);
const error = ref('');

async function loadPage(url) {
    if (loading.value || !url) return;
    requestedPage.value = url;
    loading.value = true;
    error.value = '';

    try {
        const { data } = await axios.get(url);
        characters.value = data.results;
        previousPage.value = data.info.prev;
        nextPage.value = data.info.next;
    } catch {
        error.value = 'Tegelaste laadimine ebaõnnestus.';
    } finally {
        loading.value = false;
    }
}

onMounted(() => loadPage(firstPage));
</script>

<template>
    <section class="container content mt-3">
        <h1>Rick and Morty</h1>
        <p v-if="error" role="alert">{{ error }}</p>
        <p v-if="loading" role="status">Laadin tegelasi…</p>
        <div class="buttons">
            <button type="button" class="button" :disabled="loading || !previousPage" @click="loadPage(previousPage)">Eelmine</button>
            <button type="button" class="button is-primary" :disabled="loading || !nextPage" @click="loadPage(nextPage)">Järgmine</button>
            <button v-if="error" type="button" class="button" @click="loadPage(requestedPage)">Proovi uuesti</button>
        </div>
        <div class="columns is-multiline">
            <div v-for="character in characters" :key="character.id"
                 class="column is-half-tablet is-one-quarter-desktop">
                <CharacterCard :character="character" />
            </div>
        </div>
    </section>
</template>
