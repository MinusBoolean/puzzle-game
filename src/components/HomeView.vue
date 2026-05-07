<script setup>
import { ref, computed } from 'vue'

const emit = defineEmits(['start'])

const selectedDifficulty = ref(4)
const selectedImage = ref(null)
const showUpload = ref(false)
const uploadedImageUrl = ref(null)

const difficulties = [
  { value: 3, label: '3x3', desc: '9块 - 简单' },
  { value: 4, label: '4x4', desc: '16块 - 中等' },
  { value: 5, label: '5x5', desc: '25块 - 困难' },
  { value: 6, label: '6x6', desc: '36块 - 专家' },
]

const presetImages = [
  { id: 'nature', name: '自然风光', color: '#4CAF50', pattern: 'nature' },
  { id: 'sunset', name: '日落美景', color: '#FF9800', pattern: 'sunset' },
  { id: 'ocean', name: '海洋世界', color: '#2196F3', pattern: 'ocean' },
  { id: 'flower', name: '花朵绽放', color: '#E91E63', pattern: 'flower' },
  { id: 'mountain', name: '高山流水', color: '#9C27B0', pattern: 'mountain' },
  { id: 'city', name: '城市夜景', color: '#607D8B', pattern: 'city' },
]

const imageSource = computed(() => {
  if (uploadedImageUrl.value) {
    return { url: uploadedImageUrl.value, name: '自定义图片' }
  }
  if (selectedImage.value) {
    const preset = presetImages.find(p => p.id === selectedImage.value)
    if (preset) {
      return { url: generatePresetImage(preset), name: preset.name }
    }
  }
  return null
})

function generatePresetImage(preset) {
  const canvas = document.createElement('canvas')
  canvas.width = 400
  canvas.height = 400
  const ctx = canvas.getContext('2d')
  
  switch (preset.pattern) {
    case 'nature':
      drawNature(ctx, canvas)
      break
    case 'sunset':
      drawSunset(ctx, canvas)
      break
    case 'ocean':
      drawOcean(ctx, canvas)
      break
    case 'flower':
      drawFlower(ctx, canvas)
      break
    case 'mountain':
      drawMountain(ctx, canvas)
      break
    case 'city':
      drawCity(ctx, canvas)
      break
  }
  
  return canvas.toDataURL()
}

function drawNature(ctx, canvas) {
  const w = canvas.width, h = canvas.height
  ctx.fillStyle = '#87CEEB'
  ctx.fillRect(0, 0, w, h * 0.6)
  ctx.fillStyle = '#4CAF50'
  ctx.fillRect(0, h * 0.6, w, h * 0.4)
  ctx.fillStyle = '#FFEB3B'
  ctx.beginPath()
  ctx.arc(w * 0.7, h * 0.2, 40, 0, Math.PI * 2)
  ctx.fill()
  ctx.fillStyle = '#2E7D32'
  for (let i = 0; i < 5; i++) {
    const x = w * 0.1 + i * w * 0.2
    ctx.beginPath()
    ctx.moveTo(x, h * 0.6)
    ctx.lineTo(x + 30, h * 0.35)
    ctx.lineTo(x + 60, h * 0.6)
    ctx.fill()
  }
}

function drawSunset(ctx, canvas) {
  const w = canvas.width, h = canvas.height
  const gradient = ctx.createLinearGradient(0, 0, 0, h)
  gradient.addColorStop(0, '#FF5722')
  gradient.addColorStop(0.5, '#FF9800')
  gradient.addColorStop(1, '#4CAF50')
  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, w, h)
  ctx.fillStyle = '#FFF176'
  ctx.beginPath()
  ctx.arc(w / 2, h * 0.4, 50, 0, Math.PI * 2)
  ctx.fill()
  ctx.fillStyle = '#795548'
  ctx.fillRect(0, h * 0.7, w, h * 0.3)
}

function drawOcean(ctx, canvas) {
  const w = canvas.width, h = canvas.height
  const gradient = ctx.createLinearGradient(0, 0, 0, h)
  gradient.addColorStop(0, '#2196F3')
  gradient.addColorStop(1, '#0D47A1')
  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, w, h)
  ctx.fillStyle = '#FFF'
  for (let i = 0; i < 8; i++) {
    const y = h * 0.3 + i * 30
    ctx.beginPath()
    ctx.moveTo(0, y)
    for (let x = 0; x < w; x += 10) {
      ctx.lineTo(x, y + Math.sin(x * 0.05 + i) * 10)
    }
    ctx.stroke()
  }
  ctx.fillStyle = '#FFD54F'
  ctx.beginPath()
  ctx.arc(w * 0.8, h * 0.15, 30, 0, Math.PI * 2)
  ctx.fill()
}

function drawFlower(ctx, canvas) {
  const w = canvas.width, h = canvas.height
  ctx.fillStyle = '#C8E6C9'
  ctx.fillRect(0, 0, w, h)
  const colors = ['#E91E63', '#FF5722', '#9C27B0', '#F44336', '#FF9800']
  for (let i = 0; i < 5; i++) {
    const cx = w * 0.2 + (i % 3) * w * 0.3
    const cy = h * 0.25 + Math.floor(i / 3) * h * 0.5
    for (let p = 0; p < 6; p++) {
      ctx.fillStyle = colors[i]
      ctx.beginPath()
      const angle = (p / 6) * Math.PI * 2
      ctx.ellipse(cx + Math.cos(angle) * 25, cy + Math.sin(angle) * 25, 20, 12, angle, 0, Math.PI * 2)
      ctx.fill()
    }
    ctx.fillStyle = '#FFEB3B'
    ctx.beginPath()
    ctx.arc(cx, cy, 12, 0, Math.PI * 2)
    ctx.fill()
  }
}

function drawMountain(ctx, canvas) {
  const w = canvas.width, h = canvas.height
  ctx.fillStyle = '#90CAF9'
  ctx.fillRect(0, 0, w, h * 0.5)
  ctx.fillStyle = '#8BC34A'
  ctx.fillRect(0, h * 0.5, w, h * 0.5)
  ctx.fillStyle = '#795548'
  ctx.beginPath()
  ctx.moveTo(0, h)
  ctx.lineTo(w * 0.25, h * 0.3)
  ctx.lineTo(w * 0.5, h)
  ctx.fill()
  ctx.beginPath()
  ctx.moveTo(w * 0.3, h)
  ctx.lineTo(w * 0.6, h * 0.2)
  ctx.lineTo(w, h)
  ctx.fill()
  ctx.fillStyle = '#FFF'
  ctx.beginPath()
  ctx.moveTo(w * 0.55, h * 0.25)
  ctx.lineTo(w * 0.6, h * 0.2)
  ctx.lineTo(w * 0.65, h * 0.25)
  ctx.fill()
}

function drawCity(ctx, canvas) {
  const w = canvas.width, h = canvas.height
  ctx.fillStyle = '#1A237E'
  ctx.fillRect(0, 0, w, h)
  ctx.fillStyle = '#FFD54F'
  for (let i = 0; i < 50; i++) {
    ctx.beginPath()
    ctx.arc(Math.random() * w, Math.random() * h * 0.4, 1.5, 0, Math.PI * 2)
    ctx.fill()
  }
  ctx.fillStyle = '#FFEB3B'
  ctx.beginPath()
  ctx.arc(w * 0.8, h * 0.15, 25, 0, Math.PI * 2)
  ctx.fill()
  const buildings = [0.6, 0.8, 0.5, 0.9, 0.7, 0.85, 0.55]
  const bw = w / buildings.length
  buildings.forEach((bh, i) => {
    ctx.fillStyle = '#37474F'
    ctx.fillRect(i * bw + 2, h * (1 - bh), bw - 4, h * bh)
    ctx.fillStyle = '#FFEB3B'
    for (let wy = h * (1 - bh) + 10; wy < h - 10; wy += 15) {
      for (let wx = i * bw + 8; wx < (i + 1) * bw - 8; wx += 12) {
        if (Math.random() > 0.3) ctx.fillRect(wx, wy, 6, 8)
      }
    }
  })
}

function handleImageUpload(event) {
  const file = event.target.files[0]
  if (!file) return
  
  if (!file.type.startsWith('image/')) {
    alert('请上传图片文件')
    return
  }
  
  const reader = new FileReader()
  reader.onload = (e) => {
    const img = new Image()
    img.onload = () => {
      const canvas = document.createElement('canvas')
      canvas.width = 400
      canvas.height = 400
      const ctx = canvas.getContext('2d')
      const size = Math.min(img.width, img.height)
      const sx = (img.width - size) / 2
      const sy = (img.height - size) / 2
      ctx.drawImage(img, sx, sy, size, size, 0, 0, 400, 400)
      uploadedImageUrl.value = canvas.toDataURL()
      selectedImage.value = null
    }
    img.src = e.target.result
  }
  reader.readAsDataURL(file)
}

function startGame() {
  if (!imageSource.value) {
    alert('请先选择一张图片')
    return
  }
  
  emit('start', {
    gridSize: selectedDifficulty.value,
    image: imageSource.value,
  })
}
</script>

<template>
  <div class="home">
    <h1 class="title">拼图游戏</h1>
    <p class="subtitle">选择难度和图片，开始挑战吧！</p>

    <div class="card">
      <h2>选择难度</h2>
      <div class="difficulty-grid">
        <button
          v-for="d in difficulties"
          :key="d.value"
          class="diff-btn"
          :class="{ active: selectedDifficulty === d.value }"
          @click="selectedDifficulty = d.value"
        >
          <span class="diff-label">{{ d.label }}</span>
          <span class="diff-desc">{{ d.desc }}</span>
        </button>
      </div>
    </div>

    <div class="card">
      <h2>选择图片</h2>
      
      <div class="tab-buttons">
        <button
          class="tab-btn"
          :class="{ active: !showUpload }"
          @click="showUpload = false"
        >
          预设图库
        </button>
        <button
          class="tab-btn"
          :class="{ active: showUpload }"
          @click="showUpload = true"
        >
          上传图片
        </button>
      </div>

      <div v-if="!showUpload" class="preset-grid">
        <div
          v-for="img in presetImages"
          :key="img.id"
          class="preset-item"
          :class="{ selected: selectedImage === img.id }"
          @click="selectedImage = img.id; uploadedImageUrl = null"
        >
          <img :src="generatePresetImage(img)" :alt="img.name" />
          <span class="preset-name">{{ img.name }}</span>
        </div>
      </div>

      <div v-else class="upload-area">
        <label class="upload-btn">
          <input type="file" accept="image/*" @change="handleImageUpload" hidden />
          <span v-if="!uploadedImageUrl">选择图片上传</span>
          <img v-else :src="uploadedImageUrl" alt="上传的图片" class="preview-img" />
        </label>
        <p class="upload-hint">支持 JPG、PNG 格式，图片将被裁剪为正方形</p>
      </div>
    </div>

    <button
      class="start-btn"
      :disabled="!imageSource"
      @click="startGame"
    >
      开始游戏
    </button>
  </div>
</template>

<style scoped>
.home {
  max-width: 600px;
  width: 100%;
  text-align: center;
}

.title {
  font-size: 2.5rem;
  color: #fff;
  margin-bottom: 8px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
}

.subtitle {
  color: rgba(255,255,255,0.8);
  margin-bottom: 24px;
}

.card {
  background: #fff;
  border-radius: 16px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
}

.card h2 {
  font-size: 1.25rem;
  color: #333;
  margin-bottom: 16px;
}

.difficulty-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.diff-btn {
  padding: 12px 8px;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  background: #fff;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.diff-btn:hover {
  border-color: #667eea;
  background: #f5f5ff;
}

.diff-btn.active {
  border-color: #667eea;
  background: #667eea;
  color: #fff;
}

.diff-label {
  font-weight: 600;
  font-size: 1.1rem;
}

.diff-desc {
  font-size: 0.75rem;
  opacity: 0.8;
  margin-top: 4px;
}

.tab-buttons {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
}

.tab-btn {
  flex: 1;
  padding: 10px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  background: #fff;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.2s;
}

.tab-btn.active {
  border-color: #667eea;
  background: #667eea;
  color: #fff;
}

.preset-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

.preset-item {
  cursor: pointer;
  border-radius: 10px;
  overflow: hidden;
  border: 3px solid transparent;
  transition: all 0.2s;
}

.preset-item:hover {
  transform: scale(1.03);
}

.preset-item.selected {
  border-color: #667eea;
  box-shadow: 0 0 0 2px #667eea;
}

.preset-item img {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  display: block;
}

.preset-name {
  display: block;
  padding: 8px;
  background: #f5f5f5;
  font-size: 0.85rem;
  color: #333;
}

.upload-area {
  text-align: center;
  padding: 20px 0;
}

.upload-btn {
  display: inline-block;
  padding: 20px 40px;
  border: 2px dashed #ccc;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.2s;
  color: #666;
}

.upload-btn:hover {
  border-color: #667eea;
  color: #667eea;
}

.preview-img {
  width: 150px;
  height: 150px;
  object-fit: cover;
  border-radius: 8px;
}

.upload-hint {
  margin-top: 12px;
  font-size: 0.8rem;
  color: #999;
}

.start-btn {
  width: 100%;
  padding: 16px;
  font-size: 1.2rem;
  font-weight: 600;
  color: #fff;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.2s;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.start-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.5);
}

.start-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
