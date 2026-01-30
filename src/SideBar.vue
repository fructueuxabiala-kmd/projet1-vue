<script setup>
import Apropos from './view/apropos.vue';
import Book from './view/book.vue';
import Home from './view/home.vue';
import Setting from './view/setting.vue';
import Users from './view/users.vue';
import {ref} from 'vue'

// variables réactives

const emit = defineEmits(['current-page'])
const table = ["Home","Book","Users","A propos","Setting"]

// functions
function navigation(e) {
    console.log(e.target);
    emit("current-page",e.target.textContent.trim())
}


</script>


<template>

  <section id="sidebar">
    <h1>Dashboard</h1>
     <ul>
      <li v-for="page in table" class="pagename" :key="page" @click="navigation" >{{ page }}</li>
     </ul>
  </section>

</template>


<style scoped>
*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
#sidebar{
  min-width: 250px;
  background-color: #1e293b;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  text-align: left;
  padding: 15px 20px;
  gap: 20px;

}
#sidebar>ul{
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 10px;
  width: 100%;
  margin: 0px;
  padding: 0px;
}

.pagename{
  list-style: none;
  width: 100%;
  padding: 10px;
  background-color: white;
  color: rgb(0, 0, 0);
  transition:  0.2s ;
  border-radius: 3px;
}

.pagename:hover{
background-color: #334155;
}

</style>
