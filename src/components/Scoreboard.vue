<script setup>
import { ref, computed } from 'vue';

const groups = ref([
  { name: '火星隊', score: 0 },
  { name: '土星隊', score: 0 },
]);
const newGroupName = ref('');

const addGroup = () => {
  if (!newGroupName.value) return;
  groups.value.push({ name: newGroupName.value, score: 0 });
  newGroupName.value = '';
};

const sortedGroups = computed(() => {
  return [...groups.value].sort((a, b) => b.score - a.score);
});

const updateScore = (group, amount) => {
  group.score += amount;
};
</script>

<template>
  <div class="tool-card">
    <h2 class="tool-title">🏆 小組競賽積分</h2>
    <div class="add-group-row">
      <input v-model="newGroupName" @keyup.enter="addGroup" placeholder="新組名..." class="custom-input small" />
      <button @click="addGroup">新增</button>
    </div>
    <TransitionGroup name="flip-list" tag="div" class="score-list">
      <div v-for="group in sortedGroups" :key="group.name" class="score-row">
        <span class="group-name">{{ group.name }}</span>
        <div class="controls">
          <button @click="updateScore(group, -1)" class="btn-minus">-</button>
          <span class="score">{{ group.score }}</span>
          <button @click="updateScore(group, 1)" class="btn-plus">+</button>
          <button @click="updateScore(group, 5)" class="btn-plus">+5</button>
        </div>
      </div>
    </TransitionGroup>
  </div>
</template>

<style scoped>
.tool-title { font-size: 1.5rem; margin-bottom: 20px; color: var(--primary); border-left: 4px solid var(--primary); padding-left: 15px; }
.score-list { display: flex; flex-direction: column; gap: 12px; }
.score-row { 
  display: flex; justify-content: space-between; align-items: center;
  padding: 15px 20px; background: rgba(255,255,255,0.05); border-radius: 12px;
}
.group-name { font-weight: 500; font-size: 1.1rem; }
.score { font-family: 'JetBrains Mono', monospace; font-weight: bold; font-size: 1.5rem; min-width: 60px; text-align: center; color: var(--primary); }
.controls button { width: 35px; height: 35px; border-radius: 50%; font-size: 1.2rem; display: inline-flex; justify-content: center; align-items: center; }

/* 動態排序動畫 */
.flip-list-move { transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1); }

.btn-plus:hover { background: #10b981; box-shadow: 0 0 15px #10b981; }
.btn-minus:hover { background: #ef4444; box-shadow: 0 0 15px #ef4444; }
</style>