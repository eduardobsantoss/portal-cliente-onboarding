<script setup lang="ts">
import { AlertCircle } from 'lucide-vue-next';
import TextField from '@/components/ui/TextField.vue';
import { FIELD_VARIANT_STYLES, getRendaInputClass } from '@/constants/formStyles';

defineProps<{
  value: string;
  hasDataErrors: boolean;
  /** travado quando o CNAE veio da consulta de CNPJ */
  readOnly?: boolean;
}>();

const emit = defineEmits<{ change: [value: string] }>();

/*
 * Antes as classes vinham de constantes locais. Agora usam `formStyles` (Prompt 07),
 * e o aviso de divergência vira texto `--warning-dark` (sem âmbar legado).
 */
</script>

<template>
  <div>
    <TextField
      required
      placeholder="Ex: 01.15-6/00 - Cultivo de soja"
      :read-only="readOnly"
      :value="value"
      :input-class-name="
        readOnly
          ? FIELD_VARIANT_STYLES.page.readOnlyInput
          : getRendaInputClass('page', hasDataErrors)
      "
      @change="emit('change', $event)"
    >
      <template #label>
        <span class="inline-flex flex-wrap items-center gap-[var(--space-2)]">
          CNAE Principal *
          <span
            v-if="hasDataErrors && !readOnly"
            class="inline-flex items-center gap-[var(--space-1)] text-[length:var(--text-xs)] font-[number:var(--weight-semibold)] text-[color:var(--warning-dark)]"
          >
            <AlertCircle class="size-[14px] shrink-0" aria-hidden="true" />
            Divergência cadastral
          </span>
        </span>
      </template>
      <template v-if="hasDataErrors && !readOnly" #footer>
        <p class="m-0 mt-[var(--space-1)] text-[length:var(--text-xs)] text-[color:var(--warning-dark)]">
          Por favor, confirme se o CNAE informado coincide com a atividade principal da sua empresa.
        </p>
      </template>
    </TextField>
  </div>
</template>
