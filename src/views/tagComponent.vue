<script setup>
import { defineProps, defineEmits } from "vue";

const props = defineProps({
  categories: { type: Array, required: true },
  selected: { type: String, default: "all" }
});

const emit = defineEmits(["update:selected"]);

const selectCategory = (cat) => {
  emit("update:selected", cat);
};
</script>

<template>
  <aside class="categories-aside">
    <h2>Catégories</h2>
    <ul>
      <li 
        v-for="cat in categories" 
        :key="cat" 
        :class="{active: selected === cat}" 
        @click="selectCategory(cat)"
      >
        {{ cat }}
      </li>
    </ul>
  </aside>
</template>

<style scoped>
.categories-aside {
  width: 200px;
  background-color: #1e1e2f;
  color: #fff;
  padding: 15px;
  border-radius: 10px;
}

.categories-aside h2 { margin-bottom: 10px; }
.categories-aside ul { list-style: none; padding: 0; margin: 0; }
.categories-aside li {
  padding: 8px;
  margin-bottom: 5px;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s;
}
.categories-aside li:hover { background-color: #ff6f61; }
.categories-aside li.active { background-color: #00e676; font-weight: bold; }
</style>
