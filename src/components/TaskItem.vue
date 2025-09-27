<template>
  <li :class="{ completed: task.completed }" class="task-item">
    <input 
      type="checkbox" 
      v-model="task.completed" 
      @change="toggleTask(task.id)" 
    />
    <span>{{ task.title }}</span>
    <button @click="deleteTask(task.id)">❌</button>
  </li>
</template>

<script setup>
const props = defineProps({
  task: Object,
  toggleTask: Function,
  deleteTask: Function
})
</script>

<style scoped>
.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 0.5rem 0;
  padding: 0.5rem;
  border: 1px solid #e5e7eb;
  border-radius: 6px;
}
.task-item.completed span {
  text-decoration: line-through;
  color: #6b7280;
}
</style>
