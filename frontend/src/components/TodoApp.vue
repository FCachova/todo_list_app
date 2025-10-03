<template>
  <div>
    <form @submit.prevent="addTodo" style="display:flex;gap:8px;">
      <input v-model="newTitle" placeholder="Nova tarefa" style="flex:1;padding:8px;" />
      <button type="submit" style="padding:8px 12px;cursor:pointer;">Adicionar</button>
    </form>

    <ul style="list-style:none;padding:0;margin-top:1rem;">
      <li
        v-for="todo in todos"
        :key="todo.id"
        style="display:flex;align-items:center;gap:8px;padding:8px 0;border-bottom:1px solid #eee"
      >
        <input type="checkbox" :checked="todo.completed" @change="toggle(todo)" />
        
        <div style="flex:1">
          <div v-if="editing !== todo.id">{{ todo.title }}</div>
          <input v-else v-model="editingTitle" style="width:100%;padding:4px;" />
        </div>

        <button v-if="editing !== todo.id" @click="startEdit(todo)">Editar</button>
        <button v-else @click="confirmEdit(todo)">Salvar</button>
        <button @click="remove(todo)">Excluir</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const API = import.meta.env.VITE_API_URL || 'http://localhost:5000/api'

const todos = ref([])
const newTitle = ref('')
const editing = ref(null)
const editingTitle = ref('')

async function load() {
  const res = await axios.get(`${API}/todos`)
  todos.value = res.data
}

onMounted(load)

async function addTodo() {
  if (!newTitle.value) return
  await axios.post(`${API}/todos`, { title: newTitle.value })
  newTitle.value = ''
  await load()
}

async function toggle(todo) {
  await axios.put(`${API}/todos/${todo.id}`, { completed: !todo.completed })
  await load()
}

function startEdit(todo) {
  editing.value = todo.id
  editingTitle.value = todo.title
}

async function confirmEdit(todo) {
  await axios.put(`${API}/todos/${todo.id}`, { title: editingTitle.value })
  editing.value = null
  editingTitle.value = ''
  await load()
}

async function remove(todo) {
  await axios.delete(`${API}/todos/${todo.id}`)
  await load()
}
</script>
  