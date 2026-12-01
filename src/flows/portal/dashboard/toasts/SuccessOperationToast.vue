<script setup lang="ts">
import { CheckCircle2 } from 'lucide-vue-next';
import TcToast from '@/components/theme/TcToast.vue';

/** Aviso "Operação Criada com Sucesso". */
const emit = defineEmits<{
  close: [];
}>();
</script>

<template>
  <TcToast tone="success" :icon="CheckCircle2" title="Operação Criada com Sucesso" @close="emit('close')">
    Os e-mails de confirmação e o comprovante foram enviados para seu e-mail cadastrado.
  </TcToast>
</template>
