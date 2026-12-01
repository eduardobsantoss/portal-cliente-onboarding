<script setup lang="ts">
import { LogOut } from 'lucide-vue-next';
import TcButton from '@/components/theme/TcButton.vue';
import TcDisplayHeading from '@/components/theme/TcDisplayHeading.vue';
import TcEyebrow from '@/components/theme/TcEyebrow.vue';
import TcFloatingCard from '@/components/theme/TcFloatingCard.vue';
import TcPageHero from '@/components/theme/TcPageHero.vue';
import TcStepper from '@/components/theme/TcStepper.vue';
import ValidationSpinner from '@/components/ui/ValidationSpinner.vue';
import { ONBOARDING_JOURNEY_STEPS } from '@/constants/onboardingSteps';
import { publicAsset } from '@/utils/publicAsset';
import AnalysisDeadlineNotice from './AnalysisDeadlineNotice.vue';
import AnalysisDemoControls from './AnalysisDemoControls.vue';
import AnalysisSafeExitBanner from './AnalysisSafeExitBanner.vue';

const emit = defineEmits<{
  simulateApprove: [];
  simulateReject: [];
  simulateAdjustment: [];
  backToLogin: [];
}>();

const photoSrc = publicAsset('assets/refactor/campo-soja.jpeg');
</script>

<template>
  <div class="theme-client flex min-h-[100dvh] flex-col gap-[var(--space-5)] p-[var(--page-gutter)]">
    <!-- O véu horizontal é o padrão do TcPageHero (`--scrim-photo`). -->
    <TcPageHero variant="full" :src="photoSrc" position="center 55%">
      <template #header-actions>
        <TcButton type="button" variant="inverse" size="nav" @click="emit('backToLogin')">
          <span class="inline-flex items-center gap-[var(--space-2)]">
            <LogOut class="size-[var(--text-sm)]" aria-hidden="true" />
            Sair com segurança
          </span>
        </TcButton>
      </template>

      <TcEyebrow tone="onDark">Passo 6 de 6</TcEyebrow>

      <TcDisplayHeading as="h1" size="display" tone="onDark" class="mt-[var(--space-6)]">
        Estamos
        <template #second>analisando.</template>
      </TcDisplayHeading>

      <p
        class="m-0 mt-[var(--space-6)] max-w-[40ch] text-[length:var(--text-md)] leading-[var(--leading-body)] text-[color-mix(in_srgb,var(--white)_92%,transparent)]"
      >
        Recebemos seus dados com sucesso. Estamos analisando e entraremos em contato.
      </p>

      <template #aside>
        <TcFloatingCard>
          <div class="flex flex-col items-center gap-[var(--space-3)]" aria-live="polite">
            <ValidationSpinner />
            <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]">
              Análise em andamento
            </p>
          </div>

          <AnalysisDeadlineNotice />
          <AnalysisSafeExitBanner />
        </TcFloatingCard>
      </template>

      <template #footer>
        <TcStepper :steps="ONBOARDING_JOURNEY_STEPS" :current="6" />
      </template>
    </TcPageHero>

    <!--
      Rodapé só com os atalhos de demonstração (sem atendimento nem ©), no mesmo critério das telas
      anteriores. O prompt pedia TcPageFooter; a decisão está em K1.
    -->
    <div
      class="flex flex-wrap items-center justify-between gap-x-[var(--space-6)] gap-y-[var(--space-2)] px-[var(--space-9)] pb-[var(--space-4)] text-[length:var(--text-xs)] text-[color:var(--text-muted)] max-sm:px-[var(--space-5)] [&_button]:inline-flex [&_button]:min-h-[var(--control-arrow)] [&_button]:cursor-pointer [&_button]:items-center [&_button]:rounded-[var(--radius-md)] [&_button]:border-0 [&_button]:bg-transparent [&_button]:px-[var(--space-3)] [&_button]:text-[length:var(--text-xs)] [&_button]:font-[number:var(--weight-semibold)] [&_button]:text-[color:var(--text-link)] [&_button]:hover:underline [&_button]:focus-visible:shadow-[var(--focus-ring)] [&_button]:focus-visible:outline-none"
    >
      <AnalysisDemoControls
        @simulate-approve="emit('simulateApprove')"
        @simulate-reject="emit('simulateReject')"
        @simulate-adjustment="emit('simulateAdjustment')"
      />
    </div>
  </div>
</template>
