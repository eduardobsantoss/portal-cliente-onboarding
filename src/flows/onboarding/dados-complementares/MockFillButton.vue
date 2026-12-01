<script setup lang="ts">
const emit = defineEmits<{ click: [] }>();

/** Atalho discreto de demonstração: preenche o formulário com os dados de exemplo. */
</script>

<template>
  <button type="button" @click="emit('click')">Preencher com dados de exemplo</button>
</template>
