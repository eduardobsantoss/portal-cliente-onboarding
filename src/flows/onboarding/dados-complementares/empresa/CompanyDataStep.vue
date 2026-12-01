<script setup lang="ts">
import TcActionBar from '@/components/theme/TcActionBar.vue';
import TcFormSection from '@/components/theme/TcFormSection.vue';
import SelectField from '@/components/ui/SelectField.vue';
import TextField from '@/components/ui/TextField.vue';
import { EMPRESA_TIPOS } from '@/constants/complementaryForm';
import { FIELD_VARIANT_STYLES } from '@/constants/formStyles';
import DocumentLookupMessage from '@/flows/onboarding/dados-complementares/DocumentLookupMessage.vue';
import CompanyCnaeField from '@/flows/onboarding/dados-complementares/empresa/CompanyCnaeField.vue';
import StepNextButton from '@/flows/onboarding/dados-complementares/empresa/StepNextButton.vue';
import type { SetState } from '@/flows/onboarding/dados-complementares/stateSetter';
import { MOCK_FATURAMENTO_ANUAL } from '@/mocks/complementaryPending';
import type {
  DocumentLookupStatus,
  PjCompanyFormData,
  PjLockedField,
} from '@/types/dadosComplementares';

const props = defineProps<{
  company: PjCompanyFormData;
  setCompany: SetState<PjCompanyFormData>;
  hasDataErrors: boolean;
  lockedFields: readonly PjLockedField[];
  lookupStatus: DocumentLookupStatus;
  lookupError: string | null;
}>();

const emit = defineEmits<{ next: []; cnpjChange: [value: string] }>();

const INPUT_CLASS = FIELD_VARIANT_STYLES.page.input;
const READ_ONLY_INPUT_CLASS = FIELD_VARIANT_STYLES.page.readOnlyInput;

const isLocked = (field: PjLockedField) => props.lockedFields.includes(field);
const inputClassOf = (field: PjLockedField) => (isLocked(field) ? READ_ONLY_INPUT_CLASS : INPUT_CLASS);
</script>

<template>
  <form class="flex flex-col gap-[var(--space-6)]" @submit.prevent="lookupStatus === 'success' && emit('next')">
    <TcFormSection title="Documento e identificação">
      <!-- O documento vem primeiro: a partir dele a Receita Federal preenche os demais dados -->
      <TextField
        wrapper-class-name="col-span-full"
        required
        :max-length="18"
        placeholder="00.000.000/0000-00"
        :value="company.cnpj"
        :input-class-name="INPUT_CLASS"
        @change="emit('cnpjChange', $event)"
      >
        <template #label>CNPJ da Empresa *</template>
        <template #footer>
          <DocumentLookupMessage
            :status="lookupStatus"
            :error-message="lookupError"
            loading-message="Consultando a base..."
            success-message="Dados da empresa carregados. Complete apenas os campos em branco."
          />
        </template>
      </TextField>

      <template v-if="lookupStatus === 'success'">
        <TextField
          wrapper-class-name="col-span-full"
          required
          :read-only="isLocked('razaoSocial')"
          :value="company.razaoSocial"
          :input-class-name="inputClassOf('razaoSocial')"
          @change="setCompany({ ...company, razaoSocial: $event })"
        >
          <template #label>Razão Social / Nome Empresarial *</template>
        </TextField>

        <TextField
          type="date"
          required
          :read-only="isLocked('dataAbertura')"
          :value="company.dataAbertura"
          :input-class-name="inputClassOf('dataAbertura')"
          @change="setCompany({ ...company, dataAbertura: $event })"
        >
          <template #label>Data de Abertura da Empresa *</template>
        </TextField>

        <TextField
          required
          placeholder="Ex: 500.000,00"
          :read-only="isLocked('capitalSocial')"
          :value="company.capitalSocial"
          :input-class-name="inputClassOf('capitalSocial')"
          @change="setCompany({ ...company, capitalSocial: $event })"
        >
          <template #label>Capital Social (R$) *</template>
        </TextField>

        <TextField
          required
          placeholder="Ex: 5.000.000,00"
          :value="company.faturamentoAnual"
          :input-class-name="INPUT_CLASS"
          @change="setCompany({ ...company, faturamentoAnual: $event })"
        >
          <template #label>Faturamento Anual Estimado (R$) *</template>
          <!-- Atalho discreto de demonstração -->
          <template #footer>
            <button
              type="button"
              class="mt-[var(--space-1)] cursor-pointer border-0 bg-transparent p-0 text-[length:var(--text-xs)] font-[number:var(--weight-semibold)] text-[color:var(--text-link)] hover:underline focus-visible:outline-none focus-visible:shadow-[var(--focus-ring)]"
              @click="setCompany({ ...company, faturamentoAnual: MOCK_FATURAMENTO_ANUAL })"
            >
              Preencher com dado de exemplo
            </button>
          </template>
        </TextField>

        <TextField
          v-if="isLocked('tipoEmpresa')"
          wrapper-class-name="col-span-full"
          read-only
          :value="company.tipoEmpresa"
          :input-class-name="READ_ONLY_INPUT_CLASS"
        >
          <template #label>Tipo de Empresa (Natureza Jurídica) *</template>
        </TextField>
        <SelectField
          v-else
          wrapper-class-name="col-span-full"
          required
          :value="company.tipoEmpresa"
          :options="['', ...EMPRESA_TIPOS]"
          :input-class-name="INPUT_CLASS"
          @change="setCompany({ ...company, tipoEmpresa: $event })"
        >
          <template #label>Tipo de Empresa (Natureza Jurídica) *</template>
        </SelectField>

        <CompanyCnaeField
          class="col-span-full"
          :value="company.cnae"
          :has-data-errors="hasDataErrors"
          :read-only="isLocked('cnae')"
          @change="setCompany({ ...company, cnae: $event })"
        />
      </template>
    </TcFormSection>

    <TcActionBar>
      <template #primary>
        <StepNextButton label="Avançar para Endereço" :disabled="lookupStatus !== 'success'" />
      </template>
    </TcActionBar>
  </form>
</template>
