<script setup lang="ts">
import TcButton from '@/components/theme/TcButton.vue';

defineProps<{
  type: 'submit' | 'button';
}>();

const emit = defineEmits<{ click: [] }>();
</script>

<template>
  <TcButton :type="type" variant="primary" arrow class="w-full sm:w-auto" @click="emit('click')">
    Avançar pro Envio de Documentos
  </TcButton>
</template>
