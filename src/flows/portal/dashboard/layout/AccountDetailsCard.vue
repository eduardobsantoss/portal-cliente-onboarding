<script setup lang="ts">
import { Check, Copy } from 'lucide-vue-next';
import TcButton from '@/components/theme/TcButton.vue';
import TcSoftCard from '@/components/theme/TcSoftCard.vue';
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import { PORTAL_ACCOUNT } from '@/mocks/portalAccount';

/** Cartão "Dados da Conta" do menu do usuário (com botão de copiar). */
defineProps<{
  copiedAccountInfo: boolean;
  handleCopyAccountInfo: () => void;
}>();
</script>

<template>
  <TcSoftCard class="flex flex-col gap-[var(--space-3)] p-[var(--space-4)]">
    <div class="flex items-center justify-between gap-[var(--space-2)]">
      <p
        class="m-0 text-[length:var(--text-xs)] font-[number:var(--weight-semibold)] text-[color:var(--text-muted)]"
      >
        Dados da Conta
      </p>
      <TcStatusChip tone="neutral">{{ PORTAL_ACCOUNT.bank }}</TcStatusChip>
    </div>

    <dl class="m-0 flex flex-col gap-[var(--space-2)]">
      <div class="flex items-baseline justify-between gap-[var(--space-3)]">
        <dt class="text-[length:var(--text-eyebrow)] text-[color:var(--text-muted)]">Agência</dt>
        <dd
          class="m-0 text-[length:var(--text-base)] font-[number:var(--weight-semibold)] text-[color:var(--text-strong)] tabular-nums"
        >
          {{ PORTAL_ACCOUNT.agency }}
        </dd>
      </div>
      <div class="flex items-baseline justify-between gap-[var(--space-3)]">
        <dt class="text-[length:var(--text-eyebrow)] text-[color:var(--text-muted)]">Conta corrente</dt>
        <dd
          class="m-0 text-[length:var(--text-base)] font-[number:var(--weight-semibold)] text-[color:var(--text-strong)] tabular-nums"
        >
          {{ PORTAL_ACCOUNT.checkingAccount }}
        </dd>
      </div>
      <div class="flex items-baseline justify-between gap-[var(--space-3)]">
        <dt class="text-[length:var(--text-eyebrow)] text-[color:var(--text-muted)]">Titular</dt>
        <dd
          class="m-0 text-right text-[length:var(--text-base)] font-[number:var(--weight-semibold)] text-[color:var(--text-strong)]"
        >
          {{ PORTAL_ACCOUNT.holder }}
        </dd>
      </div>
      <div class="flex items-baseline justify-between gap-[var(--space-3)]">
        <dt class="text-[length:var(--text-eyebrow)] text-[color:var(--text-muted)]">CNPJ</dt>
        <dd
          class="m-0 text-[length:var(--text-base)] font-[number:var(--weight-semibold)] text-[color:var(--text-strong)] tabular-nums"
        >
          {{ PORTAL_ACCOUNT.cnpj }}
        </dd>
      </div>
    </dl>

    <TcButton
      type="button"
      variant="secondary"
      size="nav"
      class="w-full"
      @click="handleCopyAccountInfo"
    >
      <span class="inline-flex items-center gap-[var(--space-2)]">
        <Check v-if="copiedAccountInfo" class="size-[var(--text-sm)]" aria-hidden="true" />
        <Copy v-else class="size-[var(--text-sm)]" aria-hidden="true" />
        {{ copiedAccountInfo ? 'Dados da conta copiados!' : 'Copiar dados bancários' }}
      </span>
    </TcButton>
  </TcSoftCard>
</template>
