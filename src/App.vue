<script setup>
import myApp from './views/myApp.vue';
import ProduitsList from './views/ProduitsList.vue';
import TagComponent from './views/tagComponent.vue';
</script>

<template>

  <myApp />
  <div class="container">
    <TagComponent />
    <ProduitsList />
  </div>
</template>
<style scoped>
.container{
  display: flex;
  width: 100%;
}
</style>


