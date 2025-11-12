<template>
  <header class="navbar">
    <div class="navbar__container">
      
      <!-- Logo + Name -->
      <div class="navbar__brand">
        <img src="@/assets/logo.png" alt="Company Logo" class="navbar__logo" />
        <span class="navbar__name"> WIGLESWORTH-RINDOM 
          INSURANCE AGENCY </span>
      </div>

      <!-- Navigation Links -->
      <nav :class="['navbar__menu', { 'is-active': isMenuOpen }]">
        <a href="#" class="navbar__link">Home</a>
        <a href="#" class="navbar__link">Blog</a>
        <a href="#" class="navbar__link">Products</a>
        <a href="#" class="navbar__link">About Us</a>
        <a href="#" class="navbar__link">Contact Us</a>
      </nav> 
    

      <!-- Call Button -->
      <div class="navbar__cta">
        <a href="tel:+1234567890" class="call-btn">
          <i class="fa-solid fa-phone"></i>
          <span>+1 234 567 890</span>
        </a>
      </div>
<!-- Mobile Toggle -->
<div class="navbar__toggle" @click="toggleMenu">
  <i :class="isMenuOpen ? 'fa-solid fa-xmark' : 'fa-solid fa-bars'"></i>
</div>
    </div>
  </header>
</template>

<script setup>
import { ref } from "vue";

const isMenuOpen = ref(false);

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};
</script>

<style lang="scss" scoped>
@use "../styles/navbar.scss";
</style>

