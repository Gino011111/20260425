<script setup>
import { ref } from 'vue'
import Randomizer from './components/Randomizer.vue'
import Scoreboard from './components/Scoreboard.vue'
import PresentationTimer from './components/PresentationTimer.vue'
import QuizTool from './components/QuizTool.vue'

const currentTool = ref(null) // null 表示顯示選單

const tools = [
  { id: 'random', name: '隨機抽籤', icon: '👥', component: Randomizer },
  { id: 'score', name: '積分榜', icon: '🏆', component: Scoreboard },
  { id: 'timer', name: '計時器', icon: '⏱️', component: PresentationTimer },
  { id: 'quiz', name: '數位測驗', icon: '📝', component: QuizTool },
]
</script>

<template>
  <div class="app-container">
    <div class="bg-glow"></div>
    <header class="main-header">
      <h1 class="title" @click="currentTool = null" style="cursor:pointer">
        Smart<span class="highlight">Class</span> Pro
      </h1>
    </header>
    
    <main class="content-area">
      <!-- 初始選單介面 -->
      <div v-if="!currentTool" class="menu-grid">
        <div v-for="tool in tools" :key="tool.id" class="menu-card glass-card" @click="currentTool = tool.id">
          <div class="menu-icon">{{ tool.icon }}</div>
          <div class="menu-name">{{ tool.name }}</div>
        </div>
      </div>

      <!-- 工具執行介面 -->
      <div v-else class="tool-view">
        <button class="btn-back" @click="currentTool = null">← 返回主選單</button>
        <KeepAlive>
          <component :is="tools.find(t => t.id === currentTool).component" class="glass-card active-tool" />
        </KeepAlive>
      </div>
    </main>
  </div>
</template>

<style>
:root {
  --primary: #00f2ff;
  --secondary: #7000ff;
  --bg-dark: #0f172a;
  --glass: rgba(30, 41, 59, 0.7);
}

body {
  margin: 0;
  background-color: var(--bg-dark);
  color: #e2e8f0;
  overflow-x: hidden;
}

.app-container {
  font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif;
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 20px;
  position: relative;
  z-index: 1;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
  padding: 20px;
}

.menu-card {
  text-align: center;
  padding: 50px 20px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.menu-card:hover { transform: scale(1.05); background: rgba(255,255,255,0.15); }
.menu-icon { font-size: 4rem; margin-bottom: 15px; }
.menu-name { font-size: 1.5rem; font-weight: bold; color: var(--primary); }

.tool-view { animation: slideUp 0.4s ease-out; }
.btn-back {
  position: relative;
  z-index: 100;
  margin-bottom: 25px;
  background: var(--primary);
  color: #0f172a;
  border: none;
  padding: 12px 24px;
  font-weight: 800;
  display: flex;
  align-items: center;
  border-radius: 12px;
  box-shadow: 0 0 20px rgba(0, 242, 255, 0.4);
  cursor: pointer;
}
.btn-back:hover {
  transform: translateX(-5px);
  box-shadow: 0 0 30px var(--primary);
  background: #fff;
}
.active-tool { max-width: 900px; margin: 0 auto; min-height: 500px; }

@keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

.bg-glow {
  position: fixed;
  top: 0; left: 0; width: 100%; height: 100%;
  background: radial-gradient(circle at 50% 50%, #1e293b 0%, #0f172a 100%);
  z-index: 0;
}

.main-header { text-align: center; margin-bottom: 50px; }
.title { font-size: 2.5rem; font-weight: 800; letter-spacing: 2px; margin: 0; color: #fff; }
.highlight { color: var(--primary); text-shadow: 0 0 20px rgba(0, 242, 255, 0.5); }
.subtitle { opacity: 0.6; margin-top: 10px; }

.tools-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  grid-auto-rows: min-content;
  gap: 30px;
  align-items: start;
}
.tools-grid.single-view { grid-template-columns: 1fr; max-width: 800px; margin: 0 auto; }

.glass-card {
  background: var(--glass);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 25px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  transition: transform 0.3s ease;
}
.glass-card:hover { transform: translateY(-5px); border-color: var(--primary); }

button {
  cursor: pointer;
  border: none;
  border-radius: 8px;
  transition: all 0.2s ease;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  padding: 8px 16px;
}
button:hover { background: var(--primary); color: #000; box-shadow: 0 0 15px var(--primary); }
</style>