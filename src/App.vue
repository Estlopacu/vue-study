<script setup lang="ts">
import { ref } from 'vue'
import FiltersButtons from './components/filters-buttons.vue'
import ItemsWrapper from './components/items-wrapper.vue'
import { FILTERS } from '../constants'
import { type TodoType } from '../types'

const todos = ref<TodoType[]>([
  {
    id: crypto.randomUUID().toString(),
    name: 'The first',
    completed: false,
  },
  {
    id: crypto.randomUUID().toString(),
    name: 'The second',
    completed: true,
  },
])
const todoName = ref('')
const errors = ref<string[]>([])
const filter = ref<(typeof FILTERS)[keyof typeof FILTERS]>(FILTERS.all)

const saveNewTodo = (e: Event) => {
  e.preventDefault()
  errors.value = []
  const name = todoName.value.trim()

  if (name === '') {
    errors.value.push('The todo cannot be empty')
    return
  }

  todos.value.push({
    id: crypto.randomUUID().toString(),
    name,
    completed: false,
  })

  todoName.value = ''
}

const onDeleteTodo = (todoId: string) => {
  todos.value = todos.value.filter((todo: TodoType) => todo.id !== todoId)
}

const onCheckedTodo = (todoId: string) => {
  todos.value = todos.value.map((todo: TodoType) => {
    return { ...todo, completed: todo.id === todoId ? !todo.completed : todo.completed }
  })
}

const onFilterClick = (newFilter: (typeof FILTERS)[keyof typeof FILTERS]) => {
  filter.value = newFilter
}

const onEditTodo = (todoId: string, editedTodoName: string) => {
  errors.value = []
  if (!editedTodoName) {
    errors.value.push('When editing the todo name, it cannot be empty')
    return
  }

  todos.value = todos.value.map((todo: TodoType) => {
    if (todo.id === todoId) {
      return {
        ...todo,
        name: editedTodoName,
      }
    }
    return todo
  })
}
</script>

<template>
  <div class="flex justify-center mt-6">
    <div class="w-[500px] border-2 p-1 bg-gray-400">
      <div>
        <h1 class="text-center">Todo List</h1>
      </div>
      <div>
        <div>
          <p v-for="error in errors" :key="error" :style="{ color: 'tomato' }">{{ error }}</p>
        </div>
        <form @submit="saveNewTodo" class="border-2 flex flex-col p-2 border-[blue]">
          <input class="px-4 py-2 mb-2" type="text" v-model="todoName" />
          <button class="bg-black text-white px-4 py-2" type="submit">Save new todo</button>
        </form>
      </div>

      <FiltersButtons :filter="filter" :onFilterClick="onFilterClick" />

      <ItemsWrapper
        :filter="filter"
        :todos="todos"
        @delete-todo="onDeleteTodo"
        @save-edit-todo="onEditTodo"
        @checked-todo="onCheckedTodo"
      />
    </div>
  </div>
</template>

<style scoped></style>
