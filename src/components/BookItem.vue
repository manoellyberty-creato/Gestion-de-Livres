<script setup>
import { computed } from "vue";

const emit = defineEmits(["remove"]);

const props = defineProps({
  livre: {
    type: Array,
    required: true,
    default: [],
  },
});

function removeBooks(el) {
  emit("remove", el);
}

const total = computed(() => {
  return props.livre.length;
});

</script>

<template>
  <p v-if="props.livre.length === 0">Aucun livre enrégistré</p>
  <ul v-else>
    <li v-for="(el, index) in props.livre" :key="el.id">
      {{ index + 1 }}.
      <span :class="[el.isRead ? 'isRead':'']">{{ el.title }}</span>
      <span :class="[el.isRead ? 'isRead':'']">{{ el.author }}</span>
      <span :class="[el.isRead ? 'isRead':'']">{{ el.years }}</span
      ><span :class="[el.isRead ? 'isRead':'']">{{ el.category }}</span
      ><button @click="el.isRead = !el.isRead">
        {{ el.isRead ? "Marquer non lu" : "Marquer lu" }}</button
      ><button @click="removeBooks(el)">x</button>
    </li>
  </ul>
  <p>
    <span>Total : {{ total }}</span>
  </p>
</template>

<style>
ul li {
  list-style-type: none;
}

.isRead{
    text-decoration: line-through;
}
</style>
