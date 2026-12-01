<script setup lang="ts">
import { Loader2 } from 'lucide-vue-next';
import TcFloatingCard from '@/components/theme/TcFloatingCard.vue';

/** Tela de carregamento exibida durante a troca de grupo econômico. */
defineProps<{
  selectedGroup: string;
}>();
</script>

<template>
  <div
    class="theme-client fixed inset-0 z-[var(--z-modal)] flex items-center justify-center p-[var(--page-gutter)]"
    style="background: var(--scrim-dialog)"
  >
    <TcFloatingCard class="items-center text-center">
      <Loader2
        class="size-[var(--space-8)] animate-spin text-[color:var(--gci-base)] motion-reduce:animate-none"
        aria-hidden="true"
      />
      <div class="flex flex-col gap-[var(--space-2)]">
        <p
          class="m-0 text-[length:var(--text-lg)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
        >
          Sincronizando Dados
        </p>
        <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]">
          Alternando para
          <strong class="font-[number:var(--weight-bold)] text-[color:var(--text-strong)]">{{
            selectedGroup
          }}</strong>
        </p>
      </div>
    </TcFloatingCard>
  </div>
</template>
