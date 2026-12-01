<script setup lang="ts">
const emit = defineEmits<{
  simulateApprove: [];
  simulateReject: [];
  simulateAdjustment: [];
}>();
</script>

<template>
  <button type="button" @click="emit('simulateApprove')">Simular retorno: aprovado</button>
  <button type="button" @click="emit('simulateReject')">Simular retorno: recusado</button>
  <button type="button" @click="emit('simulateAdjustment')">
    Simular retorno: ajuste de documentação
  </button>
</template>
