<script setup>
import { ref } from 'vue';
import BookForm from './BookForm.vue';
import BookList from './BookList.vue';


let id = 0 ;

const library = ref([
  { id: id++, title: "Clean Code", author: "Robert C. Martin", years: "2008", category: "Programmation", isRead: false },
  { id: id++, title: "The Pragmatic Programmer", author: "Andrey Hunt  & David Thomas", years: "2010", category:"Programmation", isRead: true }
]);


function getBooks(e){
    library.value.push(e);
}
function deleteBook(e){
    library.value = library.value.filter((t) => t !== e);
}

</script>

<template>
  <div>
    <h1>Gestion des livres</h1>
    <BookForm @add="getBooks"/>
    <BookList :livre="library" @remove="deleteBook"/>
  </div>
</template>

<style scoped></style>
