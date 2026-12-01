<script setup lang="ts">
import TcStatusChip from '@/components/theme/TcStatusChip.vue';

defineProps<{
  companyName: string;
  cnpj: string;
  allSigned: boolean;
  signedCount: number;
  totalSigners: number;
}>();
</script>

<template>
  <div class="flex flex-col items-start gap-[var(--space-2)]">
    <p
      class="m-0 text-[length:var(--space-5)] font-[number:var(--weight-bold)] leading-[var(--leading-snug)] text-[color:var(--text-strong)]"
    >
      {{ companyName }}
    </p>
    <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)] tabular-nums">
      CNPJ: {{ cnpj }} · Termo de Abertura de Conta Digital GCI SCD
    </p>
    <TcStatusChip :tone="allSigned ? 'success' : 'warning'">
      {{ signedCount }} de {{ totalSigners }} assinados
    </TcStatusChip>
  </div>
</template>
