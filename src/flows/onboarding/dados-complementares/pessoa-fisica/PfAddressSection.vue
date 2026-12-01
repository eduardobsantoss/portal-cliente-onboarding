<script setup lang="ts">
import AddressFields from '@/components/forms/AddressFields.vue';
import CorrespondenceAddressSection from '@/components/forms/CorrespondenceAddressSection.vue';
import TcFormSection from '@/components/theme/TcFormSection.vue';
import type { SetState } from '@/flows/onboarding/dados-complementares/stateSetter';
import type { PfFormData } from '@/types/dadosComplementares';
import { pickCorrespondenceAddress, toCorrespondenceKey } from '@/utils/address';

defineProps<{
  pfData: PfFormData;
  setPfData: SetState<PfFormData>;
}>();

const COMPLEMENTO_PLACEHOLDER = 'Apto, Sala, Bloco';
</script>

<template>
  <div class="flex flex-col gap-[var(--space-6)]">
    <TcFormSection title="2. Endereço Residencial (Obrigatório)">
      <div class="col-span-full">
        <AddressFields
          :values="pfData"
          :complemento-placeholder="COMPLEMENTO_PLACEHOLDER"
          @field-change="(field, value) => setPfData({ ...pfData, [field]: value })"
        />
      </div>
    </TcFormSection>

    <TcFormSection title="Endereço de correspondência">
      <div class="col-span-full">
        <CorrespondenceAddressSection
          :same-as-main="pfData.correspondenciaMesmo"
          title="Endereço de Correspondência *"
          :address="pickCorrespondenceAddress(pfData)"
          logradouro-label="Logradouro / Rua *"
          :complemento-placeholder="COMPLEMENTO_PLACEHOLDER"
          @same-as-main-change="(checked) => setPfData({ ...pfData, correspondenciaMesmo: checked })"
          @field-change="
            (field, value) => setPfData({ ...pfData, [toCorrespondenceKey(field)]: value })
          "
        />
      </div>
    </TcFormSection>
  </div>
</template>
