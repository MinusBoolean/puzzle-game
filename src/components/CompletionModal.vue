<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  result: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['restart', 'home'])

const showConfetti = ref(false)
const confettiPieces = ref([])

function formatTime(ms) {
  const seconds = Math.floor(ms / 1000)
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins}分${secs}秒`
}

function generateConfetti() {
  const pieces = []
  const colors = ['#667eea', '#764ba2', '#f093fb', '#f5576c', '#4facfe', '#00f2fe', '#43e97b', '#fa709a']
  for (let i = 0; i < 50; i++) {
    pieces.push({
      id: i,
      color: colors[Math.floor(Math.random() * colors.length)],
      left: Math.random() * 100,
      delay: Math.random() * 2,
      duration: 2 + Math.random() * 2,
      size: 5 + Math.random() * 10,
      rotation: Math.random() * 360,
    })
  }
  return pieces
}

onMounted(() => {
  confettiPieces.value = generateConfetti()
  setTimeout(() => {
    showConfetti.value = true
  }, 100)
})
</script>

<template>
  <Teleport to="body">
    <div class="modal-overlay">
      <div class="modal">
        <div class="modal-header">
          <h2>恭喜完成！</h2>
          <div class="emoji">🎉</div>
        </div>

        <div class="modal-body">
          <div class="result-grid">
            <div class="result-item">
              <span class="result-label">难度</span>
              <span class="result-value">{{ result.gridSize }}x{{ result.gridSize }}</span>
            </div>
            <div class="result-item">
              <span class="result-label">用时</span>
              <span class="result-value">{{ formatTime(result.time) }}</span>
            </div>
            <div class="result-item">
              <span class="result-label">步数</span>
              <span class="result-value">{{ result.moves }} 步</span>
            </div>
          </div>
        </div>

        <div class="modal-footer">
          <button class="btn btn-secondary" @click="emit('home')">返回首页</button>
          <button class="btn btn-primary" @click="emit('restart')">再来一局</button>
        </div>
      </div>

      <div v-if="showConfetti" class="confetti-container">
        <div
          v-for="piece in confettiPieces"
          :key="piece.id"
          class="confetti"
          :style="{
            backgroundColor: piece.color,
            left: piece.left + '%',
            animationDelay: piece.delay + 's',
            animationDuration: piece.duration + 's',
            width: piece.size + 'px',
            height: piece.size + 'px',
            transform: `rotate(${piece.rotation}deg)`,
          }"
        ></div>
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

.modal {
  background: #fff;
  border-radius: 20px;
  padding: 30px;
  max-width: 400px;
  width: 90%;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.4s ease;
}

.modal-header {
  text-align: center;
  margin-bottom: 20px;
}

.modal-header h2 {
  font-size: 1.8rem;
  color: #333;
}

.emoji {
  font-size: 3rem;
  margin-top: 10px;
}

.result-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-bottom: 24px;
}

.result-item {
  text-align: center;
  padding: 16px;
  background: #f5f5f5;
  border-radius: 12px;
}

.result-label {
  display: block;
  font-size: 0.85rem;
  color: #666;
  margin-bottom: 8px;
}

.result-value {
  font-size: 1.3rem;
  font-weight: 600;
  color: #333;
}

.modal-footer {
  display: flex;
  gap: 12px;
}

.btn {
  flex: 1;
  padding: 14px;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #fff;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.5);
}

.btn-secondary {
  background: #f5f5f5;
  color: #666;
}

.btn-secondary:hover {
  background: #e0e0e0;
}

.confetti-container {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.confetti {
  position: absolute;
  top: -20px;
  border-radius: 2px;
  animation: confetti-fall 3s linear forwards;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes confetti-fall {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(100vh) rotate(720deg);
    opacity: 0;
  }
}
</style>
