<script setup lang="ts">
import { computed, ref } from 'vue';
import TcContentSection from '@/components/theme/TcContentSection.vue';
import TcDisplayHeading from '@/components/theme/TcDisplayHeading.vue';
import TcEyebrow from '@/components/theme/TcEyebrow.vue';
import TcPageHero from '@/components/theme/TcPageHero.vue';
import TcStepper from '@/components/theme/TcStepper.vue';
import { ONBOARDING_JOURNEY_STEPS } from '@/constants/onboardingSteps';
import { MOCK_COMPANY_CNPJ, MOCK_COMPANY_NAME } from '@/mocks/onboardingCompany';
import { DEFAULT_ONBOARDING_SOCIOS } from '@/mocks/onboardingDocumentSocios';
import type { AccountType } from '@/types/dadosComplementares';
import type { DocumentsMode, DocumentUploadItem } from '@/types/documentUpload';
import type { NonPartnerRepresentative } from '@/types/representante';
import type { Socio } from '@/types/socio';
import { getDocumentStats } from '@/utils/documentStats';
import { publicAsset } from '@/utils/publicAsset';
import type { RequiredDocumentsInput } from '@/utils/requiredDocuments';
import AttachAllDemoButton from './AttachAllDemoButton.vue';
import DocumentGroupList from './DocumentGroupList.vue';
import { documentUploadIntroText } from './DocumentUploadIntro.vue';
import DocumentUploadActionsBar from './DocumentUploadActionsBar.vue';
import MissingDocumentsNotice from './MissingDocumentsNotice.vue';
import RegularizationAlert from './RegularizationAlert.vue';
import SecureTransmissionNotice from './SecureTransmissionNotice.vue';
import SimplesDemoToggle from './SimplesDemoToggle.vue';
import UploadErrorBanner from './UploadErrorBanner.vue';
import UploadProgressHeader from './UploadProgressHeader.vue';
import { useDocumentUploads } from './useDocumentUploads';
import { useRequiredDocuments } from './useRequiredDocuments';

const props = withDefaults(
  defineProps<{
    accountType?: AccountType;
    socios?: Socio[];
    nonPartnerRepresentatives?: NonPartnerRepresentative[];
    companyName?: string;
    cnpj?: string;
    tipoEmpresa?: string;
    hasProcurador?: boolean;
    isSimplesNacional?: boolean;
    documentsMode?: DocumentsMode;
    initialDocuments?: DocumentUploadItem[] | null;
    adjustmentRequestId?: number;
    appliedAdjustmentRequestId?: number;
  }>(),
  {
    accountType: 'pj',
    socios: () => DEFAULT_ONBOARDING_SOCIOS,
    nonPartnerRepresentatives: () => [],
    companyName: MOCK_COMPANY_NAME,
    cnpj: MOCK_COMPANY_CNPJ,
    tipoEmpresa: 'Sociedade empresária limitada',
    hasProcurador: false,
    isSimplesNacional: false,
    documentsMode: undefined,
    initialDocuments: null,
    adjustmentRequestId: 0,
    appliedAdjustmentRequestId: 0,
  }
);

const emit = defineEmits<{
  documentsChange: [documents: DocumentUploadItem[]];
  adjustmentApplied: [requestId: number];
  submitDocs: [outcome?: 'approved' | 'rejected' | 'pending'];
  back: [];
  cancelRequest: [];
}>();

const documentsMode = computed<DocumentsMode>(() => props.documentsMode ?? 'initial');
// Parte da consulta de CNPJ; o botão discreto da demo alterna o cenário (refaz a lista de documentos).
// Um rascunho salvo (volta à etapa) manda: se ele já tem os DAS, o cenário era Simples.
const isSimples = ref(
  props.initialDocuments?.length
    ? props.initialDocuments.some((doc) => doc.id.startsWith('pj-das-'))
    : props.isSimplesNacional
);
const requiredDocumentsInput = computed<RequiredDocumentsInput>(() => ({
  accountType: props.accountType,
  socios: props.socios,
  nonPartnerRepresentatives: props.nonPartnerRepresentatives,
  companyName: props.companyName,
  tipoEmpresa: props.tipoEmpresa,
  hasProcurador: props.hasProcurador,
  isSimplesNacional: isSimples.value,
}));

const buildDocuments = useRequiredDocuments(requiredDocumentsInput);
const {
  documentList,
  docNumbers,
  activeUploadingId,
  uploadError,
  hasRegularization,
  handleFileUpload,
  handleRemoveFile,
  handleAttachAllDemo,
  handleDocumentNumberChange,
  dismissUploadError,
} = useDocumentUploads(buildDocuments, requiredDocumentsInput, () => ({
  initialDocuments: props.initialDocuments,
  onDocumentsChange: (documents) => emit('documentsChange', documents),
  mode: documentsMode.value,
  adjustmentRequestId: props.adjustmentRequestId,
  appliedAdjustmentRequestId: props.appliedAdjustmentRequestId,
  onAdjustmentApplied: (requestId) => emit('adjustmentApplied', requestId),
}));

const stats = computed(() => getDocumentStats(documentList.value));
const photoSrc = publicAsset('assets/refactor/soybeans-harvesting.jpg');
const introText = computed(() => documentUploadIntroText(props.accountType));
</script>

<template>
  <div class="theme-client flex min-h-[100dvh] flex-col gap-[var(--space-5)] p-[var(--page-gutter)]">
    <TcPageHero variant="compact" :src="photoSrc" position="center 40%">
      <TcEyebrow tone="onDark">Passo 4 de 6</TcEyebrow>

      <TcDisplayHeading as="h1" size="4xl" tone="onDark" class="mt-[var(--space-4)]">
        Envio de
        <template #second>documentos.</template>
      </TcDisplayHeading>

      <p
        class="m-0 mt-[var(--space-4)] max-w-[52ch] text-[length:var(--text-md)] leading-[var(--leading-body)] text-[color-mix(in_srgb,var(--white)_92%,transparent)]"
      >
        {{ introText }}
      </p>

      <template #footer>
        <TcStepper :steps="ONBOARDING_JOURNEY_STEPS" :current="4" />
      </template>
    </TcPageHero>

    <TcContentSection class="rounded-[var(--radius-xl)]">
      <template #label>
        <TcEyebrow>Documentos</TcEyebrow>
        <UploadProgressHeader
          :uploaded-mandatory="stats.uploadedMandatory"
          :total-mandatory="stats.totalMandatory"
        />
        <SecureTransmissionNotice :account-type="accountType" />
      </template>

      <div class="flex flex-col gap-[var(--space-5)]">
        <UploadErrorBanner v-if="uploadError" :message="uploadError" @dismiss="dismissUploadError" />

        <RegularizationAlert v-if="hasRegularization" />

        <DocumentGroupList
          :entity-groups="stats.entityGroups"
          :document-list="documentList"
          :doc-numbers="docNumbers"
          :active-uploading-id="activeUploadingId"
          @document-number-change="handleDocumentNumberChange"
          @file-upload="handleFileUpload"
          @remove-file="handleRemoveFile"
        />

        <MissingDocumentsNotice
          v-if="!stats.isAllMandatoryUploaded && stats.missingMandatoryDocs.length > 0"
          :missing-mandatory-docs="stats.missingMandatoryDocs"
        />

        <DocumentUploadActionsBar
          :is-all-mandatory-uploaded="stats.isAllMandatoryUploaded"
          :has-pending-regularization="stats.hasPendingRegularization"
          :has-regularization="hasRegularization || documentsMode === 'adjustment'"
          @back="emit('back')"
          @submit="emit('submitDocs', 'pending')"
        />
      </div>
    </TcContentSection>

    <!--
      Rodapé só com os atalhos de demonstração (sem atendimento nem ©), no mesmo critério da tela
      de dados complementares. O prompt pedia TcPageFooter; a decisão está em I1.
    -->
    <div
      class="flex flex-wrap items-center justify-between gap-x-[var(--space-6)] gap-y-[var(--space-2)] px-[var(--space-9)] pb-[var(--space-4)] text-[length:var(--text-xs)] text-[color:var(--text-muted)] max-sm:px-[var(--space-5)] [&_button]:inline-flex [&_button]:min-h-[var(--control-arrow)] [&_button]:cursor-pointer [&_button]:items-center [&_button]:rounded-[var(--radius-md)] [&_button]:border-0 [&_button]:bg-transparent [&_button]:px-[var(--space-3)] [&_button]:text-[length:var(--text-xs)] [&_button]:font-[number:var(--weight-semibold)] [&_button]:text-[color:var(--text-link)] [&_button]:hover:underline [&_button]:focus-visible:shadow-[var(--focus-ring)] [&_button]:focus-visible:outline-none"
    >
      <SimplesDemoToggle
        v-if="accountType === 'pj'"
        :is-simples="isSimples"
        @toggle="isSimples = !isSimples"
      />
      <AttachAllDemoButton @click="handleAttachAllDemo" />
    </div>
  </div>
</template>
