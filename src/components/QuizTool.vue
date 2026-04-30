<script setup>
import { ref, computed, watch } from 'vue';

const defaultQuestions = [
  { text: 'Vue.js 的作者是誰？', options: ['Evan You', 'Mark Zuckerberg', 'Elon Musk'], answer: 0, analysis: 'Evan You (尤雨溪) 於 2014 年發布 Vue。' },
  { text: 'Vue 3 主要使用的 API 風格是？', options: ['Option API', 'Composition API', 'Legacy API'], answer: 1, analysis: 'Vue 3 推薦使用 Composition API。' },
  { text: '哪一個指令用於雙向數據綁定？', options: ['v-bind', 'v-on', 'v-model'], answer: 2, analysis: 'v-model 是 Vue 處理雙向綁定的標準指令。' }
];

const customQuestionsJson = ref(JSON.stringify(defaultQuestions, null, 2)); // For user input
const quizQuestions = ref([]); // Questions currently in the quiz
const userAnswers = ref({});
const submitted = ref(false);
const quizStarted = ref(false); // To control quiz start/input view

// Function to load questions from JSON input
const loadQuestions = () => {
  try {
    const parsed = JSON.parse(customQuestionsJson.value);
    if (Array.isArray(parsed) && parsed.every(q => q.text && q.options)) {
      // 隨機打亂題目順序
      const shuffled = [...parsed].sort(() => Math.random() - 0.5);
      quizQuestions.value = shuffled.map((q, idx) => ({ ...q, id: idx + 1 }));
      startQuiz();
    } else {
      alert('格式錯誤：請確保題目包含 text 與 options 欄位。');
    }
  } catch (e) {
    alert('JSON 解析錯誤，請檢查格式。');
    console.error(e);
  }
};

const startQuiz = () => {
  if (quizQuestions.value.length === 0) {
    alert('請先載入題目！');
    return;
  }
  // Initialize userAnswers for new quiz
  userAnswers.value = {};
  quizQuestions.value.forEach(q => {
    userAnswers.value[q.id] = null;
  });
  submitted.value = false;
  quizStarted.value = true;
};

const restartQuiz = () => {
  startQuiz(); // Simply re-call startQuiz to reset and re-initialize
};

const backToSetup = () => {
  quizStarted.value = false;
  submitted.value = false;
  userAnswers.value = {};
  quizQuestions.value = [];
};

const score = computed(() => {
  if (!quizQuestions.value.length) return 0;
  let correctCount = 0;
  quizQuestions.value.forEach(q => {
    const userAns = userAnswers.value[q.id];
    if (userAns === q.answer) correctCount++;
  });
  return Math.round((correctCount / quizQuestions.value.length) * 100);
});

const getFeedback = computed(() => {
  if (score.value >= 90) {
    return { message: '恭喜你！表現非常出色！🎉', type: 'congratulations' };
  } else if (score.value >= 60) {
    return { message: '表現不錯，再接再厲！💪', type: 'encouragement' };
  } else {
    return { message: '需要再加強喔，別氣餒！📚', type: 'reminder' };
  }
});

// Helper to check if an answer is correct for review
const isAnswerCorrect = (q, userAns) => {
  return userAns === q.answer;
};

const getCorrectAnswerDisplay = (q) => {
  return q.options[q.answer];
};
const getUserAnswerDisplay = (q, userAns) => {
  return userAns !== null ? q.options[userAns] : '未作答';
};
</script>

<template>
  <div class="tool-card">
    <h2 class="tool-title">📝 即時數位測驗</h2>

    <!-- Question Input / Setup View -->
    <div v-if="!quizStarted" class="quiz-setup">
      <h3>自訂題目 (JSON 格式)</h3>
      <textarea v-model="customQuestionsJson" placeholder="請輸入題目 JSON 陣列..." class="custom-input" rows="10"></textarea>
      <button @click="loadQuestions" class="btn-action full">載入題目並開始測驗</button>
      <p class="json-hint">
        範例: `[{ "text": "題目", "options": ["A", "B"], "answer": 0, "analysis": "..." }]`
      </p>
    </div>

    <!-- Quiz Taking View -->
    <div v-else-if="quizStarted && !submitted" class="quiz-container">
      <div v-for="q in quizQuestions" :key="q.id" class="question-block">
        <p class="q-text"><span class="q-number">Q{{ q.id }}</span> {{ q.text }}</p>
        <div class="options">
          <label v-for="(opt, idx) in q.options" :key="idx" class="opt-label">
            <input type="radio" :name="'q-' + q.id" :value="idx" v-model="userAnswers[q.id]" class="radio-input">
            <span class="opt-text">{{ opt }}</span>
          </label>
        </div>
      </div>
      <div class="quiz-actions">
        <button @click="submitted = true" class="btn-action full">提交答案</button>
        <button @click="backToSetup" class="btn-reset">返回題目設定</button>
      </div>
    </div>

    <!-- Result / Review View -->
    <div v-else class="result-container text-center">
      <div class="score-display">得分: {{ score }}</div>
      <div :class="['feedback-message', getFeedback.type]">
        {{ getFeedback.message }}
      </div>

      <div class="review-section">
        <h3>測驗結果與解析</h3>
        <div v-for="q in quizQuestions" :key="q.id" class="feedback-block">
          <p class="q-text">{{ q.id }}. {{ q.text }}</p>
          <p :class="['user-answer', { 'correct': isAnswerCorrect(q, userAnswers[q.id]), 'incorrect': !isAnswerCorrect(q, userAnswers[q.id]) }]">
            你的答案: {{ getUserAnswerDisplay(q, userAnswers[q.id]) }}
          </p>
          <p class="correct-answer">
            正確答案: {{ getCorrectAnswerDisplay(q) }}
          </p>
          <div class="analysis">💡 解析: {{ q.analysis }}</div>
        </div>
      </div>
      <div class="quiz-actions">
        <button @click="restartQuiz" class="btn-action">重新挑戰</button>
        <button @click="backToSetup" class="btn-reset">返回題目設定</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.quiz-setup {
  margin-bottom: 20px;
}
.quiz-setup h3 {
  color: var(--primary);
  margin-bottom: 15px;
}
.json-hint {
  font-size: 0.85rem;
  color: #aaa;
  margin-top: 10px;
  line-height: 1.5;
  background: rgba(0,0,0,0.2);
  padding: 10px;
  border-radius: 8px;
  white-space: pre-wrap; /* Preserve whitespace and line breaks */
  font-family: monospace;
}

.tool-title { font-size: 1.5rem; margin-bottom: 20px; color: var(--primary); border-left: 4px solid var(--primary); padding-left: 15px; }
.question-block { margin-bottom: 25px; padding-bottom: 15px; border-bottom: 1px solid rgba(255,255,255,0.1); }
.q-text { font-size: 1.2rem; margin-bottom: 15px; display: flex; align-items: center; gap: 10px; }
.q-number { background: var(--primary); color: #000; padding: 2px 8px; border-radius: 6px; font-weight: bold; font-size: 0.9rem; }
.badge { font-size: 0.7rem; background: var(--secondary); padding: 2px 6px; border-radius: 4px; vertical-align: middle; }
.options { display: flex; flex-direction: column; gap: 8px; }
.opt-label { cursor: pointer; padding: 8px; border-radius: 6px; background: rgba(255,255,255,0.03); }
.opt-label:hover { background: rgba(255,255,255,0.1); }
.radio-input { accent-color: var(--primary); width: 18px; height: 18px; }
.score-display { font-size: 3rem; color: var(--primary); margin-bottom: 30px; font-weight: bold; }
.analysis { font-size: 0.9rem; color: #aaa; margin-top: 5px; font-style: italic; }
.full { width: 100%; margin-top: 20px; }

.quiz-actions {
  display: flex;
  gap: 15px;
  margin-top: 30px;
  justify-content: center;
}
.quiz-actions .btn-action, .quiz-actions .btn-reset {
  flex: 1;
  max-width: 200px;
}

.feedback-message {
  font-size: 1.8rem;
  font-weight: bold;
  margin-bottom: 30px;
  padding: 15px;
  border-radius: 10px;
  animation: popIn 0.5s ease-out;
}
.feedback-message.congratulations {
  color: #a7ff83; /* Light green */
  text-shadow: 0 0 15px #a7ff83;
  background: rgba(167, 255, 131, 0.1);
}
.feedback-message.encouragement {
  color: #ffeb3b; /* Yellow */
  text-shadow: 0 0 15px #ffeb3b;
  background: rgba(255, 235, 59, 0.1);
}
.feedback-message.reminder {
  color: #ff8a80; /* Light red */
  text-shadow: 0 0 15px #ff8a80;
  background: rgba(255, 138, 128, 0.1);
}

@keyframes popIn {
  0% { transform: scale(0.8); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

.review-section {
  text-align: left;
  margin-top: 40px;
  padding-top: 20px;
  border-top: 1px solid rgba(255,255,255,0.1);
}
.review-section h3 {
  color: var(--primary);
  margin-bottom: 20px;
}
.feedback-block {
  margin-bottom: 20px;
  padding: 15px;
  background: rgba(255,255,255,0.05);
  border-radius: 10px;
}
.feedback-block .q-text {
  font-weight: bold;
  color: #fff;
}
.user-answer {
  margin-top: 5px;
  font-size: 0.95rem;
}
.user-answer.correct {
  color: #a7ff83;
}
.user-answer.incorrect {
  color: #ff8a80;
}
.correct-answer {
  color: var(--primary);
  font-weight: 500;
  margin-top: 5px;
  font-size: 0.95rem;
}
</style>