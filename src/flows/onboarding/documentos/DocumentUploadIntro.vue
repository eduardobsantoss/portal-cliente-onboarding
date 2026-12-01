<script lang="ts">
import type { AccountType } from '@/types/dadosComplementares';

/** Texto do hero de envio de documentos. O componente em si não é mais montado. */
export function documentUploadIntroText(accountType: AccountType): string {
  return accountType === 'pf'
    ? 'Envie o documento de identificação oficial do titular (CNH, RG, RNE ou CIN) nos formatos JPG, JPEG, PNG ou PDF até 12MB.'
    : 'Envie os documentos cadastrais e financeiros da empresa (Contrato/Estatuto, Alteração Contratual, Organograma, Balanço e Faturamento por exercício, Endividamento) e a documentação pessoal de cada sócio/representante cadastrado.';
}
</script>

<template>
  <!-- Título e parágrafo foram para o hero de OnboardingDocumentUpload. -->
</template>
