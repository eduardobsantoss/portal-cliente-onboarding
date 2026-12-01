<script setup lang="ts">
import { Plus } from 'lucide-vue-next';
import TcButton from '@/components/theme/TcButton.vue';
import TcEmptyState from '@/components/theme/TcEmptyState.vue';
import NonPartnerCard from '@/flows/onboarding/dados-complementares/representantes/NonPartnerCard.vue';
import type { NonPartnerEditor } from '@/flows/onboarding/dados-complementares/representantes/useNonPartnerEditor';

const props = defineProps<{
  editor: NonPartnerEditor;
}>();

// refs estáveis do composable (o objeto `editor` não é recriado)
const { reps, openAdd, openEdit, remove } = props.editor;

/** SEÇÃO PRÓPRIA: Representantes Legais Não Sócios (Item 3) */
</script>

<template>
  <div class="flex flex-col gap-[var(--space-4)] border-t border-[color:var(--border-subtle)] pt-[var(--space-6)]">
    <div class="flex flex-col justify-between gap-[var(--space-4)] sm:flex-row sm:items-center">
      <div class="flex min-w-0 flex-col gap-[var(--space-1)]">
        <h3
          class="m-0 text-[length:var(--space-5)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
        >
          Representantes Legais Não Sócios
        </h3>
        <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]">
          Cadastre administradores não sócios ou procuradores com poderes de representação.
        </p>
      </div>
      <TcButton type="button" variant="secondary" @click="openAdd">
        <span class="inline-flex items-center gap-[var(--space-2)]">
          <Plus class="size-[var(--space-4)]" aria-hidden="true" />
          Adicionar representante que não é sócio
        </span>
      </TcButton>
    </div>

    <TcEmptyState v-if="reps.length === 0" title="Nenhum representante">
      Nenhum representante não sócio cadastrado. Se houver administrador ou procurador externo, clique
      acima.
    </TcEmptyState>
    <div v-else class="flex flex-col gap-[var(--space-3)]">
      <NonPartnerCard
        v-for="rep in reps"
        :key="rep.id"
        :rep="rep"
        @edit="openEdit"
        @delete="remove"
      />
    </div>
  </div>
</template>
