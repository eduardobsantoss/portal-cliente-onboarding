<script setup lang="ts">
import { provide } from 'vue';
import { AlertCircle } from 'lucide-vue-next';
import TcButton from '@/components/theme/TcButton.vue';
import TcToast from '@/components/theme/TcToast.vue';
import { cn } from '@/utils/cn';
import type { PendingToastSource } from '@/types/dashboard';

/** Aviso flutuante "Operação Indisponível" exibido junto aos botões de antecipação. */
defineProps<{
  source: PendingToastSource;
}>();

const emit = defineEmits<{
  close: [];
  goToCarteira: [];
}>();

// Fica ancorado no botão: o `TcToast` só deixa de ir para o canto quando está numa região.
provide('tcToastRegion', true);
</script>

<template>
  <div
    :class="
      cn(
        'absolute z-[var(--z-toast)] w-[min(100%,380px)]',
        source === 'header' ? 'top-full right-0 mt-[var(--space-4)]' : 'bottom-full left-1/2 mb-[var(--space-6)] -translate-x-1/2',
      )
    "
  >
    <TcToast tone="warning" :icon="AlertCircle" title="Operação Indisponível" @close="emit('close')">
      Para continuar operando, você precisa regularizar as
      <strong class="font-[number:var(--weight-bold)]">Cessões de Títulos pendentes</strong>
      na sua Carteira.
      <template #actions>
        <TcButton type="button" variant="secondary" size="compact" @click="emit('goToCarteira')">
          Ir para Carteira agora →
        </TcButton>
      </template>
    </TcToast>
  </div>
</template>
