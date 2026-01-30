<script setup>
import { ref } from 'vue';
const listBook = ref([])
defineProps({
  data: Object
})



</script>


<template>

<p>{{ data }}</p>

</template>


<style scoped>


</style>
