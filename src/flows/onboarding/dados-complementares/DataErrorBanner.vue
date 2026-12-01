<script setup lang="ts">
import { AlertTriangle } from 'lucide-vue-next';
import TcNotice from '@/components/theme/TcNotice.vue';

defineProps<{
  message: string;
}>();

const DEFAULT_MESSAGE =
  'Identificamos inconsistência nas informações declaradas. Por favor, revise os dados destacados e reenvie para validação.';

/** Banner exibido quando a simulação sinalizou inconsistências nos dados */
</script>

<template>
  <TcNotice tone="warning" :icon="AlertTriangle" title="Ajuste necessário nos dados cadastrais">
    {{ message || DEFAULT_MESSAGE }}
  </TcNotice>
</template>
