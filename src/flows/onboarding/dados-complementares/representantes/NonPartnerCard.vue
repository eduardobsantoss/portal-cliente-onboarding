<script setup lang="ts">
import { Pencil, Trash2 } from 'lucide-vue-next';
import TcIconButton from '@/components/theme/TcIconButton.vue';
import TcSoftCard from '@/components/theme/TcSoftCard.vue';
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import type { NonPartnerRepresentative } from '@/types/representante';

const props = defineProps<{
  rep: NonPartnerRepresentative;
}>();

const emit = defineEmits<{
  edit: [rep: NonPartnerRepresentative];
  delete: [id: string];
}>();
</script>

<template>
  <TcSoftCard class="p-[var(--space-6)]">
    <div class="flex flex-col justify-between gap-[var(--space-4)] sm:flex-row sm:items-center">
      <div class="flex min-w-0 items-start gap-[var(--space-4)]">
        <span
          class="inline-flex size-[var(--control-arrow)] shrink-0 items-center justify-center rounded-[var(--radius-full)] bg-[var(--surface-card)] text-[length:var(--text-xs)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
          aria-hidden="true"
        >
          RL
        </span>

        <div class="flex min-w-0 flex-col gap-[var(--space-2)]">
          <div class="flex flex-wrap items-center gap-[var(--space-2)]">
            <h4
              class="m-0 text-[length:var(--text-md)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
            >
              {{ rep.nome }}
            </h4>
            <TcStatusChip tone="warning">{{ rep.vinculo }}</TcStatusChip>
            <TcStatusChip tone="neutral">Cargo: {{ rep.cargo }}</TcStatusChip>
          </div>
          <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]">
            CPF: {{ rep.cpf }} • {{ rep.email }} • {{ rep.telefone }}
          </p>
          <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]">
            Estado civil: {{ rep.estadoCivil }}
            <template v-if="rep.nomeConjuge">
              • Cônjuge: {{ rep.nomeConjuge }} ({{ rep.regimeBens || 'Comunhão parcial' }})
            </template>
          </p>
        </div>
      </div>

      <div class="flex items-center gap-[var(--space-2)] self-end sm:self-center">
        <TcIconButton
          label="Editar representante"
          :icon="Pencil"
          variant="outline"
          :size="40"
          @click="emit('edit', rep)"
        />
        <TcIconButton
          label="Remover representante"
          :icon="Trash2"
          variant="outline"
          :size="40"
          @click="emit('delete', props.rep.id)"
        />
      </div>
    </div>
  </TcSoftCard>
</template>
