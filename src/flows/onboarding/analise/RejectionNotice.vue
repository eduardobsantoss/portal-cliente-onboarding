<script setup lang="ts">
import TcButton from '@/components/theme/TcButton.vue';
import TcDisplayHeading from '@/components/theme/TcDisplayHeading.vue';
import TcEyebrow from '@/components/theme/TcEyebrow.vue';
import TcFloatingCard from '@/components/theme/TcFloatingCard.vue';
import TcPageHero from '@/components/theme/TcPageHero.vue';
import { LOGIN_SUPPORT_PHONE } from '@/constants/login';
import { publicAsset } from '@/utils/publicAsset';

const emit = defineEmits<{
  backToLogin: [];
  retryDemo: [];
}>();

const photoSrc = publicAsset('assets/refactor/campo-soja.jpeg');
</script>

<template>
  <div class="theme-client flex min-h-[100dvh] flex-col gap-[var(--space-5)] p-[var(--page-gutter)]">
    <TcPageHero variant="full" :src="photoSrc" position="center 55%">
      <template #header-actions>
        <TcButton type="button" variant="inverse" size="nav" @click="emit('backToLogin')">
          Voltar ao login
        </TcButton>
      </template>

      <TcEyebrow tone="onDark">Status da solicitação</TcEyebrow>

      <TcDisplayHeading as="h1" size="display" tone="onDark" class="mt-[var(--space-6)]">
        Solicitação
        <template #second>não aprovada.</template>
      </TcDisplayHeading>

      <p
        class="m-0 mt-[var(--space-6)] max-w-[40ch] text-[length:var(--text-md)] leading-[var(--leading-body)] text-[color-mix(in_srgb,var(--white)_92%,transparent)]"
      >
        Não foi possível abrir a sua conta neste momento junto ao Grupo Ceres Investimentos.
      </p>

      <template #aside>
        <TcFloatingCard>
          <div class="flex flex-col gap-[var(--space-1)]">
            <p class="m-0 text-[length:var(--text-xs)] text-[color:var(--text-muted)]">
              Precisa de ajuda?
            </p>
            <p
              class="m-0 text-[length:var(--space-5)] font-[number:var(--weight-bold)] leading-[var(--leading-snug)] text-[color:var(--text-strong)]"
            >
              Fale com o atendimento
            </p>
            <p class="m-0 text-[length:var(--text-base)] text-[color:var(--text-strong)] tabular-nums">
              {{ LOGIN_SUPPORT_PHONE }}
            </p>
          </div>

          <TcButton
            type="button"
            variant="primary"
            arrow
            class="w-full"
            @click="emit('backToLogin')"
          >
            Voltar ao início
          </TcButton>
        </TcFloatingCard>
      </template>
    </TcPageHero>

    <!--
      Rodapé só com o atalho de demonstração (sem atendimento nem ©), no mesmo critério das telas
      anteriores. O prompt pedia TcPageFooter; a decisão está em K1.
    -->
    <div
      class="flex flex-wrap items-center justify-between gap-x-[var(--space-6)] gap-y-[var(--space-2)] px-[var(--space-9)] pb-[var(--space-4)] text-[length:var(--text-xs)] text-[color:var(--text-muted)] max-sm:px-[var(--space-5)] [&_button]:inline-flex [&_button]:min-h-[var(--control-arrow)] [&_button]:cursor-pointer [&_button]:items-center [&_button]:rounded-[var(--radius-md)] [&_button]:border-0 [&_button]:bg-transparent [&_button]:px-[var(--space-3)] [&_button]:text-[length:var(--text-xs)] [&_button]:font-[number:var(--weight-semibold)] [&_button]:text-[color:var(--text-link)] [&_button]:hover:underline [&_button]:focus-visible:shadow-[var(--focus-ring)] [&_button]:focus-visible:outline-none"
    >
      <button type="button" @click="emit('retryDemo')">Reiniciar simulação (demo)</button>
    </div>
  </div>
</template>
