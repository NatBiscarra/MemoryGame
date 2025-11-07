<template>
    <form class="login-form" @submit.prevent="startGame">
      <div class="login__header">
        <img src="../assets/images/logo.png" alt="logo">
        <img src="../assets/images/ave_logo.png" alt="aves">
        <h1>Memory Game</h1>
      </div>
      <input type="text" placeholder="Name" class="login__input" v-model="playerName"/>
      <button type="submit" class="login__button" :disabled="playerName.length === 0">Play</button>
    </form>
</template>

<script>
import {ref} from 'vue'; 

export default {  
  name: "LoginScreen",
  data() {
    return {
      playerName: "",
    };
  },

  methods: {
    startGame() {
      // salva o nome no localStorage
      localStorage.setItem("player", this.playerName);

      // em vez de window.location, avisamos o componente pai
      this.$emit("loginSuccess");
    }
  }
};
</script>

<style scoped>
.login-form {
  align-items: center;
  display: flex;
  flex-direction: column;
  height: 100vh;
  justify-content: center;
}

.login__header {
  align-items: center;
  display: flex;
  flex-direction: column;
  justify-content: center;
  margin-bottom: 50px;
}

.login__header img {
  width: 250px;
}

.login__header h1 {
  color: #333;
  font-size: 1.5em;
}

.login__input {
  border: 2px solid #333;
  border-radius: 8px;
  color: #333;
  font-size: 1em;
  margin-bottom: 15px;
  max-width: 300px;
  outline: none;
  padding: 15px;
  width: 100%;
}

.login__button {
  background-color: #831c9f;
  border: 3px solid #b2df28;
  border-radius: 8px;
  color: #fff;
  cursor: pointer;
  font-size: 1em;
  max-width: 300px;
  padding: 15px;
  width: 100%;
}

.login__button:disabled {
  background-color: #eee;
  border: 2px solid #969595;
  color: #aaa;
  cursor: auto;
}
</style>