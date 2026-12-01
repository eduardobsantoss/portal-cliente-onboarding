<script setup lang="ts">
import TextField from '@/components/ui/TextField.vue';
import { FIELD_VARIANT_STYLES } from '@/constants/formStyles';
import type { SetState } from '@/flows/onboarding/dados-complementares/stateSetter';
import type { PfFormData } from '@/types/dadosComplementares';

defineProps<{
  pfData: PfFormData;
  setPfData: SetState<PfFormData>;
}>();

// Antes: constantes locais de estilo. Agora reutilizam `formStyles` (Prompt 07).
const INPUT_CLASS = FIELD_VARIANT_STYLES.page.input;
</script>

<template>
  <div class="col-span-full border-t border-[color:var(--border-subtle)] pt-[var(--space-4)]">
    <span
      class="mb-[var(--space-3)] block text-[length:var(--text-sm)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
    >
      Documento de Identificação Alternativo
    </span>
    <div class="grid grid-cols-2 gap-[var(--space-3)] sm:grid-cols-4">
      <TextField
        :value="pfData.docTipo"
        :input-class-name="INPUT_CLASS"
        @change="setPfData({ ...pfData, docTipo: $event })"
      >
        <template #label>Tipo</template>
      </TextField>
      <TextField
        :value="pfData.docNumero"
        :input-class-name="INPUT_CLASS"
        @change="setPfData({ ...pfData, docNumero: $event })"
      >
        <template #label>Número</template>
      </TextField>
      <TextField
        type="date"
        :value="pfData.docDataExpedicao"
        :input-class-name="INPUT_CLASS"
        @change="setPfData({ ...pfData, docDataExpedicao: $event })"
      >
        <template #label>Expedição</template>
      </TextField>
      <TextField
        :value="pfData.docOrgao"
        :input-class-name="INPUT_CLASS"
        @change="setPfData({ ...pfData, docOrgao: $event })"
      >
        <template #label>Órgão Emissor</template>
      </TextField>
    </div>
  </div>
</template>
