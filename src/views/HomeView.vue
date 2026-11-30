<script setup>
import { films } from '@/assets/arena-lapraille';
import FilmCard from '@/components/FilmCard.vue';
</script>

<template>
<h1></h1>
<FilmCard v-for="film in films" :film ="film"></FilmCard>
</template>