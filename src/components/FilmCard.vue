<script setup>

defineProps({
    film: Object
})
</script>

<template>
    <div class="film-card">
        <img :src="film.imageURL" :alt="film.titre" />
        <h2>{{ film.titre }}</h2>
        <p>{{ film.titreOriginal }}</p>
        <p>{{ film.duree }} min</p>
        <div class="tags">
            <p class="tag">{{ film.genre }}</p>
        </div>

    </div>
</template>