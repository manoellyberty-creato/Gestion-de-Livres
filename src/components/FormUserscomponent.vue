<script setup>
</script>

<template>
  <div>
    <form action="">
        <input type="text" placeholder="Nom du Développeur">
        <input type="text">
        <input type="text">
        <button>Ajouter</button>
    </form>
  </div>
</template>

<style scoped>
div{
    width: 50%;
    align-items: center;
}

form{
    display: flex;
    flex-direction: column;
    gap: 1rem;
}
input{
    width: 20rem;
    height: 30px;
    border: none;
    box-shadow: -1px 0.2px 1px 1px;
    border-radius: 10px;
}
</style>
