<script setup lang="ts">
import { Trash2, Upload } from 'lucide-vue-next';
import FileUpload from '@/components/ui/FileUpload.vue';
import FileUploadTrigger from '@/components/ui/FileUploadTrigger.vue';
import TcIconButton from '@/components/theme/TcIconButton.vue';
import { UPLOAD_ACCEPT_ATTRIBUTE } from '@/constants/documentUpload';
import type { DocumentUploadItem } from '@/types/documentUpload';

defineProps<{
  doc: DocumentUploadItem;
  isUploading: boolean;
}>();

const emit = defineEmits<{
  fileSelect: [file: File];
  remove: [];
}>();
</script>

<template>
  <div class="flex items-center gap-[var(--space-2)]">
    <FileUploadTrigger
      v-if="!isUploading"
      :input-id="`file-input-${doc.id}`"
      class-name=""
    >
      <Upload class="size-[var(--text-sm)]" aria-hidden="true" />
      Enviar arquivo
    </FileUploadTrigger>
    <TcIconButton
      v-if="!isUploading && doc.uploaded && !doc.isRegularizationNeeded"
      label="Remover arquivo"
      :icon="Trash2"
      variant="outline"
      :size="40"
      @click="emit('remove')"
    />

    <FileUpload
      :id="`file-input-${doc.id}`"
      :accept="UPLOAD_ACCEPT_ATTRIBUTE"
      @file-select="emit('fileSelect', $event)"
    />
  </div>
</template>
