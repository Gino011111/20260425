<script setup>
import { ref } from 'vue';

const studentList = ref('王大明\n李小華\n張阿榮\n陳美美\n趙子龍');
const groupCount = ref(2);
const results = ref([]);
const isSpinning = ref(false);
const currentLucky = ref('');
const excludeWinner = ref(true);

const drawSingle = () => {
  const students = studentList.value.split('\n').filter(s => s.trim() !== '');
  if (students.length === 0) return;
  
  isSpinning.value = true;
  let counter = 0;
  const interval = setInterval(() => {
    currentLucky.value = students[Math.floor(Math.random() * students.length)];
    counter++;
    if (counter > 20) {
      clearInterval(interval);
      isSpinning.value = false;
      if (excludeWinner.value) {
        studentList.value = students.filter(s => s !== currentLucky.value).join('\n');
      }
    }
  }, 50);
};

const shuffleGroups = () => {
  const students = studentList.value.split('\n').filter(s => s.trim() !== '');
  const shuffled = [...students].sort(() => Math.random() - 0.5);
  const newGroups = Array.from({ length: groupCount.value }, () => []);

  shuffled.forEach((student, index) => {
    newGroups[index % groupCount.value].push(student);
  });
  results.value = newGroups;
};
</script>

<template>
  <div class="tool-card">
    <h2 class="tool-title">👥 自動分組系統</h2>
    
    <div class="drawing-display" v-if="isSpinning || currentLucky">
      <div class="lucky-name" :class="{ 'winner-pop': !isSpinning }">{{ currentLucky || '準備抽籤...' }}</div>
      <button v-if="!isSpinning && currentLucky" @click="currentLucky = ''" class="btn-clear">清除結果</button>
    </div>

    <textarea v-model="studentList" placeholder="請輸入學生名單 (一人一行)..." class="custom-input" rows="5"></textarea>
    
    <div class="input-row">
      <button @click="drawSingle" :disabled="isSpinning" class="btn-action draw">隨機抽一位</button>
      <input type="number" v-model="groupCount" min="2" class="custom-input small" />
      <button @click="shuffleGroups" class="btn-action">執行隨機分組</button>
    </div>
    <label class="checkbox-ui">
      <input type="checkbox" v-model="excludeWinner"> 抽中後從名單移除
    </label>

    <div v-if="results.length" class="results">
      <div v-for="(group, idx) in results" :key="idx" class="group-box">
        <h3>第 {{ idx + 1 }} 組</h3>
        <ul>
          <li v-for="member in group" :key="member">{{ member }}</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tool-title { font-size: 1.5rem; margin-bottom: 20px; color: var(--primary); border-left: 4px solid var(--primary); padding-left: 15px; }
.custom-input { width: 100%; background: rgba(0,0,0,0.2); border: 1px solid rgba(255,255,255,0.1); border-radius: 8px; color: white; padding: 12px; margin-bottom: 15px; box-sizing: border-box; }
.custom-input:focus { border-color: var(--primary); outline: none; }
.input-row { display: flex; gap: 10px; margin-bottom: 20px; }
.small { width: 80px; margin-bottom: 0; }
.btn-action { flex: 1; background: var(--secondary); font-weight: bold; }
.results { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 20px; }
.group-box { background: rgba(255,255,255,0.05); border: 1px solid var(--primary); padding: 15px; border-radius: 12px; min-width: 140px; }
.group-box h3 { margin-top: 0; color: var(--primary); font-size: 1rem; }
.group-box ul { padding-left: 20px; margin-bottom: 0; }
</style>