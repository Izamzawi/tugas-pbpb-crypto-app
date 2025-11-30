<template>
  <div :class="['triangle', up ? 'up' : 'down']" :title="label" />
</template>

<script setup lang="ts">
import { computed, defineProps } from 'vue'

const props = defineProps({ percent: { type: [Number, String], required: true } })

const percentVal = computed(() => Number(props.percent || 0))
const up = computed(() => percentVal.value >= 0)
const label = computed(() => `${percentVal.value}% in 24h`)
</script>

<style scoped>
.triangle {
  width: 0;
  height: 0;
}
.triangle.up {
  border-left: 6px solid transparent;
  border-right: 6px solid transparent;
  border-bottom: 10px solid var(--success-green);
}
.triangle.down {
  border-left: 6px solid transparent;
  border-right: 6px solid transparent;
  border-top: 10px solid var(--danger-red);
}
:host, .triangle { margin-right: 6px }
</style>
