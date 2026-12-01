<script setup lang="ts">
import { computed } from 'vue';
import { Check, Pencil, Trash2 } from 'lucide-vue-next';
import TcCheckbox from '@/components/theme/TcCheckbox.vue';
import TcIconButton from '@/components/theme/TcIconButton.vue';
import TcSoftCard from '@/components/theme/TcSoftCard.vue';
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import type { Socio } from '@/types/socio';
import { isSocioComplete } from '@/utils/socio';

const props = defineProps<{
  socio: Socio;
  index: number;
  /** ausente quando é o único sócio (não pode ser removido) */
  onDelete?: (socioId: string) => void;
}>();

const emit = defineEmits<{
  toggleRepresentante: [socioId: string];
  edit: [socio: Socio];
}>();

const isComplete = computed(() => isSocioComplete(props.socio));
</script>

<template>
  <TcSoftCard class="p-[var(--space-6)]">
    <div class="flex flex-col justify-between gap-[var(--space-4)] sm:flex-row sm:items-center">
      <div class="flex min-w-0 items-start gap-[var(--space-4)]">
        <span
          class="inline-flex size-[var(--control-arrow)] shrink-0 items-center justify-center rounded-[var(--radius-full)] bg-[var(--surface-card)] text-[length:var(--text-sm)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
          aria-hidden="true"
        >
          {{ index + 1 }}
        </span>

        <div class="flex min-w-0 flex-col gap-[var(--space-2)]">
          <div class="flex flex-wrap items-center gap-[var(--space-2)]">
            <h4
              class="m-0 text-[length:var(--text-md)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
            >
              {{ socio.nome }}
            </h4>
            <TcStatusChip tone="neutral">{{ socio.responsabilidade }}</TcStatusChip>
          </div>
          <div
            v-if="socio.isRepresentanteLegal || !isComplete"
            class="flex flex-wrap items-center gap-[var(--space-2)]"
          >
            <TcStatusChip v-if="socio.isRepresentanteLegal" tone="success">
              <template #icon><Check /></template>
              Representante Legal
            </TcStatusChip>
            <TcStatusChip v-if="!isComplete" tone="warning">Dados pendentes</TcStatusChip>
          </div>

          <p
            v-if="isComplete"
            class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]"
          >
            CPF/CNPJ: {{ socio.cpfCnpj }} • {{ socio.email }} • {{ socio.telefone }}
          </p>
          <p
            v-else
            class="m-0 text-[length:var(--text-sm)] font-[number:var(--weight-medium)] text-[color:var(--warning-dark)]"
          >
            <template v-if="socio.cargo">{{ socio.cargo }} • </template>Clique em editar para
            completar os dados deste sócio.
          </p>
          <p
            v-if="isComplete"
            class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]"
          >
            {{ socio.cidade }}/{{ socio.uf }} • {{ socio.profissao }} • {{ socio.estadoCivil }}
            <template v-if="socio.regimeBens"> ({{ socio.regimeBens }})</template>
          </p>
        </div>
      </div>

      <div class="flex shrink-0 flex-col items-start gap-[var(--space-3)] self-end sm:self-center">
        <TcCheckbox
          class="whitespace-nowrap"
          :id="`socio-rep-${socio.id}`"
          :model-value="Boolean(socio.isRepresentanteLegal)"
          @update:model-value="emit('toggleRepresentante', socio.id)"
        >
          Representante legal
        </TcCheckbox>

        <div class="flex items-center gap-[var(--space-2)]">
          <TcIconButton
            label="Editar sócio"
            :icon="Pencil"
            variant="outline"
            :size="40"
            @click="emit('edit', socio)"
          />
          <TcIconButton
            v-if="onDelete"
            label="Remover sócio"
            :icon="Trash2"
            variant="outline"
            :size="40"
            @click="props.onDelete?.(socio.id)"
          />
        </div>
      </div>
    </div>
  </TcSoftCard>
</template>
