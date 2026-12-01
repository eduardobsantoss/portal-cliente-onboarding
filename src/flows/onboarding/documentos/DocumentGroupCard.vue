<script setup lang="ts">
import { computed, useId } from 'vue';
import { Building2, User } from 'lucide-vue-next';
import TcAccordion from '@/components/theme/TcAccordion.vue';
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import { DOCUMENT_ENTITY_COMPANY } from '@/constants/requiredDocuments';
import type { DocumentUploadItem } from '@/types/documentUpload';
import DocumentUploadRow from './DocumentUploadRow.vue';

const props = defineProps<{
  groupTitle: string;
  groupDocs: DocumentUploadItem[];
  docNumbers: Record<string, string>;
  activeUploadingId: string | null;
  isOpen: boolean;
}>();

const emit = defineEmits<{
  toggle: [];
  documentNumberChange: [docId: string, value: string];
  fileUpload: [docId: string, file: File];
  removeFile: [docId: string];
}>();

const accordionId = useId();

interface DocumentSection {
  title: string | null;
  docs: DocumentUploadItem[];
}

// Itens consecutivos com o mesmo `section` (ex.: um upload por exercício) ficam sob um título comum.
const sections = computed<DocumentSection[]>(() => {
  const result: DocumentSection[] = [];
  for (const doc of props.groupDocs) {
    const title = doc.section ?? null;
    const last = result[result.length - 1];
    if (last && title !== null && last.title === title) {
      last.docs.push(doc);
    } else {
      result.push({ title, docs: [doc] });
    }
  }
  return result;
});

const groupUploaded = computed(
  () => props.groupDocs.filter((d) => d.uploaded && !d.isRegularizationNeeded).length,
);
const isGroupCompany = computed(() =>
  props.groupDocs.some((d) => d.entityType === DOCUMENT_ENTITY_COMPANY),
);
const isGroupComplete = computed(() => groupUploaded.value === props.groupDocs.length);

const sectionUploaded = (docs: DocumentUploadItem[]) =>
  docs.filter((d) => d.uploaded && !d.isRegularizationNeeded).length;
</script>

<template>
  <TcAccordion :id="accordionId" :title="groupTitle" :open="isOpen" @toggle="emit('toggle')">
    <template #leading>
      <span
        class="inline-flex size-full items-center justify-center rounded-[var(--radius-full)] bg-[var(--surface-card)] text-[color:var(--text-strong)]"
      >
        <Building2 v-if="isGroupCompany" class="size-[var(--space-5)]" aria-hidden="true" />
        <User v-else class="size-[var(--space-5)]" aria-hidden="true" />
      </span>
    </template>

    <template #meta>
      <TcStatusChip :tone="isGroupComplete ? 'success' : 'neutral'">
        {{ groupUploaded }} de {{ groupDocs.length }} enviados
      </TcStatusChip>
    </template>

    <div class="flex flex-col gap-[var(--space-5)]">
      <div
        v-for="(section, sectionIndex) in sections"
        :key="section.title ?? `plain-${sectionIndex}`"
        class="flex flex-col gap-[var(--space-3)]"
      >
        <div
          v-if="section.title"
          class="flex items-baseline justify-between gap-[var(--space-3)]"
        >
          <h4
            class="m-0 text-[length:var(--text-base)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
          >
            {{ section.title }}
          </h4>
          <span class="shrink-0 text-[length:var(--text-xs)] text-[color:var(--text-muted)] tabular-nums">
            {{ sectionUploaded(section.docs) }} de {{ section.docs.length }} enviados
          </span>
        </div>
        <DocumentUploadRow
          v-for="doc in section.docs"
          :key="doc.id"
          :doc="doc"
          :doc-number="docNumbers[doc.id] ?? doc.documentNumber ?? ''"
          :is-uploading="activeUploadingId === doc.id"
          @document-number-change="(value: string) => emit('documentNumberChange', doc.id, value)"
          @file-select="(file: File) => emit('fileUpload', doc.id, file)"
          @remove="emit('removeFile', doc.id)"
        />
      </div>
    </div>
  </TcAccordion>
</template>
