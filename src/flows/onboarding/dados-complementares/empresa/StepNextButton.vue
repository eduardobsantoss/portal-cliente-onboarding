<script setup lang="ts">
import TcButton from '@/components/theme/TcButton.vue';

defineProps<{
  label: string;
  disabled?: boolean;
}>();
</script>

<template>
  <TcButton type="submit" variant="primary" arrow :disabled="disabled">{{ label }}</TcButton>
</template>
