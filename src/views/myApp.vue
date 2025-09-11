<script setup>
import Navbar from '@/components/Navbar.vue';

</script>

<template>
  <Navba />
  <nav class="navbar">
    <div class="logo">Ahn-Store</div>
    <ul class="nav-links">
      <li><a href="#accueil" class="nav-link"><i class="fas fa-home"></i> Accueil</a></li>
      <li><a href="#produits" class="nav-link"><i class="fas fa-shopping-bag"></i> Produits</a></li>
      <li><a href="#profil" class="nav-link"><i class="fas fa-user"></i> Profil</a></li>
    </ul>
  </nav>

</template>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #ffffff;
  padding: 15px 40px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.logo {
  font-size: 24px;
  font-weight: bold;
  color: #4a6cf7;
}

.nav-links {
  display: flex;
  list-style: none;
}

.nav-links li {
  margin: 0 15px;
}

.nav-links a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
  font-size: 16px;
  transition: color 0.3s;
  display: flex;
  align-items: center;
}

.nav-links a:hover {
  color: #4a6cf7;
}

.nav-links i {
  margin-right: 8px;
  font-size: 18px;

}
</style>
