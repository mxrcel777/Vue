<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  editingFish: {
    type: Object,
    default: null,
  },
})

const emit = defineEmits(['close', 'save'])

const emptyForm = () => ({
  fishName: '',
  location: '',
  image: '',
  length: '',
  weight: '',
  note: '',
})

const form = reactive(emptyForm())

function fillForm(fish) {
  Object.assign(form, emptyForm())

  if (!fish) return

  form.fishName = fish.fishName || ''
  form.location = fish.location || ''
  form.image = fish.image || ''
  form.length = fish.length || ''
  form.weight = fish.weight || ''
  form.note = fish.note || ''
}

function submitForm() {
  const catchData = {
    fishName: form.fishName.trim(),
    location: form.location.trim(),
    length: Number(form.length) || 0,
    weight: Number(form.weight) || 0,
    note: form.note.trim(),
    image: form.image.trim(),
  }

  if (!catchData.fishName) {
    alert('At least enter name of the fish..')
    return
  }

  emit('save', catchData)
}

watch(() => props.editingFish, fillForm, { immediate: true })
</script>

<template>
  <div class="modal-overlay">
    <div class="modal-content">
      <div class="modal-header">
        <h2>FishLog</h2>
        <button id="close-btn" @click="emit('close')">&times;</button>
      </div>

      <section class="input-section">
        <input v-model="form.fishName" type="text" placeholder="What did you caught?" />
        <input v-model="form.location" type="text" placeholder="Where?" />
        <input v-model="form.image" type="text" placeholder="Paste image URL here (optional)" />

        <div class="modal-inline-row">
          <input v-model="form.length" type="number" placeholder="length (cm)" />
          <input v-model="form.weight" type="number" placeholder="weight (kg)" />
        </div>

        <textarea v-model="form.note" placeholder="add a short description.."></textarea>

        <div class="input-footer">
          <button id="add-btn" @click="submitForm">
            {{ props.editingFish ? 'Save changes' : 'Add fish' }}
          </button>
        </div>
      </section>
    </div>
  </div>
</template>
