<script setup lang="ts">
import PepField from '@/components/forms/PepField.vue';
import TcAccordion from '@/components/theme/TcAccordion.vue';
import TextField from '@/components/ui/TextField.vue';
import { FIELD_VARIANT_STYLES } from '@/constants/formStyles';
import type { SetState } from '@/flows/onboarding/dados-complementares/stateSetter';
import type { PfFormData } from '@/types/dadosComplementares';
import PfAlternativeDocument from './PfAlternativeDocument.vue';

defineProps<{
  pfData: PfFormData;
  setPfData: SetState<PfFormData>;
  isOpen: boolean;
}>();

const emit = defineEmits<{ toggle: [] }>();
</script>

<template>
  <TcAccordion
    id="pf-optionals"
    title="Informações adicionais e complementares"
    :open="isOpen"
    @toggle="emit('toggle')"
  >
    <template #meta>Opcional</template>

    <div class="grid grid-cols-1 gap-[var(--space-5)] sm:grid-cols-2 sm:gap-x-[var(--space-4)]">
      <TextField
        :value="pfData.nomePai"
        :input-class-name="FIELD_VARIANT_STYLES.page.input"
        @change="setPfData({ ...pfData, nomePai: $event })"
      >
        <template #label>Nome do Pai</template>
      </TextField>

      <PepField
        :checked="pfData.pep"
        label="Sou ou possuo relação com Pessoa Politicamente Exposta (PEP)"
        @change="(checked) => setPfData({ ...pfData, pep: checked })"
      />

      <PfAlternativeDocument :pf-data="pfData" :set-pf-data="setPfData" />
    </div>
  </TcAccordion>
</template>
