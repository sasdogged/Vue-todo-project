<template>
  <form @submit.prevent="handleSubmit" class="task-form">
    <input 
      v-model="title" 
      type="text" 
      placeholder="Add a new task..." 
    />
    <button type="submit">Add</button>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  addTask: {
    type: Function,
    required: true
  }
})

const title = ref('')

function handleSubmit() {
  if (title.value.trim()) {
    props.addTask(title.value)
    title.value = ''
  }
}
</script>

<style scoped>
.task-form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}
.task-form input {
  flex: 1;
  padding: 0.5rem;
  outline:0;
}
.task-form button {
  padding: 0.5rem 1rem;
  background: #4f46e5;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
</style>
