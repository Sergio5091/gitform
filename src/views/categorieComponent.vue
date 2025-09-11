<script setup>
import { ref, onMounted } from "vue";

const URL = "https://dummyjson.com/products";
const categorie = ref([]);

onMounted(async () => {
  try {
    const res = await fetch(URL);
    const data = await res.json();
    categorie.value = data.products;
  } catch (err) {
    console.error(err);
  }
});
</script>

<template>
  <div class="produits-container">
    <div class="produit-card" v-for="produit in categorie" :key="produit.id">
      <img :src="produit.thumbnail" :alt="produit.title" />
      <div class="produit-info">
        <h3>{{ produit.title }}</h3>
        <p class="price">{{ produit.price }} $</p>
        <p class="category">Catégorie : {{ produit.category }}</p>
        <p class="description">{{ produit.description }}</p>

        <div class="tags">
          <span v-for="tag in produit.tags" :key="tag" class="tag">{{ tag }}</span>
        </div>
        <button class="buy-btn">Ajouter</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.produits-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  padding: 20px;
}

/* Carte produit */
.produit-card {
  background-color: #1e1e2f;
  color: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  display: flex;
  flex-direction: column;
  transition: transform 0.2s, box-shadow 0.2s;
}

.produit-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.4);
}

.produit-card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

.produit-info {
  padding: 10px 15px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.produit-info h3 {
  font-size: 1.2rem;
  margin: 0;
}

.produit-info .price {
  font-weight: bold;
  color: #00e676;
}

.produit-info .category {
  font-size: 0.9rem;
  color: #bbb;
}

.produit-info .description {
  font-size: 0.85rem;
  color: #ddd;
  max-height: 50px;
  overflow: hidden;
  text-overflow: ellipsis;
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin: 5px 0;
}

.tag {
  background-color: #ff6f61;
  padding: 3px 8px;
  border-radius: 5px;
  font-size: 0.75rem;
  color: #fff;
}

.buy-btn {
  background-color: #00b0ff;
  border: none;
  color: #fff;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  margin-top: 10px;
  transition: background-color 0.2s;
}

.buy-btn:hover {
  background-color: #0091ea;
}
</style>
