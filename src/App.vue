<script setup>
import MainPage from './MainPage.vue'
import SideBar from './SideBar.vue'
import { ref } from 'vue'

const currentPage = ref('Home')

//je récupère la valeur de la page courante envoyé
//par sidebar
function change(value) {
  currentPage.value = value
}
</script>

<template>
  <section>
    <SideBar @current-page="change" />
    <MainPage :currentPage="currentPage" />
  </section>
</template>

<style scoped>
*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
section {
  background-color: red;
  display: flex;
  min-height: 100vh;
  min-width: 100vw;
}
</style>
