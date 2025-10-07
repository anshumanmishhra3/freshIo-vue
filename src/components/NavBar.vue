<template>
  <header class="bg-white shadow-md">

    <nav class="flex items-center justify-evenly md:justify-between h-[5rem]">
      <!-- Logo -->
      <router-link :to="'/'">

      <img
        src="https://demo2.pavothemes.com/freshio/wp-content/uploads/2020/08/logo.svg"
        alt="logo"
        class="md:h-14 md:pl-12  h-14 cursor-pointer"
      >
      </router-link>
      <!-- Search bar -->
      <div
        class="hidden sm:flex py-5 border-2 rounded-2xl items-center h-8 pl-4 hover:bg-[#61df91]"
      >
        <i :class="['fas', 'fa-search', 'pl-4', 'h-4']"></i>
        <input
          type="search"
          class="search-bar pl-4"
          placeholder="Search products..."
          v-model="searchQuery"
        />
        <button class="px-4" @click="handleSearch">Search</button>
      </div>

      <!-- Icons -->
      
      <div class="flex items-center pl-[1rem] ml-[1.6rem] md:mr-[1.7rem] space-x-4">
        <!-- Profile Icon -->
        <router-link :to="'/login'">
        <div
          class="hidden sm:flex items-center justify-center w-10 h-10 border-2 border-green-500 rounded-full cursor-pointer profile-icon-hover"
        >
          <i v-if="auth.loggedin" @click="auth.handleLogout" class="fa fa-user text-2xl"></i>
          <button v-else class="rounded-xl p-3 text-white font-bold log-in-btn cursor-pointer">Login</button>
        </div>
      </router-link>
        

        <!-- Favorites Icon -->
        <router-link :to="'/wishlist'">
        <div
          class="md:flex relative text-center items-center justify-center md:w-10 md:h-10 w-14 h-14 border-2 border-red-500 rounded-full cursor-pointer favorite-icon-hover"
        > 
          <i class="fa fa-heart md:text-2xl text-4xl mt-[0.6rem] sm:mt-[0.3rem]"></i>
          <span
            class="absolute -top-1 -right-1 bg-red-500 text-white md:text-xs text-lg font-bold h-7 w-7 md:w-5 md:h-5 flex items-center justify-center rounded-full"
            >1</span
          >
        </div>
        </router-link>

        <!-- Cart Icon -->

        <router-link :to="'/cart'">
        <div
          class="md:flex relative text-center sm:items-center sm:justify-center  md:w-10 md:h-10 w-14 h-14 border-2 border-yellow-500 rounded-full cursor-pointer cart-icon-hover"
        >
          <i class="fa fa-shopping-cart sm:text-center text-3xl sm:mt-[0.1rem] mt-[0.6rem] sm:text-2xl"></i>
          <span
            class="absolute -top-1 -right-1 bg-yellow-500 text-white text-lg sm:text-xs font-bold md:h-5 md:w-5 sm:w-5 sm:h-5 h-7 w-7 flex items-center justify-center rounded-full"
            >{{ product.qty }}</span
          >
        </div>
        </router-link>

        <!-- Price -->
        <div class="hidden sm:flex items-center justify-center font-bold text-lg">
          ${{ (product.totalCount).toFixed(2) }}
        </div>
        <button
          class="flex md:hidden items-center  justify-center text-4xl font-bold"
          @click="toggleMenu"
        >
          &#9776;
        </button>
      </div>
    </nav>
  </header>
</template>

<script setup>
import { ref } from "vue";
import { productStore } from "../store/cart";
import { authStore } from "../store/auth";
const searchQuery = ref("");

const auth = authStore();
const product = productStore();

const handleSearch = () => {
  console.log("Searching for:", searchQuery.value);
};

const toggleMenu = () => {
  console.log("Hamburger menu toggled!");
}; 
</script>
