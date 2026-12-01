<script setup lang="ts">
import TcActionBar from '@/components/theme/TcActionBar.vue';
import TcButton from '@/components/theme/TcButton.vue';
import TcContentSection from '@/components/theme/TcContentSection.vue';
import TcDisplayHeading from '@/components/theme/TcDisplayHeading.vue';
import TcEyebrow from '@/components/theme/TcEyebrow.vue';
import TcPageHero from '@/components/theme/TcPageHero.vue';
import TcStepper from '@/components/theme/TcStepper.vue';
import { ONBOARDING_JOURNEY_STEPS } from '@/constants/onboardingSteps';
import { MOCK_COMPANY_CNPJ, MOCK_COMPANY_NAME } from '@/mocks/onboardingCompany';
import type { SignerRepresentative } from '@/types/signer';
import { publicAsset } from '@/utils/publicAsset';
import { useSignatureRepresentatives } from './useSignatureRepresentatives';
import SignatureCompanyCard from './SignatureCompanyCard.vue';
import SignerList from './SignerList.vue';
import SignatureSimulationControls from './SignatureSimulationControls.vue';

// PLACEHOLDER: mecanismo de assinatura a definir
const props = withDefaults(
  defineProps<{
    representatives: SignerRepresentative[];
    companyName?: string;
    cnpj?: string;
  }>(),
  {
    companyName: MOCK_COMPANY_NAME,
    cnpj: MOCK_COMPANY_CNPJ,
  },
);

const emit = defineEmits<{
  advanceToAnalysis: [];
  back: [];
}>();

const {
  reps,
  totalSigners,
  signedCount,
  allSigned,
  handleToggleSignSingle,
  handleSimulateAllSigned,
} = useSignatureRepresentatives(() => props.representatives);

const photoSrc = publicAsset('assets/refactor/soybeans-harvesting.jpg');

const advance = () => {
  if (allSigned.value) emit('advanceToAnalysis');
};
</script>

<template>
  <div class="theme-client flex min-h-[100dvh] flex-col gap-[var(--space-5)] p-[var(--page-gutter)]">
    <TcPageHero variant="compact" :src="photoSrc" position="center 40%">
      <template #header-actions>
        <TcButton type="button" variant="inverse" size="nav" @click="emit('back')">
          Voltar para documentos
        </TcButton>
      </template>

      <TcEyebrow tone="onDark">Passo 5 de 6</TcEyebrow>

      <TcDisplayHeading as="h1" size="4xl" tone="onDark" class="mt-[var(--space-4)]">
        Assinatura
        <template #second>da abertura de conta.</template>
      </TcDisplayHeading>

      <p
        class="m-0 mt-[var(--space-4)] max-w-[52ch] text-[length:var(--text-md)] leading-[var(--leading-body)] text-[color-mix(in_srgb,var(--white)_92%,transparent)]"
      >
        Enviamos o termo de abertura para assinatura dos sócios e representantes. A análise começa quando todos assinarem.
      </p>

      <template #footer>
        <TcStepper :steps="ONBOARDING_JOURNEY_STEPS" :current="5" />
      </template>
    </TcPageHero>

    <TcContentSection class="rounded-[var(--radius-xl)]">
      <template #label>
        <TcEyebrow>Termo de abertura</TcEyebrow>
        <SignatureCompanyCard
          :company-name="companyName"
          :cnpj="cnpj"
          :all-signed="allSigned"
          :signed-count="signedCount"
          :total-signers="totalSigners"
        />
      </template>

      <div class="flex flex-col gap-[var(--space-5)]">
        <SignerList :reps="reps" :all-signed="allSigned" @toggle-sign="handleToggleSignSingle" />

        <TcActionBar>
          <template #secondary>
            <TcButton type="button" variant="secondary" @click="emit('back')">
              Voltar para documentos
            </TcButton>
          </template>
          <template #primary>
            <TcButton
              type="button"
              variant="primary"
              arrow
              :aria-disabled="allSigned ? undefined : 'true'"
              :class="allSigned ? '' : 'opacity-50'"
              @click="advance"
            >
              Continuar para análise
            </TcButton>
          </template>
        </TcActionBar>
      </div>
    </TcContentSection>

    <!--
      Rodapé só com o atalho de demonstração (sem atendimento nem ©), no mesmo critério das telas
      anteriores. O prompt pedia TcPageFooter; a decisão está em J1.
    -->
    <div
      class="flex flex-wrap items-center justify-between gap-x-[var(--space-6)] gap-y-[var(--space-2)] px-[var(--space-9)] pb-[var(--space-4)] text-[length:var(--text-xs)] text-[color:var(--text-muted)] max-sm:px-[var(--space-5)] [&_button]:inline-flex [&_button]:min-h-[var(--control-arrow)] [&_button]:cursor-pointer [&_button]:items-center [&_button]:rounded-[var(--radius-md)] [&_button]:border-0 [&_button]:bg-transparent [&_button]:px-[var(--space-3)] [&_button]:text-[length:var(--text-xs)] [&_button]:font-[number:var(--weight-semibold)] [&_button]:text-[color:var(--text-link)] [&_button]:hover:underline [&_button]:focus-visible:shadow-[var(--focus-ring)] [&_button]:focus-visible:outline-none"
    >
      <SignatureSimulationControls @simulate-all-signed="handleSimulateAllSigned" />
    </div>
  </div>
</template>
