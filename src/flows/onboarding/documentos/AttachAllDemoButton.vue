<script setup lang="ts">
const emit = defineEmits<{ click: [] }>();
</script>

<template>
  <button type="button" title="Anexar todos os documentos pendentes (Demo)" @click="emit('click')">
    Anexar Todos (Demo)
  </button>
</template>
