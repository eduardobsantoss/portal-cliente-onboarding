<script setup lang="ts">
import TcPillTabs from '@/components/theme/TcPillTabs.vue';
import type { AccountType } from '@/types/dadosComplementares';

const props = defineProps<{
  accountType: AccountType;
}>();

const emit = defineEmits<{ select: [type: AccountType] }>();

const TABS = [
  { value: 'pf', label: 'Pessoa Física' },
  { value: 'pj', label: 'Pessoa Jurídica' },
];

/** Seletor discreto de simulação de tipo de conta (PF / PJ), no rodapé da página. */
</script>

<template>
  <div class="flex flex-wrap items-center gap-[var(--space-3)]">
    <span class="text-[length:var(--text-xs)] text-[color:var(--text-muted)]">
      Simular preenchimento como:
    </span>
    <TcPillTabs
      :model-value="accountType"
      :tabs="TABS"
      label="Tipo de conta simulado"
      @update:model-value="emit('select', $event as AccountType)"
    />
  </div>
</template>
