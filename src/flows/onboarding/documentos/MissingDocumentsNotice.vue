<script setup lang="ts">
import { Info } from 'lucide-vue-next';
import TcNotice from '@/components/theme/TcNotice.vue';
import type { DocumentUploadItem } from '@/types/documentUpload';

defineProps<{
  missingMandatoryDocs: DocumentUploadItem[];
}>();
</script>

<template>
  <TcNotice
    tone="info"
    :icon="Info"
    :title="`Documentos obrigatórios pendentes de envio (${missingMandatoryDocs.length}):`"
  >
    <ul class="m-0 list-disc pl-[var(--space-5)]">
      <li v-for="doc in missingMandatoryDocs" :key="doc.id">
        <span class="font-[number:var(--weight-semibold)]">{{ doc.targetPersonOrEntity }}:</span>
        {{ doc.title }}
      </li>
    </ul>
    <p class="m-0 mt-[var(--space-2)]">
      Anexe os arquivos pendentes acima ou utilize <strong class="font-[number:var(--weight-semibold)]">"Anexar Todos (Demo)"</strong> no rodapé para continuar.
    </p>
  </TcNotice>
</template>
