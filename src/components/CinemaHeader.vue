<script setup>
import { ref, computed } from 'vue'

const cinemaName = ref('La Praille')
const myName = ref('Joe')

const fullName = computed(() => cinemaName.value + " " + myName.value)
</script>

<template>
  {{ fullName }}
</template>