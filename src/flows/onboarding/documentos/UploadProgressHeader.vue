<script setup lang="ts">
import { computed } from 'vue';
import TcProgressBar from '@/components/theme/TcProgressBar.vue';

const props = defineProps<{
  uploadedMandatory: number;
  totalMandatory: number;
}>();

const percent = computed(() =>
  props.totalMandatory === 0 ? 0 : (props.uploadedMandatory / props.totalMandatory) * 100,
);
</script>

<template>
  <TcProgressBar
    label="Obrigatórios enviados"
    :value="percent"
    :value-label="`${uploadedMandatory} de ${totalMandatory}`"
  />
</template>
