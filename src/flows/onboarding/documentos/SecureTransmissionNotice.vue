<script setup lang="ts">
import { Lock } from 'lucide-vue-next';
import type { AccountType } from '@/types/dadosComplementares';

defineProps<{
  accountType: AccountType;
}>();
</script>

<template>
  <p
    class="m-0 flex items-start gap-[var(--space-2)] text-[length:var(--text-xs)] leading-[var(--leading-body)] text-[color:var(--text-muted)]"
  >
    <Lock class="mt-[var(--space-1)] size-[var(--text-sm)] shrink-0" aria-hidden="true" />
    <span>
      <span class="font-[number:var(--weight-semibold)]">Transmissão Segura de Documentos.</span>
      Formatos aceitos: <strong class="font-[number:var(--weight-semibold)]">JPG, JPEG, PNG ou PDF (base64)</strong>
      até <strong class="font-[number:var(--weight-semibold)]">12MB</strong> por arquivo.
      <template v-if="accountType === 'pf'">
        Documento oficial de identificação aceito: <strong class="font-[number:var(--weight-semibold)]">CNH, RG, RNE ou CIN</strong>.
      </template>
      <template v-else>
        Documentos de identificação dos sócios/titular aceitos: <strong class="font-[number:var(--weight-semibold)]">CNH, RG, RNE ou CIN</strong>.
      </template>
    </span>
  </p>
</template>
