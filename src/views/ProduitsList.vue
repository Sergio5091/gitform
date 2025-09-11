<script setup>
import { onMounted, ref } from "vue";
import CategorieComponent from "./categorieComponent.vue";
const URL = "https://dummyjson.com/products"
const categorie = ref([])
onMounted(() => {
    fetch(URL)
        .then(response => {
            if (!response.ok) {
                throw new Error(`HTTP error! status: ${response.status}`);
            }
            return response.json();
        })
        .then(data => {
            console.log("ok", data);
            categorie.value = data;
        })
        .catch(error => {
            console.error('Error ', error);
        });
})

</script>
<template>
    <div class="container">
        <CategorieComponent :cate="categorie"/>
    </div>


</template>

<style scoped>

 
</style>
