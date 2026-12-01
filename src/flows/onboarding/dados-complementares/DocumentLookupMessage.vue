<script setup lang="ts">
import { AlertCircle, CheckCircle2, Loader2 } from 'lucide-vue-next';
import type { DocumentLookupStatus } from '@/types/dadosComplementares';

defineProps<{
  status: DocumentLookupStatus;
  errorMessage: string | null;
  loadingMessage: string;
  successMessage: string;
}>();
</script>

<template>
  <p
    v-if="status === 'loading'"
    class="m-0 mt-[var(--space-2)] flex items-center gap-[var(--space-1)] text-[length:var(--text-xs)] text-[color:var(--text-muted)]"
  >
    <Loader2 class="size-[14px] shrink-0 animate-spin motion-reduce:animate-none" aria-hidden="true" />
    {{ loadingMessage }}
  </p>
  <p
    v-else-if="status === 'error' && errorMessage"
    role="alert"
    class="m-0 mt-[var(--space-2)] flex items-start gap-[var(--space-1)] text-[length:var(--text-xs)] text-[color:var(--danger-dark)]"
  >
    <AlertCircle class="mt-px size-[14px] shrink-0" aria-hidden="true" />
    {{ errorMessage }}
  </p>
  <p
    v-else-if="status === 'success'"
    class="m-0 mt-[var(--space-2)] flex items-center gap-[var(--space-1)] text-[length:var(--text-xs)] text-[color:var(--success-dark)]"
  >
    <CheckCircle2 class="size-[14px] shrink-0" aria-hidden="true" />
    {{ successMessage }}
  </p>
</template>
