<template>
  <div class="filter">
    <button 
      v-for="option in ['All', 'Active', 'Completed']" 
      :key="option" 
      :class="{ active: filter === option }" 
      @click="$emit('setFilter', option)"
    >
      {{ option }}
    </button>
  </div>
</template>

<script setup>
const props = defineProps({
  filter: String
})
</script>

<style scoped>
.filter {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin: 1rem 0;
}
.filter button {
  background: #e5e7eb;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
}
.filter button.active {
  background: #4f46e5;
  color: white;
}
</style>
