<script setup lang="ts">
import { CheckCircle2 } from 'lucide-vue-next';
import TcToast from '@/components/theme/TcToast.vue';

/** Aviso de cadastro concluído. */
const emit = defineEmits<{
  close: [];
}>();
</script>

<template>
  <TcToast
    tone="success"
    :icon="CheckCircle2"
    title="Cadastro concluído com sucesso! Documentos enviados para análise da mesa de crédito."
    @close="emit('close')"
  />
</template>
