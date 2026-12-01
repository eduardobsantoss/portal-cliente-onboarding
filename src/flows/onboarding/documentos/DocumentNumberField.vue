<script setup lang="ts">
import TcTextField from '@/components/theme/TcTextField.vue';

defineProps<{
  id: string;
  value: string;
}>();

const emit = defineEmits<{ change: [value: string] }>();
</script>

<template>
  <TcTextField
    :id="id"
    label="Número do Documento (CPF / RG / CNH)"
    :model-value="value"
    placeholder="Digite o CPF ou RG..."
    required
    @update:model-value="emit('change', $event)"
  />
</template>
