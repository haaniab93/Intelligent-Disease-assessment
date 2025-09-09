<template>
  <v-app>
    <v-container class="pa-6" style="max-width:1200px">

      <v-card class="pa-6 head-background" elevation="4">
        <v-row align="center" justify="space-between">
          <v-col cols="12"><h3>Intelligent Disease Assessment</h3></v-col>
          
        </v-row>
        </v-card>
      <v-card class="pa-4" elevation="4">
 
        <div v-if="!finished">
          <QuestionCard
            v-for="(q, idx) in visibleQuestions"
            :key="q.id"
            :question="q"
            :answer="answers[q.id] ?? null"
            @answer="onAnswer(q.id, $event)"
          />
          <v-row class="mt-4">
            <v-col>
              <v-btn color="primary" :disabled="!canContinue" @click="next()">Next</v-btn>
              <v-btn text @click="reset()">Reset</v-btn>
            </v-col>
          </v-row>
        </div>

        <div v-else>
            <div class="font pb-3"><strong>  Summary</strong></div>

          <v-alert type="info">
            <div v-for="item in summary" :key="item.q">
              <strong>{{ item.q }}</strong>: {{ item.a }}
            </div>
          </v-alert>

          <v-card class="mt-4 pa-4" outlined>
            <div><strong>AI Recommendation:</strong></div>
            <div class="mt-2">{{ aiRecommendation }}</div>
          </v-card>

          <v-row class="mt-4">
            <v-col>
              <v-btn color="primary" @click="reset()">Start Over</v-btn>
            </v-col>
          </v-row>
        </div>
      </v-card>
    </v-container>
  </v-app>
</template>

<script>
import { ref, computed } from 'vue'
import QuestionCard from './components/QuestionCard.vue'
import axios from 'axios'

// Simple rule engine to decide next questions based on answers
const QUESTIONS = [
  { id: 'q1', text: 'What is your age?', type: 'number' },
  { id: 'q2', text: 'Do you have fever?', type: 'boolean' },
  { id: 'q3', text: 'Do you have shortness of breath?', type: 'boolean' },
  { id: 'q4', text: 'Do you have chest pain?', type: 'boolean' },
  { id: 'q5', text: 'Have you had recent travel or exposure?', type: 'boolean' },
  { id: 'q6', text: 'Rate your fatigue (0-10)', type: 'number' },
]

export default {
  components: { QuestionCard },
  setup() { 
    const answers = ref({})
    const index = ref(0)
    const finished = ref(false)
    const aiRecommendation = ref('')
    const summary = ref([])

    const visibleQuestions = computed(() => {
      // show q1 always, then q2
      const list = []
      list.push(QUESTIONS[0]) // age
      list.push(QUESTIONS[1]) // fever
      // if shortness of breath is true, show follow-ups
      if (answers.value['q3'] === true || (index.value >= 2 && QUESTIONS[2])) {
        list.push(QUESTIONS[2])
      }
      // show chest pain only if shortness of breath true or chest pain explicitly needed
      if (answers.value['q3'] === true || answers.value['q4'] === true) {
        list.push(QUESTIONS[3])
      }
      // always allow travel and fatigue later
      if (index.value >= 3) {
        list.push(QUESTIONS[4])
        list.push(QUESTIONS[5])
      }
      // remove duplicates and keep order
      const seen = new Set()
      return list.filter(q => { if (seen.has(q.id)) return false; seen.add(q.id); return true })
    })

    const canContinue = computed(() => {
      // ensure visible questions have answers (not null/undefined)
      return visibleQuestions.value.every(q => answers.value[q.id] !== undefined && answers.value[q.id] !== null)
    })

    function onAnswer(id, val) {
      answers.value = { ...answers.value, [id]: val }
    }

    function next() {
      // If last step, finish and call AI recommendation
      index.value += 1
      if (index.value > 3) {
        finishAssessment()
      }
    }

    function reset() {
      answers.value = {}
      index.value = 0
      finished.value = false
      aiRecommendation.value = ''
      summary.value = []
    }

    async function finishAssessment() {
      finished.value = true
      // build summary
      summary.value = Object.keys(answers.value).map(k => {
        const q = QUESTIONS.find(x => x.id === k)
        return { q: q ? q.text : k, a: String(answers.value[k]) }
      })

     
        aiRecommendation.value = simpleRecommendation(answers.value)
      
    }

    function simpleRecommendation(ans) {
      // A tiny heuristic-based recommendation engine
      if (ans['q3'] === true && ans['q4'] === true) {
        return 'High concern: shortness of breath with chest pain. Recommend urgent medical evaluation.'
      }
      if (ans['q3'] === true) {
        return 'Moderate concern: shortness of breath. Recommend contacting healthcare provider and monitoring.'
      }
      if (ans['q2'] === true && ans['q6'] >= 7) {
        return 'Fever with high fatigue — monitor closely and consider testing.'
      }
      return 'Low concern based on answers; routine monitoring advised.'
    }

    return {
      answers, visibleQuestions, onAnswer, next, reset, canContinue, finished, aiRecommendation, summary
    }
  }
}
</script>

<style scoped>

.head-background {
background-color: #000;
color: #fff;
font-size: 22px;
}

.bg-info { 
    background-color: #e3e3e3 !important;
    color: #000 !important;
}

.font {
    font-size: 20px;
}

</style>