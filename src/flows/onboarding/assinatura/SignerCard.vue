<script setup lang="ts">
import { computed } from 'vue';
import { Check, Clock } from 'lucide-vue-next';
import TcButton from '@/components/theme/TcButton.vue';
import TcSoftCard from '@/components/theme/TcSoftCard.vue';
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import type { SignerRepresentative } from '@/types/signer';
import { maskEmail } from '@/utils/maskEmail';

const props = defineProps<{
  rep: SignerRepresentative;
}>();

const emit = defineEmits<{ toggleSign: [] }>();

const isSigned = computed(() => props.rep.status === 'Assinado');

const roleLabel = computed(
  () =>
    props.rep.role ||
    (props.rep.type === 'nao_socio' ? props.rep.vinculo || 'Procurador' : 'Representante Legal'),
);
</script>

<template>
  <TcSoftCard class="p-[var(--space-6)]">
    <div class="flex flex-col justify-between gap-[var(--space-4)] sm:flex-row sm:items-center">
      <div class="flex min-w-0 items-start gap-[var(--space-4)]">
        <span
          class="inline-flex size-[var(--control-arrow)] shrink-0 items-center justify-center rounded-[var(--radius-full)]"
          :class="
            isSigned
              ? 'bg-[var(--surface-brand)] text-[color:var(--text-on-brand)]'
              : 'bg-[var(--surface-card)] text-[color:var(--text-muted)]'
          "
          aria-hidden="true"
        >
          <Check v-if="isSigned" class="size-[var(--space-5)]" />
          <Clock v-else class="size-[var(--space-5)]" />
        </span>

        <div class="flex min-w-0 flex-col gap-[var(--space-1)]">
          <h3
            class="m-0 text-[length:var(--text-md)] font-[number:var(--weight-bold)] leading-[var(--leading-snug)] text-[color:var(--text-strong)]"
          >
            {{ rep.name }}
          </h3>
          <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]">
            {{ roleLabel }}
          </p>
          <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)] tabular-nums">
            E-mail: {{ maskEmail(rep.email) }} · CPF: {{ rep.cpf }}
          </p>
          <p
            v-if="isSigned && rep.signedAt"
            class="m-0 text-[length:var(--text-xs)] text-[color:var(--success-dark)]"
          >
            Formalizado digitalmente ({{ rep.signedAt }})
          </p>
        </div>
      </div>

      <div class="flex shrink-0 flex-wrap items-center gap-[var(--space-3)] self-end sm:self-center">
        <TcStatusChip :tone="isSigned ? 'success' : 'warning'">
          {{ isSigned ? 'Assinado' : 'Aguardando assinatura' }}
        </TcStatusChip>
        <TcButton type="button" variant="secondary" size="nav" @click="emit('toggleSign')">
          {{ isSigned ? 'Desmarcar' : 'Assinar' }}
        </TcButton>
      </div>
    </div>
  </TcSoftCard>
</template>
