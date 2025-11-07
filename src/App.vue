<template>
  <LoginScreen v-if="!loggedIn" @loginSuccess="enterGame" />
  <MemoryGame v-else />
</template>

<script setup>
  import {ref, onMounted} from 'vue';
  import LoginScreen from './components/LoginScreen.vue';
  import MemoryGame from './components/MemoryGame.vue';
  import './assets/reset.css';

  const loggedIn = ref(false);
  const playerName = ref("");

  function enterGame(name) {
    playerName.value = name;
    loggedIn.value = true;
}
</script>

<style>  
  #app {
  min-height: 100vh;
  margin: 0;  
}
</style>
