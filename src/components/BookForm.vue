<script setup>

import { ref } from 'vue';

const getTitle= ref("");
const getAuthor = ref("");
const getYear = ref("");
const getCategory = ref("");

const emit = defineEmits (['add']);

function addBook() {
  const list = ({
    title: getTitle.value,
    author: getAuthor.value,
    year: getYear.value,
    category: getCategory.value
  });

  emit("add", list);

  getTitle.value = "";
  getAuthor.value = "";
  getYear.value = "";
  getCategory.value = "";
}

</script>

<template>
    <form @submit.prevent = "addBook">
        <input v-model="getTitle" type="text" required placeholder="Titre">
        <input v-model="getAuthor" type="text" required placeholder="Auteur">
        <input v-model="getYear" type="number" step="1" required placeholder="Année">
        <input v-model="getCategory" type="text" required placeholder="Catégorie">
        <button>Ajouter</button>
    </form>
</template>

<style>
</style>