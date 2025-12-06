<script setup lang="ts">
import { ref } from 'vue'

const expression = ref('')
const setSubscription = ref(false)
</script>

<template>
  <h1 style="text-align: center; margin: 10rem auto 2rem auto">Calculator ++</h1>
  <div class="calculator-box" v-if="!setSubscription">
    <h1>{{ expression }}</h1>

    <div>
      <!-- number grid -->
      <div class="number-button">
        <button @click="expression += '1'">1</button>
        <button @click="expression += '2'">2</button>
        <button @click="expression += '3'">3</button>
        <button @click="expression += '4'">4</button>
        <button @click="expression += '5'">5</button>
        <button @click="expression += '6'">6</button>
        <button @click="expression += '7'">7</button>
        <button @click="expression += '8'">8</button>
        <button @click="expression += '9'">9</button>
        <button @click="expression += '0'">0</button>
        <button @click="expression += '.'">.</button>
        <button @click="setSubscription = true">=</button>
      </div>
      <!-- operator grid -->
      <div class="operator-button">
        <button @click="expression += '+'">+</button>
        <button @click="expression += '-'">-</button>
        <button @click="expression += '*'">*</button>
        <button @click="expression += '/'">/</button>
      </div>
    </div>
  </div>
  <div v-else class="calculator-box">
    <h1 style="text-align: center">Subscribe to use our calculator!</h1>
    <a
      style="text-align: center; display: block"
      target="_blank"
      href="https://lynk.id/kalokaradia8/s/5qg6q6z6mdjx"
      >Subscribe Now!</a
    >
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap');

body {
  font-family: 'Inter', sans-serif;
}

.calculator-box {
  width: 350px;
  margin: 0 auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.calculator-box h1 {
  text-align: right;
}
.calculator-box > div {
  display: flex;
  justify-content: space-between;
  gap: 15px;
}

.number-button {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 5px;
  width: 70%;
}

.operator-button {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 5px;
  width: 30%;
}
</style>
