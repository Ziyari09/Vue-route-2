<script setup>
import gambar from '../assets/back.png'
</script>

<template>
<h1>INi beranda </h1>
<!-- <router-link to="/" >kembali</router-link>
  -->

   <img @click="navigateToabout" :src="gambar" alt="" width="50px"> 
  <button @click="navigateToabout">Go to home</button>
</template>

<script>
export default {
    methods: {
        navigateToabout() {
            this.$router.push('/')
        }
    }
}


</script>