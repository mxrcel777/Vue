<script setup>
const emit = defineEmits(['cancel', 'confirm'])
</script>

<template>
  <div class="custom-del-modal">
    <div class="del-modal-con">
      <h4>Delete catch?</h4>
      <p>This action cannot be undone. This post will be permanently removed from your log.</p>

      <div class="del-modal-act">
        <button class="btn-dang" @click="emit('confirm')">Delete</button>
        <button class="btn-sec" @click="emit('cancel')">Cancel</button>
      </div>
    </div>
  </div>
</template>
