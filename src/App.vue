<template>
  <div class="task-manager">
    <h1>Simple Task Manager</h1>
    <input
      v-model="newTask"
      placeholder="Enter a new task"
      @keyup.enter="addTask"
    />
    <button @click="addTask">Add Task</button>

    <p v-if="tasks.length === 0">No tasks yet. Add one above!</p>

    <!-- Task list -->
    <ul>
      <li v-for="(task, index) in tasks" :key="index">
        <span
          :class="{ done: task.completed }"
          @click="toggleTask(index)"
        >
          {{ task.name }}
        </span>
        <button @click="removeTask(index)">❌</button>
      </li>
    </ul>


  </div>
</template>

<script setup>
import { ref } from "vue";

const newTask = ref("");
const tasks = ref([]);

// Add a new task
const addTask = () => {
  if (newTask.value.trim() !== "") {
    tasks.value.push({ name: newTask.value, completed: false });
    newTask.value = "";
  }
};

// Remove a task
const removeTask = (index) => {
  tasks.value.splice(index, 1);
};




</script>