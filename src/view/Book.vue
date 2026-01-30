<script setup>
import BookForm from '@/components/book/bookForm.vue';
import BookItem from '@/components/book/BookItem.vue';
import BookList from '@/components/book/bookList.vue';
import { ref } from 'vue';

const obj = ref({})



</script>


<template>

<BookForm @data="(e)=>obj =e"/>
<BookList :data="obj"/>
<BookItem/>

</template>


<style scoped>


</style>
