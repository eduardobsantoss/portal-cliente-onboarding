<script setup lang="ts">
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import type { DocumentUploadItem } from '@/types/documentUpload';

defineProps<{
  doc: DocumentUploadItem;
}>();
</script>

<template>
  <div class="flex flex-wrap items-center gap-[var(--space-2)]">
    <h4
      class="m-0 text-[length:var(--text-base)] font-[number:var(--weight-semibold)] leading-[var(--leading-snug)] text-[color:var(--text-strong)]"
    >
      {{ doc.title }}
    </h4>
    <TcStatusChip v-if="doc.cargo" tone="neutral">{{ doc.cargo }}</TcStatusChip>
    <TcStatusChip tone="neutral">{{ doc.isRequired ? 'Obrigatório' : 'Opcional' }}</TcStatusChip>
  </div>
</template>
