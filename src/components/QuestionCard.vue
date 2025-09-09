<template>
  <v-card class="mb-3 pa-3" outlined>
    <div class="mb-2"><strong>{{ question.text }}</strong></div>
    <div v-if="question.type === 'boolean'">
      <v-btn-toggle v-model="local" dense>
        <v-btn :value="true">Yes</v-btn>
        <v-btn :value="false">No</v-btn>
      </v-btn-toggle>
    </div>
    <div v-else-if="question.type === 'number'">
      <v-text-field v-model.number="local" type="number" dense></v-text-field>
    </div>
    <div v-else>
      <v-text-field v-model="local" dense></v-text-field>
    </div>
  </v-card>
</template>

<script>
export default {
  props: ['question','answer'],
  data(){ return { local: this.answer ?? (this.question.type==='boolean'?null: '') } },
  watch: {
    local(val){ this.$emit('answer', val) },
    answer(val){ this.local = val }
  }
}
</script>