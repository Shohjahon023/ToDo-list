<script setup>
defineProps(['text', 'id'])
const emit = defineEmits(['delete-todo'])

function remove(id) {
  emit('delete-todo', id)
}
</script>

<template>
  <div class="d-flex justify-content-between align-items-center bg-light p-2 mb-2 rounded">
    <span>{{ text }}</span>
    <button class="btn btn-primary btn-sm" @click="remove(id)">
      <i class="bi bi-trash"></i>
    </button>
  </div>
</template>