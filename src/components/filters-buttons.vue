<script setup lang="ts">
import { FILTERS } from "../../constants"

interface PropsType {
  filter: typeof FILTERS[keyof typeof FILTERS],
  onFilterClick: (type: typeof FILTERS[keyof typeof FILTERS]) => void,
}

const { filter, onFilterClick } = defineProps<PropsType>()
</script>

<template>
  <div class="flex justify-around my-2">
    <button
      :class="`${filter === FILTERS.all ? 'bg-white text-black border-black' : 'bg-black text-white'}`"
      class="px-4 py-2 border-2"
      @click="onFilterClick(FILTERS.all)"
    >
      All
    </button>
    <button
      :class="`${filter === FILTERS.active ? 'bg-white text-black border-black' : 'bg-black text-white '}`"
      class="px-4 py-2 border-2"
      @click="onFilterClick(FILTERS.active)"
    >
      Active
    </button>
    <button
      :class="`${filter === FILTERS.completed ? 'bg-white text-black border-black border-2' : 'bg-black text-white '}`"
      class="px-4 py-2 border-2"
      @click="onFilterClick(FILTERS.completed)"
    >
      Completed
    </button>
  </div>
</template>
