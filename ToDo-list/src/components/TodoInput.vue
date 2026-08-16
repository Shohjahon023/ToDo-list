<script setup>
import { ref } from 'vue'

const text = ref('')

const emit = defineEmits(['add-todo'])

function addTodo() {
  if (text.value.trim() === '') {
    return
  }
  emit('add-todo', text.value)
  text.value = ''
}
</script>

<template>
  <div class="d-flex mb-4">
    <input
        v-model="text"
        type="text"
        class="form-control me-2"
        placeholder="Yangi vazifa..."
    />
    <button class="btn btn-primary" @click="addTodo">Add</button>
  </div>
</template>