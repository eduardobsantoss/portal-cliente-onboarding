<script setup lang="ts">
import TcButton from '@/components/theme/TcButton.vue';

defineProps<{
  label: string;
}>();

const emit = defineEmits<{ click: [] }>();
</script>

<template>
  <TcButton type="button" variant="secondary" @click="emit('click')">{{ label }}</TcButton>
</template>
