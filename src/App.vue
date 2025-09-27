<template>
  <div class="container">
    <h1>My Task Manager</h1>
    <TaskForm />
    <Filter :filter="filter" @updateFilter="filter = $event" />
    <TaskList
      :tasks="filteredTasks"
      @deleteTask="deleteTask"
      @toggleTask="toggleTask"
      @editTask="editTask" />

    <!-- Pagination Controls -->
    <div class="pagination-controls">
      <button
        class="pagination-button"
        :disabled="page === 1"
        @click="goToPage(page - 1)">
        ◀ Prev
      </button>
      <span class="pagination-info">Page {{ page }} of {{ TOTAL_PAGES }}</span>
      <button
        class="pagination-button"
        :disabled="!hasMore"
        @click="goToPage(page + 1)">
        Next ▶
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, computed } from "vue";
import TaskForm from "./components/TaskForm.vue";
import TaskList from "./components/TaskList.vue";
import Filter from "./components/Filter.vue";

const TASKS_STORAGE_KEY = "my-task-manager-tasks";
const PAGE_SIZE = 10;
const TOTAL_PAGES = 20;

const tasks = ref([]);
const filter = ref("All");
const page = ref(1);
const hasMore = ref(true);

const fetchTasks = async () => {
  const storedTasks = JSON.parse(
    localStorage.getItem(TASKS_STORAGE_KEY) || "[]",
  );

  try {
    const res = await fetch(
      `https://jsonplaceholder.typicode.com/todos?_limit=${PAGE_SIZE}&_page=${page.value}`,
    );
    const apiTasks = await res.json();

    const mergedTasks = [
      ...storedTasks,
      ...apiTasks.filter(
        (apiTask) => !storedTasks.some((st) => st.id === apiTask.id),
      ),
    ];

    const allTasks =
      page.value === 1 ? mergedTasks : [...tasks.value, ...apiTasks];
    tasks.value = allTasks;

    localStorage.setItem(TASKS_STORAGE_KEY, JSON.stringify(allTasks));
    hasMore.value = page.value < TOTAL_PAGES;
  } catch (err) {
    console.error("Failed to fetch tasks:", err);
    tasks.value = storedTasks;
    hasMore.value = false;
  }
};

onMounted(fetchTasks);

watch(page, () => {
  fetchTasks();
});

const goToPage = (pageNum) => {
  if (pageNum >= 1 && pageNum <= TOTAL_PAGES) {
    page.value = pageNum;
  }
};

// computed filter
const filteredTasks = computed(() => {
  if (filter.value === "Active") return tasks.value.filter((t) => !t.completed);
  if (filter.value === "Completed")
    return tasks.value.filter((t) => t.completed);
  return tasks.value;
});

const editTask = ({ id, title }) => {
  const updatedTasks = tasks.value.map((task) =>
    task.id === id ? { ...task, title } : task,
  );
  tasks.value = updatedTasks;
  localStorage.setItem(TASKS_STORAGE_KEY, JSON.stringify(updatedTasks));
};
</script>
