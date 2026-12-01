<script setup lang="ts">
import { Clock } from 'lucide-vue-next';
import TcToast from '@/components/theme/TcToast.vue';

/** Aviso global "Em Validação" (clicar simula a conclusão da validação). */
const emit = defineEmits<{
  confirm: [];
}>();
</script>

<template>
  <TcToast tone="info" :icon="Clock" title="Em Validação" @close="emit('confirm')" @click="emit('confirm')">
    Seus títulos estão em validação de confirmação. Assim que o processo for concluído avisaremos você.
  </TcToast>
</template>
