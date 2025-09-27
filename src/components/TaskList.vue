<template>
  <ul class="task-list">
    <li v-for="task in tasks" :key="task.id" class="task-item">
      <!-- Edit mode -->
      <div v-if="editingTaskId === task.id" class="task-edit-row">
        <input
          v-model="editedTitle"
          class="edit-input"
          @keyup.enter="saveEdit(task.id)"
          placeholder="Edit task..."
        />
        <div class="task-actions">
          <button class="save-btn" @click="saveEdit(task.id)">💾 Save</button>
          <button class="cancel-btn" @click="cancelEdit">✖ Cancel</button>
        </div>
      </div>

      <!-- Normal view -->
      <div v-else class="task-view-row">
        <div class="task-left">
          <input type="checkbox" :checked="task.completed" @change="emitToggle(task.id)" />
          <span :class="{ completed: task.completed }" class="task-title">{{ task.title }}</span>
        </div>

        <div class="task-actions">
          <button class="edit-btn" @click="startEdit(task)">✏️ Edit</button>
          <button class="delete-btn" @click="handleDelete(task.id)">🗑️ Delete</button>
        </div>
      </div>
    </li>
  </ul>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  tasks: { type: Array, default: () => [] }
})

// define emits the child might send to parent
const emit = defineEmits(['toggleTask', 'deleteTask', 'editTask'])

const editingTaskId = ref(null)
const editedTitle = ref('')

function startEdit(task) {
  editingTaskId.value = task.id
  editedTitle.value = task.title
}
function saveEdit(id) {
  const trimmed = (editedTitle.value || '').trim()
  if (!trimmed) return
  emit('editTask', { id, title: trimmed })
  editingTaskId.value = null
  editedTitle.value = ''
}
function cancelEdit() {
  editingTaskId.value = null
  editedTitle.value = ''
}
function handleDelete(id) {
  // defensive: ensure id is number if your tasks use numbers
  emit('deleteTask', typeof id === 'string' ? Number(id) : id)
}
function emitToggle(id) {
  emit('toggleTask', typeof id === 'string' ? Number(id) : id)
}
</script>

<style scoped>
/* reuse / adapt styles you already have */
.task-item { 
    display:flex; 
    flex-direction:column; 
    gap:.4rem; 
    padding:.4rem 0; 
    border-bottom:1px solid #e5e7eb; 
}
.task-view-row { 
    display:flex; 
    justify-content:space-between; 
    align-items:center; width:100%; 
}
.task-left { 
    display:flex; 
    align-items:center; 
    gap:.6rem; 
    flex:1; 
}
.task-actions { 
    display:flex; 
    gap:.5rem; 
    align-items:center; 
}
.edit-input { 
    padding:.4rem .6rem; 
    border:1px solid #d1d5db; border-radius:6px; 
}
.edit-btn { 
    background:#3b82f6;
    color:white;
    border-radius:6px;
    padding:.35rem .6rem;
    border:none;
    cursor:pointer 
}
.save-btn { 
    background:#10b981;
    color:white;
    border-radius:6px;
    padding:.35rem .6rem;
    border:none;
    cursor:pointer 
}
.cancel-btn { 
    background:#6b7280;
    color:white;
    border-radius:6px;
    padding:.35rem .6rem;
    border:none;
    cursor:pointer 
}
.delete-btn { 
    background:#ef4444;
    color:white;
    border-radius:6px;
    padding:.35rem .6rem;
    border:none;
    cursor:pointer 
}
.task-title.completed { 
    text-decoration:line-through; 
    color:#9ca3af; 
}
</style>


