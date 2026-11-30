<script setup>
import { films } from '@/assets/arena-lapraille';
import FilmList from '@/components/FilmList.vue';
import AccesView from '../views/AccesView.vue'
</script>

<template>
  <FilmList :films="films" />
</template>