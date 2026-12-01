<script setup lang="ts">
const emit = defineEmits<{ simulateAllSigned: [] }>();
</script>

<template>
  <button type="button" @click="emit('simulateAllSigned')">
    Simular assinaturas concluídas
  </button>
</template>
