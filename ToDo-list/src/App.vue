<script setup>
import { ref } from 'vue'
import TodoInput from './components/TodoInput.vue'
import TodoItem from './components/TodoItem.vue'

const todos = ref([])
let nextId = 1

function addTodo(text) {
  todos.value.unshift({ id: nextId++, text: text })
}

function deleteTodo(id) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}
</script>

<template>
  <div class="d-flex justify-content-center align-items-center vh-100 bg-primary">
    <div class="bg-white p-4 rounded shadow" style="width: 750px;">
      <TodoInput @add-todo="addTodo" />

      <TodoItem
          v-for="todo in todos"
          :key="todo.id"
          :id="todo.id"
          :text="todo.text"
          @delete-todo="deleteTodo"
      />
    </div>
  </div>
</template>