<script setup>
defineProps({
    character: { type: Object, required: true },
});
</script>

<template>
    <article class="card">
        <div class="card-image">
            <figure class="image is-square">
                <img :src="character.image" :alt="character.name" loading="lazy">
            </figure>
        </div>
        <div class="card-content">
            <h2 class="title is-5">{{ character.name }}</h2>
            <table class="table is-fullwidth">
                <tbody>
                    <tr><th>Staatus</th><td>{{ character.status }}</td></tr>
                    <tr><th>Liik</th><td>{{ character.species }}</td></tr>
                    <tr><th>Tüüp</th><td>{{ character.type || 'Määramata' }}</td></tr>
                    <tr><th>Sugu</th><td>{{ character.gender }}</td></tr>
                    <tr><th>Päritolu</th><td>{{ character.origin.name }}</td></tr>
                    <tr><th>Asukoht</th><td>{{ character.location.name }}</td></tr>
                    <tr><th>Episoode</th><td>{{ character.episode.length }}</td></tr>
                </tbody>
            </table>
        </div>
    </article>
</template>
