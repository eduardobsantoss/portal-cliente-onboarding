<script setup lang="ts">
import PepField from '@/components/forms/PepField.vue';
import TcAccordion from '@/components/theme/TcAccordion.vue';
import TextField from '@/components/ui/TextField.vue';
import { FIELD_VARIANT_STYLES } from '@/constants/formStyles';
import type { SetState } from '@/flows/onboarding/dados-complementares/stateSetter';
import type { Socio } from '@/types/socio';

defineProps<{
  form: Partial<Socio>;
  setForm: SetState<Partial<Socio>>;
  isOpen: boolean;
}>();

const emit = defineEmits<{ toggle: [] }>();
</script>

<template>
  <TcAccordion
    id="socio-optionals"
    title="Informações adicionais do sócio (Opcional)"
    :open="isOpen"
    surface="white"
    @toggle="emit('toggle')"
  >
    <div class="grid grid-cols-1 gap-[var(--space-3)] sm:grid-cols-2">
      <TextField
        :value="form.nomePai || ''"
        :input-class-name="FIELD_VARIANT_STYLES.modal.input"
        @change="setForm({ ...form, nomePai: $event })"
      >
        <template #label>Nome do Pai</template>
      </TextField>

      <PepField
        :checked="form.pep || false"
        label="Pessoa Politicamente Exposta (PEP)"
        @change="(checked) => setForm({ ...form, pep: checked })"
      />
    </div>
  </TcAccordion>
</template>
