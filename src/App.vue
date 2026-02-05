<script setup>
  import Header from './components/Header.vue';
  import Footer from './components/Footer.vue';
  import Main from '@/components/Main.vue';
  import { ref , onMounted} from 'vue';
  onMounted() ;
</script>

<template>
  <div id="app">
    <Header />
    <Main />
    <Footer />
     
  </div>
</template>

<style scoped> 

</style>