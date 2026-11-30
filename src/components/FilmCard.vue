<script setup>

defineProps({
    film: Object
})
</script>

<template>
    <h1>filmcard</h1>
    <div class="film-card">
        <img :src="film.imageURL" :alt="film.titre" />
        <h2>{{ film.titre }}</h2>
        <p>{{ film.titreOriginal }}</p>
        <p>{{ film.duree }} min</p>
        <p>{{ film.genre}}</p>
    </div>
</template>
