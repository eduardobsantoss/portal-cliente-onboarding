<script setup lang="ts">
import { computed } from 'vue';
import TcContentSection from '@/components/theme/TcContentSection.vue';
import TcDisplayHeading from '@/components/theme/TcDisplayHeading.vue';
import TcEyebrow from '@/components/theme/TcEyebrow.vue';
import TcPageHero from '@/components/theme/TcPageHero.vue';
import TcStepper from '@/components/theme/TcStepper.vue';
import AccountTypeSwitch from '@/flows/onboarding/dados-complementares/AccountTypeSwitch.vue';
import DataErrorBanner from '@/flows/onboarding/dados-complementares/DataErrorBanner.vue';
import MockFillButton from '@/flows/onboarding/dados-complementares/MockFillButton.vue';
import PjForm from '@/flows/onboarding/dados-complementares/empresa/PjForm.vue';
import PfForm from '@/flows/onboarding/dados-complementares/pessoa-fisica/PfForm.vue';
import NonPartnerModal from '@/flows/onboarding/dados-complementares/representantes/NonPartnerModal.vue';
import SocioModal from '@/flows/onboarding/dados-complementares/socios/SocioModal.vue';
import { useComplementaryForm } from '@/flows/onboarding/dados-complementares/useComplementaryForm';
import { PJ_STEP_LABELS, PJ_TOTAL_STEPS } from '@/constants/complementaryForm';
import { ONBOARDING_JOURNEY_STEPS } from '@/constants/onboardingSteps';
import { publicAsset } from '@/utils/publicAsset';
import type { ComplementaryFormSubmitPayload } from '@/types/dadosComplementares';

const props = defineProps<{
  /** CNPJ informado no cadastro da landing (com máscara); é consultado ao abrir o formulário. */
  initialCnpj?: string;
}>();

const emit = defineEmits<{
  submit: [payload?: ComplementaryFormSubmitPayload];
  /** declarado por compatibilidade com o roteador; o formulário não dispara 'back' */
  back: [];
}>();

const form = useComplementaryForm((payload) => emit('submit', payload), {
  initialCnpj: props.initialCnpj,
});
const {
  accountType,
  hasDataErrors,
  dataErrorMessage,
  validationErrorNotice,
  pf,
  pj,
  cnpjLookup,
  cpfLookup,
  sociosEditor,
  nonPartnerEditor,
  selectAccountType,
  fillWithMock,
  handleSubmit,
} = form;
// refs estáveis do composable (desestruturadas para serem desembrulhadas no template)
const { pfData, setPfData, pfLockedFields, showOptionals, toggleOptionals } = pf;
const { status: cpfStatus, errorMessage: cpfError, handleCpfChange } = cpfLookup;

const photoSrc = publicAsset('assets/refactor/soybeans-harvesting.jpg');

const HERO_PARAGRAPH =
  'Preencha as informações cadastrais necessárias para formalizar a abertura da sua conta junto ao Grupo Ceres Investimentos.';

const pjStep = computed(() => pj.pjStep.value);
const labelEyebrow = computed(() =>
  accountType.value === 'pj' ? PJ_STEP_LABELS[pjStep.value] : 'Dados do titular',
);
const labelHelper = computed(
  () =>
    'Informe o documento. Buscamos os dados na nossa base e você preenche o que aparecer em branco.',
);
</script>

<template>
  <div class="theme-client flex min-h-[100dvh] flex-col gap-[var(--space-5)] p-[var(--page-gutter)]">
    <TcPageHero
      variant="compact"
      :src="photoSrc"
      position="center 40%"
    >
      <TcEyebrow tone="onDark">Passo 3 de 6</TcEyebrow>

      <TcDisplayHeading as="h1" size="4xl" tone="onDark" class="mt-[var(--space-4)]">
        Dados
        <template #second>{{ accountType === 'pf' ? 'do titular.' : 'da sua empresa.' }}</template>
      </TcDisplayHeading>

      <p
        class="m-0 mt-[var(--space-4)] max-w-[52ch] text-[length:var(--text-md)] leading-[var(--leading-body)] text-[color-mix(in_srgb,var(--white)_92%,transparent)]"
      >
        {{ HERO_PARAGRAPH }}
      </p>

      <template #footer>
        <TcStepper :steps="ONBOARDING_JOURNEY_STEPS" :current="3" />
      </template>
    </TcPageHero>

    <!-- ComplementaryBanner.vue não é mais renderizado; o texto dele foi para o hero. -->

    <TcContentSection class="rounded-[var(--radius-xl)]">
      <template #label>
        <TcEyebrow>{{ labelEyebrow }}</TcEyebrow>
        <p v-if="accountType === 'pj'" class="m-0">
          Passo {{ pjStep }} de {{ PJ_TOTAL_STEPS }}
        </p>
        <p class="m-0">{{ labelHelper }}</p>
      </template>

      <div class="flex flex-col gap-[var(--space-6)]">
        <DataErrorBanner v-if="hasDataErrors" :message="dataErrorMessage" />

        <PfForm
          v-if="accountType === 'pf'"
          :pf-data="pfData"
          :set-pf-data="setPfData"
          :show-optionals="showOptionals"
          :has-data-errors="hasDataErrors"
          :locked-fields="pfLockedFields"
          :lookup-status="cpfStatus"
          :lookup-error="cpfError"
          @cpf-change="handleCpfChange"
          @toggle-optionals="toggleOptionals"
          @submit="handleSubmit"
        />

        <PjForm
          v-if="accountType === 'pj'"
          :pj="pj"
          :cnpj-lookup="cnpjLookup"
          :has-data-errors="hasDataErrors"
          :socios-editor="sociosEditor"
          :non-partner-editor="nonPartnerEditor"
          :validation-error-notice="validationErrorNotice"
          @submit="handleSubmit()"
        />
      </div>
    </TcContentSection>

    <!--
      Rodapé só com os atalhos de demonstração (sem atendimento nem ©), alinhado ao pedido nas
      telas de SMS/biometria. O `TcPageFooter` completo continua disponível para outras telas.
    -->
    <div
      class="flex flex-wrap items-center justify-between gap-x-[var(--space-6)] gap-y-[var(--space-2)] px-[var(--space-9)] pb-[var(--space-4)] text-[length:var(--text-xs)] text-[color:var(--text-muted)] max-sm:px-[var(--space-5)] [&_button]:inline-flex [&_button]:min-h-[var(--control-arrow)] [&_button]:cursor-pointer [&_button]:items-center [&_button]:rounded-[var(--radius-md)] [&_button]:border-0 [&_button]:bg-transparent [&_button]:px-[var(--space-3)] [&_button]:text-[length:var(--text-xs)] [&_button]:font-[number:var(--weight-semibold)] [&_button]:text-[color:var(--text-link)] [&_button]:hover:underline [&_button]:focus-visible:shadow-[var(--focus-ring)] [&_button]:focus-visible:outline-none"
    >
      <AccountTypeSwitch :account-type="accountType" @select="selectAccountType" />
      <MockFillButton @click="fillWithMock" />
    </div>

    <SocioModal :editor="sociosEditor" />
    <NonPartnerModal :editor="nonPartnerEditor" />
  </div>
</template>
