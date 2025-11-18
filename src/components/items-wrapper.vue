<script setup lang="ts">
import { computed, nextTick, ref, useTemplateRef } from 'vue'
import { type TodoType } from '../../types'
import { FILTERS } from '../../constants'

interface PropsType {
  todos: TodoType[]
  filter: (typeof FILTERS)[keyof typeof FILTERS]
}
const editedId = ref('')
const editedTodoName = ref('')

const { todos, filter } = defineProps<PropsType>()
const emit = defineEmits<{
  deleteTodo: [todoId: string]
  checkedTodo: [todoId: string]
  saveEditTodo: [todoId: string, editedTodoName: string]
}>()
const todoEditInput = useTemplateRef('todo-edit-input')

const filteredTodos = computed(() => {
  return todos.filter((todo: TodoType) => {
    if (filter === FILTERS.completed) {
      return todo.completed
    }

    if (filter === FILTERS.active) {
      return !todo.completed
    }

    return todo
  })
})

const onEditToggle = async (todoId: string, todoName: string) => {
  editedTodoName.value = todoName
  editedId.value = todoId
}

const onSaveEditTodo = (todoId: string) => {
  emit('saveEditTodo', todoId, editedTodoName.value)
  editedId.value = ''
}
</script>
<template>
  <div
    v-for="todo in filteredTodos"
    :key="todo.id"
    class="flex mb-2 content-center justify-center items-center flex-wrap border-2 border-black"
  >
    <input type="checkbox" :checked="todo.completed" @change="emit('checkedTodo', todo.id)" />

    <input
      v-if="editedId === todo.id"
      type="text"
      ref="todo-edit-input"
      v-model="editedTodoName"
      @keyup.enter="onSaveEditTodo(todo.id)"
      @keyup.escape="onEditToggle('', todo.name)"
      class="border-2"
    />
    <span v-else :class="`${todo.completed ? 'line-through' : ''}`" class="mx-4">{{
      todo.name
    }}</span>

    <a href="#" v-if="editedId === todo.id" class="px-4 py-2" @click="onSaveEditTodo(todo.id)">
      Save
    </a>
    <a href="#" v-else class="px-4 py-2" @click="onEditToggle(todo.id, todo.name)"> Edit </a>

    <a href="#" class="px-4 py-2" @click="emit('deleteTodo', todo.id)"> Delete </a>
  </div>
</template>
