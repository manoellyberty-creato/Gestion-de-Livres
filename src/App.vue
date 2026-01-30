<script setup>
import { ref } from "vue";
import Homecomponent from "./components/Homecomponent.vue";
import Bookcomponent from "./components/Bookcomponent.vue";
import Userscomponent from "./components/Userscomponent.vue";
import FormUserscomponent from "./components/FormUserscomponent.vue";
import Orderscomponent from "./components/Orderscomponent.vue";
import Reportscomponent from "./components/Reportscomponent.vue";
import Settingscomponent from "./components/Settingscomponent.vue";
import BookForm from "./components/BookForm.vue";
import BookList from "./components/BookList.vue";
import BookItem from "./components/BookItem.vue";

const dashboard = [
  { name: "Home" },
  { name: "Book" },
  { name: "Users" },
  { name: "FormUsers" },
  { name: "Orders" },
  { name: "Reports" },
  { name: "Settings" },
];

const active = ref("");
</script>

<template>
  <div class="container">
    <aside class="sideBar">
      <h1>Dashboard</h1>
      <ul>
        <li v-for="el in dashboard" :key="el.name" @click="active = el.name">
          {{ el.name }}
        </li>
      </ul>
    </aside>

    <div class="body">
      <Homecomponent v-if="active == 'Home'" txt="titre" />
      <Bookcomponent v-if="active == 'Book'" bk="books" />
      <Userscomponent v-if="active == 'Users'" us="users" />
      <FormUserscomponent v-if="active == 'FormUsers'" fm="form" />
      <Orderscomponent v-if="active == 'Orders'" or="orders" />
      <Reportscomponent v-if="active == 'Reports'" re="reports" />
      <Settingscomponent v-if="active == 'Settings'" set="settings" />
    </div>
  </div>

  <!-- <BookList /> -->
  <!-- <BookItem /> -->
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: row;
  width: 80%;
}
aside {
  width: 20vw;
  background-color: #091b33;
  display: flex;
  flex-direction: column;
}
.body {
  display: flex;
  text-align: center;
}
h1 {
  color: #fff;
  text-align: center;
}
ul {
  width: 70%;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}
ul li {
  align-items: center;
  padding-block: 10px;
  list-style-type: none;
  text-align: center;
  color: #000;
  cursor: pointer;
  background-color: #fff;
  border-radius: 10px;
}
</style>
