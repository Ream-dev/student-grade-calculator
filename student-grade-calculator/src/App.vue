<script setup>
import { ref, computed, watch } from 'vue'
import './assets/App.css'

// State variables

const studentName = ref('Reamjr')
const scores = ref([80, 90, 75])
const passMark = ref(50)
const newScore = ref('')

// Methods

const addScore = () => {
  const score = Number(newScore.value)
  if (!isNaN(score) && score >= 0 && score <= 100) {
    scores.value.push(score)
    newScore.value = ''
  }
}

// Remove score by index

const removeScore = (index) => {
  scores.value.splice(index, 1)
}

// Computed properties

const average = computed(() => {
  if (scores.value.length === 0) return 0
  const total = scores.value.reduce((sum, score) => sum + score, 0)
  return (total / scores.value.length).toFixed(2)
})

const highest = computed(() => {
  if (scores.value.length === 0) return 0
  return Math.max(...scores.value)
})

const lowest = computed(() => {
  if (scores.value.length === 0) return 0
  return Math.min(...scores.value)
})
// Determine letter grade based on average score
const grade = computed(() => {
  const avg = Number(average.value)
  if (avg >= 100) return 'A+'
  if (avg >= 90) return 'A'
  if (avg >= 80) return 'B'
  if (avg >= 70) return 'C'
  if (avg >= 60) return 'D'
  if (avg >= 50) return 'E'
  return 'F'
})
// what pass mark is set to and if average is above or equal to it
const isPassing = computed(() => {
  return Number(average.value) >= passMark.value
})

const summary = computed(() => {
  return `${studentName.value} | Avg: ${average.value} | Grade: ${grade.value} | ${
    isPassing.value ? 'PASSING' : 'FAILING'
  }`
})
// Watch scores and save to localStorage
watch(
  scores,
  (newScores) => {
    localStorage.setItem('scores', JSON.stringify(newScores))
  },
  { deep: true }
)
// Load scores from localStorage on app start
const savedScores = localStorage.getItem('scores')
if (savedScores) {
  scores.value = JSON.parse(savedScores)
}
</script>

<template>
  <div class="container">
    <div class="header">
      <h1>Student Grade Calculator</h1>
      <span class="header-sub">Track scores & performance</span>
    </div>

    <div class="card">
      <div class="card-label">Student Info</div>
      <div class="field-grid">
        <div class="field">
          <label>Student Name</label>
          <input v-model="studentName" placeholder="Enter name" />
        </div>
        <div class="field">
          <label>Pass Mark</label>
          <input type="number" v-model="passMark" placeholder="50" />
        </div>
      </div>

      <div class="card-label" style="margin-top: 1.25rem;">Add Score</div>
      <div class="add-row">
        <div class="field" style="flex: 1;">
          <input
            type="number"
            v-model="newScore"
            placeholder="Enter score (0–100)"
            @keyup.enter="addScore"
          />
        </div>
        <button class="add-btn" @click="addScore">+ Add</button>
      </div>
    </div>

    <div class="card">
      <div class="card-label">Scores</div>
      <div v-if="scores.length === 0" class="empty">No scores added yet</div>
      <ul v-else class="score-list">
        <li
          v-for="(score, index) in scores"
          :key="index"
          class="score-item"
        >
          <span
            class="score-dot"
            :class="score >= passMark ? 'pass' : 'fail'"
          ></span>
          <span class="score-val">{{ score }}</span>
          <span class="score-label">{{ score >= passMark ? 'Pass' : 'Fail' }}</span>
          <button class="delete" @click="removeScore(index)">✕</button>
        </li>
      </ul>
    </div>

    <div class="stats">
      <div class="box">
        <div class="box-label">Average</div>
        <div class="box-val">{{ average }}</div>
      </div>
      <div class="box">
        <div class="box-label">Highest</div>
        <div class="box-val" style="color: #1D9E75;">{{ highest }}</div>
      </div>
      <div class="box">
        <div class="box-label">Lowest</div>
        <div class="box-val" style="color: #D85A30;">{{ lowest }}</div>
      </div>
      <div class="box">
        <div class="box-label">Grade</div>
        <div class="box-val grade">{{ grade }}</div>
      </div>
      <div class="box">
        <div class="box-label">Status</div>
        <div class="box-val" :class="isPassing ? 'passing' : 'failing'">
          {{ isPassing ? 'PASSING' : 'FAILING' }}
        </div>
      </div>
    </div>

    <div class="summary" :class="isPassing ? 'summary-pass' : 'summary-fail'">
      {{ summary }}
    </div>
  </div>
</template>

