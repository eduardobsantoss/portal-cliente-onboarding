<script setup lang="ts">
import type { SignerRepresentative } from '@/types/signer';
import SignerCard from './SignerCard.vue';

defineProps<{
  reps: SignerRepresentative[];
  allSigned: boolean;
}>();

const emit = defineEmits<{ toggleSign: [id: string] }>();
</script>

<template>
  <div class="flex flex-col gap-[var(--space-3)]">
    <div class="flex items-baseline justify-between gap-[var(--space-3)]">
      <h2
        class="m-0 text-[length:var(--text-sm)] font-[number:var(--weight-semibold)] text-[color:var(--text-strong)]"
      >
        Signatários
      </h2>
      <span class="text-[length:var(--text-xs)] text-[color:var(--text-muted)]">
        {{ allSigned ? 'Todas as assinaturas coletadas' : 'Aguardando formalização' }}
      </span>
    </div>

    <ul class="m-0 flex list-none flex-col gap-[var(--space-3)] p-0">
      <li v-for="rep in reps" :key="rep.id">
        <SignerCard :rep="rep" @toggle-sign="emit('toggleSign', rep.id)" />
      </li>
    </ul>
  </div>
</template>
