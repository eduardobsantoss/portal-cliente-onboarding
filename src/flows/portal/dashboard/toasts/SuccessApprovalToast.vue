<script setup lang="ts">
import { CheckCircle2 } from 'lucide-vue-next';
import TcButton from '@/components/theme/TcButton.vue';
import TcToast from '@/components/theme/TcToast.vue';

/** Aviso global "Títulos Confirmados". */
const emit = defineEmits<{
  close: [];
}>();
</script>

<template>
  <TcToast tone="success" :icon="CheckCircle2" title="Títulos Confirmados" @close="emit('close')">
    A validação foi concluída com sucesso! Seus títulos estão liberados e você já pode operar novamente.
    <template #actions>
      <TcButton type="button" variant="primary" size="compact" @click="emit('close')">
        ENTENDIDO
      </TcButton>
    </template>
  </TcToast>
</template>
