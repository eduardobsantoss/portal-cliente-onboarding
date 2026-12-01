<script setup lang="ts">
import { computed } from 'vue';
import TcFileRow from '@/components/theme/TcFileRow.vue';
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import type { DocumentUploadItem } from '@/types/documentUpload';
import DocumentNumberField from './DocumentNumberField.vue';
import DocumentTitleRow from './DocumentTitleRow.vue';
import DocumentUploadActions from './DocumentUploadActions.vue';

const props = defineProps<{
  doc: DocumentUploadItem;
  docNumber: string;
  isUploading: boolean;
}>();

const emit = defineEmits<{
  documentNumberChange: [value: string];
  fileSelect: [file: File];
  remove: [];
}>();

const status = computed(() => {
  if (props.isUploading) return 'uploading' as const;
  if (props.doc.isRegularizationNeeded) return 'attention' as const;
  if (props.doc.uploaded) return 'uploaded' as const;
  return 'empty' as const;
});
</script>

<template>
  <TcFileRow :description="doc.description" :status="status">
    <template #title>
      <DocumentTitleRow :doc="doc" />
    </template>

    <template v-if="doc.isPersonDoc" #field>
      <DocumentNumberField
        :id="`doc-number-${doc.id}`"
        :value="docNumber"
        @change="emit('documentNumberChange', $event)"
      />
    </template>

    <template v-if="doc.uploaded && !doc.isRegularizationNeeded" #details>
      <p class="m-0 text-[length:var(--text-xs)] text-[color:var(--text-muted)] tabular-nums">
        {{ doc.fileName }} • {{ doc.fileSize }}
      </p>
    </template>

    <template v-if="!isUploading && (doc.isRegularizationNeeded || doc.uploaded)" #meta>
      <TcStatusChip v-if="doc.isRegularizationNeeded" tone="warning">Ajuste necessário</TcStatusChip>
      <TcStatusChip v-else tone="success">Enviado</TcStatusChip>
    </template>

    <template #actions>
      <DocumentUploadActions
        :doc="doc"
        :is-uploading="isUploading"
        @file-select="emit('fileSelect', $event)"
        @remove="emit('remove')"
      />
    </template>

    <template v-if="doc.isRegularizationNeeded && doc.regularizationReason" #notice>
      <p class="m-0 text-[length:var(--text-xs)] text-[color:var(--warning-dark)]">
        <strong class="font-[number:var(--weight-bold)]">Motivo:</strong>
        {{ doc.regularizationReason }}
      </p>
    </template>
  </TcFileRow>
</template>
