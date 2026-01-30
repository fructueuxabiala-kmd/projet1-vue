<script setup>
import Apropos from './view/apropos.vue';
import Book from './view/book.vue';
import Home from './view/home.vue';
import Setting from './view/setting.vue';
import Users from './view/users.vue';

// variables réactives

defineProps({
    currentPage: String
})

</script>


<template>
<section id="main">
  <Home v-if="currentPage==='Home'"/>
   <Book v-if="currentPage==='Book'"/>
   <Users v-if="currentPage==='Users'"/>
   <Apropos v-if="currentPage==='A propos'"/>
   <Setting v-if="currentPage==='Setting'"/>
</section>


</template>


<style scoped>
#main{
  background-color: #a0a5aa;
}

</style>
