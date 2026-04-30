<script setup>
import { ref, onUnmounted } from 'vue';

const timeLeft = ref(300); // 預設 5 分鐘
const timer = ref(null);
const isRunning = ref(false);

const formatTime = (seconds) => {
  const mins = Math.floor(seconds / 60);
  const secs = seconds % 60;
  return `${mins}:${secs.toString().padStart(2, '0')}`;
};

const startTimer = () => {
  if (isRunning.value) return;
  isRunning.value = true;
  timer.value = setInterval(() => {
    if (timeLeft.value > 0) timeLeft.value--;
    else stopTimer();
  }, 1000);
};

const stopTimer = () => {
  clearInterval(timer.value);
  isRunning.value = false;
};

const setTimer = (seconds) => {
  stopTimer();
  timeLeft.value = seconds;
};

onUnmounted(() => stopTimer());
</script>

<template>
  <div class="tool-card text-center">
    <h2 class="tool-title">⏱️ 報告計時器</h2>
    <div class="presets">
      <button @click="setTimer(180)">3分</button>
      <button @click="setTimer(300)">5分</button>
      <button @click="setTimer(600)">10分</button>
    </div>
    <div class="display" :class="{ 'warning': timeLeft < 60 }">{{ formatTime(timeLeft) }}</div>
    <div class="buttons">
      <button v-if="!isRunning" @click="startTimer" class="btn-start">START</button>
      <button v-else @click="stopTimer" class="btn-pause">PAUSE</button>
      <button @click="setTimer(300)" class="btn-reset">RESET</button>
    </div>
  </div>
</template>

<style scoped>
.tool-title { font-size: 1.5rem; margin-bottom: 20px; color: var(--primary); border-left: 4px solid var(--primary); padding-left: 15px; text-align: left; }
.display { font-size: 5rem; font-family: 'JetBrains Mono', monospace; color: var(--primary); margin: 30px 0; text-shadow: 0 0 30px rgba(0, 242, 255, 0.4); transition: color 0.3s; }
.display.warning { color: #ff4757; text-shadow: 0 0 30px rgba(255, 71, 87, 0.4); }
.text-center { text-align: center; }
.buttons button { margin: 0 10px; padding: 12px 25px; font-weight: bold; letter-spacing: 1px; }
.btn-start { border: 1px solid var(--primary); color: var(--primary); }
</style>