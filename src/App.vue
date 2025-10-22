<template>
  <div class="flex flex-1 min-h-screen">
    <div  id="sidebar">
      <Sidebar />
    </div>

    <div id="wrapper">
      <div id="inner-wrapper">
        <router-view />
      </div>
    </div>
  </div>
</template>

<style scoped>
  
  #wrapper{
    background-color: #111;
    width: 100%;    
  }

  #inner-wrapper{
    width: 80%;
  }

  @media only screen and (max-width: 1366px){
    #inner-wrapper{
        width: 100%;
    }
  }
  
</style>

<script setup>
import Sidebar from './components/Sidebar.vue';
</script>
