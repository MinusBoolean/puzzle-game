<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  config: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['complete', 'home'])

const gridSize = props.config.gridSize
const totalPieces = gridSize * gridSize
const pieces = ref([])
const selectedPiece = ref(null)
const moves = ref(0)
const startTime = ref(Date.now())
const elapsedTime = ref(0)
let timer = null

const isComplete = computed(() => {
  return pieces.value.every((piece, index) => piece === index)
})

const elapsedFormatted = computed(() => {
  const seconds = Math.floor(elapsedTime.value / 1000)
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`
})

function initGame() {
  pieces.value = Array.from({ length: totalPieces }, (_, i) => i)
  shufflePieces()
  startTime.value = Date.now()
  moves.value = 0
  elapsedTime.value = 0
  selectedPiece.value = null
}

function shufflePieces() {
  const arr = [...pieces.value]
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[arr[i], arr[j]] = [arr[j], arr[i]]
  }
  
  const solved = arr.every((val, idx) => val === idx)
  if (solved) {
    shufflePieces()
    return
  }
  
  pieces.value = arr
}

function handlePieceClick(index) {
  if (selectedPiece.value === null) {
    selectedPiece.value = index
  } else if (selectedPiece.value === index) {
    selectedPiece.value = null
  } else {
    swapPieces(selectedPiece.value, index)
    selectedPiece.value = null
    moves.value++
  }
}

function swapPieces(a, b) {
  ;[pieces.value[a], pieces.value[b]] = [pieces.value[b], pieces.value[a]]
  
  if (isComplete.value) {
    clearInterval(timer)
    emit('complete', {
      moves: moves.value,
      time: elapsedTime.value,
      gridSize: gridSize,
    })
  }
}

function updateTimer() {
  elapsedTime.value = Date.now() - startTime.value
}

onMounted(() => {
  initGame()
  timer = setInterval(updateTimer, 100)
})

onUnmounted(() => {
  clearInterval(timer)
})

function getPieceStyle(pieceIndex) {
  const row = Math.floor(pieceIndex / gridSize)
  const col = pieceIndex % gridSize
  const percentage = 100 / (gridSize - 1)
  return {
    backgroundImage: `url(${props.config.image.url})`,
    backgroundSize: `${gridSize * 100}%`,
    backgroundPosition: `${col * percentage}% ${row * percentage}%`,
  }
}
</script>

<template>
  <div class="game">
    <header class="game-header">
      <button class="home-btn" @click="emit('home')">返回首页</button>
      <div class="stats">
        <div class="stat">
          <span class="stat-label">步数</span>
          <span class="stat-value">{{ moves }}</span>
        </div>
        <div class="stat">
          <span class="stat-label">时间</span>
          <span class="stat-value">{{ elapsedFormatted }}</span>
        </div>
        <div class="stat">
          <span class="stat-label">难度</span>
          <span class="stat-value">{{ gridSize }}x{{ gridSize }}</span>
        </div>
      </div>
    </header>

    <main class="game-main">
      <div class="puzzle-container">
        <div
          class="puzzle-grid"
          :style="{ gridTemplateColumns: `repeat(${gridSize}, 1fr)` }"
        >
          <div
            v-for="(piece, index) in pieces"
            :key="index"
            class="puzzle-piece"
            :class="{ selected: selectedPiece === index }"
            :style="getPieceStyle(piece)"
            @click="handlePieceClick(index)"
          >
            <span class="piece-number">{{ piece + 1 }}</span>
          </div>
        </div>
      </div>

      <div class="reference">
        <h3>原图参考</h3>
        <img :src="config.image.url" :alt="config.image.name" />
      </div>
    </main>
  </div>
</template>

<style scoped>
.game {
  width: 100%;
  max-width: 900px;
}

.game-header {
  background: #fff;
  border-radius: 16px;
  padding: 16px 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}

.home-btn {
  padding: 8px 16px;
  border: none;
  background: #f5f5f5;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.9rem;
  color: #666;
  transition: all 0.2s;
}

.home-btn:hover {
  background: #e0e0e0;
}

.stats {
  display: flex;
  gap: 24px;
}

.stat {
  text-align: center;
}

.stat-label {
  display: block;
  font-size: 0.75rem;
  color: #999;
}

.stat-value {
  font-size: 1.2rem;
  font-weight: 600;
  color: #333;
}

.game-main {
  display: flex;
  gap: 24px;
  align-items: flex-start;
  flex-wrap: wrap;
  justify-content: center;
}

.puzzle-container {
  background: #fff;
  border-radius: 16px;
  padding: 16px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}

.puzzle-grid {
  display: grid;
  gap: 3px;
  width: min(70vw, 500px);
  height: min(70vw, 500px);
}

.puzzle-piece {
  background-size: cover;
  background-position: center;
  cursor: pointer;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.15s;
  position: relative;
  overflow: hidden;
  user-select: none;
}

.puzzle-piece::before {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.1);
  opacity: 0;
  transition: opacity 0.15s;
}

.puzzle-piece:hover::before {
  opacity: 1;
}

.puzzle-piece.selected {
  box-shadow: 0 0 0 3px #667eea, 0 0 15px rgba(102,126,234,0.5);
  transform: scale(0.95);
}

.piece-number {
  position: absolute;
  bottom: 4px;
  right: 6px;
  font-size: 0.7rem;
  color: rgba(255,255,255,0.9);
  background: rgba(0,0,0,0.4);
  padding: 2px 5px;
  border-radius: 4px;
  opacity: 0;
  transition: opacity 0.2s;
}

.puzzle-piece:hover .piece-number,
.puzzle-piece.selected .piece-number {
  opacity: 1;
}

.reference {
  background: #fff;
  border-radius: 16px;
  padding: 16px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  text-align: center;
}

.reference h3 {
  font-size: 1rem;
  color: #333;
  margin-bottom: 12px;
}

.reference img {
  width: 200px;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
}
</style>
