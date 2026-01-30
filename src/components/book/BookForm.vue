<script setup>
import { ref } from 'vue';
const titre = ref('')
const auteur = ref('')
const categorie = ref('')
const annee = ref('')

const emit = defineEmits(["data"])
let id=1;
function createTask(e) {
e.preventDefault();
emit("data",{id:id++,titre:titre,auteur:auteur,categorie:categorie,annee:annee,isRead:false})



}


</script>


<template>
<section id="formulaire">

  <h1>Gestion des livres</h1>

  <form action="" @submit="createTask" >
    <input type="text" placeholder="Titre" class="input" v-model="titre">
    <input type="text" placeholder="Auteur" class="input" v-model="auteur">
    <input type="text" placeholder="Categorie" class="input" v-model="categorie">
    <input type="number"  placeholder="Année" class="input" v-model="annee">
    <input type="submit" value="Ajouter" class="btn">
  </form>
</section>


</template>


<style scoped>


</style>
