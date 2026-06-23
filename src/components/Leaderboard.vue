<script setup>
import { computed } from 'vue'

const props = defineProps({
  catches: {
    type: Array,
    required: true,
  },
})

const topLength = computed(() =>
  [...props.catches]
    .sort((a, b) => Number(b.length || 0) - Number(a.length || 0))
    .slice(0, 3)
)

const topWeight = computed(() =>
  [...props.catches]
    .sort((a, b) => Number(b.weight || 0) - Number(a.weight || 0))
    .slice(0, 3)
)
</script>

<template>
  <aside class="leaderboard-panel">
    <h2>Top 3 Catches</h2>

    <div class="leaderboard-section">
      <h3>Length (cm)</h3>
      <ul id="leaderboard-length">
        <li v-for="(fish, index) in topLength" :key="`length-${fish.id}`">
          <span class="rank-num">#{{ index + 1 }}</span>
          <span class="rank-name">{{ fish.fishName }}</span>
          <span class="rank-size">{{ fish.length || 0 }} cm</span>
        </li>
      </ul>
    </div>

    <div class="leaderboard-section leaderboard-section-spaced">
      <h3>Weight (kg)</h3>
      <ul id="leaderboard-weight">
        <li v-for="(fish, index) in topWeight" :key="`weight-${fish.id}`">
          <span class="rank-num">#{{ index + 1 }}</span>
          <span class="rank-name">{{ fish.fishName }}</span>
          <span class="rank-size">{{ fish.weight || 0 }} kg</span>
        </li>
      </ul>
    </div>
  </aside>
</template>
