<script setup>
import { onMounted, ref } from 'vue'
import WeatherPanel from './components/WeatherPanel.vue'
import Leaderboard from './components/Leaderboard.vue'
import CatchPost from './components/CatchPost.vue'
import CatchFormModal from './components/CatchFormModal.vue'
import DeleteModal from './components/DeleteModal.vue'

const API_URL = 'http://localhost:3000'

const catches = ref([])
const isFormOpen = ref(false)
const editingFish = ref(null)
const catchIdToDelete = ref(null)
const errorMessage = ref('')

async function getCatches() {
  try {
    errorMessage.value = ''
    const response = await fetch(`${API_URL}/catches`)

    if (!response.ok) {
      throw new Error('Failed to load catches')
    }

    catches.value = await response.json()
  } catch (error) {
    console.error(error)
    errorMessage.value = 'Could not load catches. Check if backend is running on port 3000.'
  }
}

function openCreateModal() {
  editingFish.value = null
  isFormOpen.value = true
}

async function openEditModal(id) {
  try {
    const response = await fetch(`${API_URL}/catches/${id}`)
    editingFish.value = await response.json()
    isFormOpen.value = true
  } catch (error) {
    console.error(error)
    alert('Couldnt load this catch for editing.')
  }
}

function closeFormModal() {
  isFormOpen.value = false
  editingFish.value = null
}

async function saveCatch(catchData) {
  const isEditing = Boolean(editingFish.value?.id)

  const url = isEditing
    ? `${API_URL}/catches/${editingFish.value.id}`
    : `${API_URL}/catches`

  const response = await fetch(url, {
    method: isEditing ? 'PUT' : 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(catchData),
  })

  if (response.ok) {
    closeFormModal()
    await getCatches()
  }
}

function openDeleteModal(id) {
  catchIdToDelete.value = id
}

function cancelDelete() {
  catchIdToDelete.value = null
}

async function confirmDelete() {
  if (catchIdToDelete.value === null) return

  const response = await fetch(`${API_URL}/catches/${catchIdToDelete.value}`, {
    method: 'DELETE',
  })

  if (response.ok) {
    catchIdToDelete.value = null
    await getCatches()
  }
}

onMounted(getCatches)
</script>

<template>
  <div class="container">
    <div class="app-layout">
      <WeatherPanel />

      <main id="timeline">
        <p v-if="errorMessage" class="app-error">{{ errorMessage }}</p>

        <CatchPost
          v-for="fish in catches"
          :key="fish.id"
          :fish="fish"
          @edit="openEditModal"
          @delete="openDeleteModal"
        />
      </main>

      <Leaderboard :catches="catches" />
    </div>
  </div>

  <button class="fab" @click="openCreateModal">
  <span class="fab-plus">+</span>
</button>

  <CatchFormModal
    v-if="isFormOpen"
    :editing-fish="editingFish"
    @close="closeFormModal"
    @save="saveCatch"
  />

  <DeleteModal
    v-if="catchIdToDelete !== null"
    @cancel="cancelDelete"
    @confirm="confirmDelete"
  />
</template>