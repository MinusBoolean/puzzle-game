<script setup>
import { ref } from 'vue'
import HomeView from './components/HomeView.vue'
import GameView from './components/GameView.vue'
import CompletionModal from './components/CompletionModal.vue'

const gameStarted = ref(false)
const gameConfig = ref(null)
const gameResult = ref(null)

function startGame(config) {
  gameConfig.value = config
  gameStarted.value = true
  gameResult.value = null
}

function onGameComplete(result) {
  gameResult.value = result
}

function goHome() {
  gameStarted.value = false
  gameConfig.value = null
  gameResult.value = null
}

function restartGame() {
  gameResult.value = null
  gameStarted.value = false
  setTimeout(() => {
    gameStarted.value = true
  }, 50)
}
</script>

<template>
  <div class="app">
    <HomeView v-if="!gameStarted" @start="startGame" />
    <GameView
      v-else
      :config="gameConfig"
      @complete="onGameComplete"
      @home="goHome"
    />
    <CompletionModal
      v-if="gameResult"
      :result="gameResult"
      @restart="restartGame"
      @home="goHome"
    />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  overflow-x: hidden;
}

.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}
</style>
