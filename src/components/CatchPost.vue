<script setup>
const props = defineProps({
  fish: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['edit', 'delete'])
</script>

<template>
  <article class="fish-post">
    <div class="fish-post-header">
      <h3>{{ props.fish.fishName }}</h3>

      <div class="post-actions">
        <button class="edit-btn" @click="emit('edit', props.fish.id)">🛠️</button>
        <button class="delete-btn" @click="emit('delete', props.fish.id)">❌</button>
      </div>
    </div>

    <p class="fish-cmkg">{{ props.fish.length || 0 }} cm | {{ props.fish.weight || 0 }} kg</p>
    <p>📍 {{ props.fish.location || 'Unknown' }}</p>
    <p>{{ props.fish.note || '' }}</p>

    <img
      v-if="props.fish.image"
      :src="props.fish.image"
      class="post-img"
      :alt="props.fish.fishName"
    />

    <hr />
  </article>
</template>
