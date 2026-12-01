<script setup lang="ts">
import { Lock } from 'lucide-vue-next';
import FormField from '@/components/ui/FormField.vue';

withDefaults(
  defineProps<{
    value: string;
    inputClassName: string;
    type?: 'text' | 'date' | 'email';
    required?: boolean;
    readOnly?: boolean;
    placeholder?: string;
    maxLength?: number;
    wrapperClassName?: string;
    labelClassName?: string;
  }>(),
  { type: 'text' },
);

const emit = defineEmits<{ change: [value: string] }>();

/*
 * Slots: label (rótulo) e footer (conteúdo extra abaixo do input).
 * Dentro do theme-client, campos `readOnly` mostram um cadeado ao lado do rótulo
 * (guidelines §7.3 — preenchido pela Receita Federal).
 */
</script>

<template>
  <FormField :wrapper-class-name="wrapperClassName" :label-class-name="labelClassName">
    <template #label>
      <span class="inline-flex items-center gap-[var(--space-2)]">
        <slot name="label" />
        <Lock
          v-if="readOnly"
          class="hidden size-[14px] shrink-0 text-[color:var(--text-muted)] tc:inline"
          aria-label="Preenchido automaticamente"
        />
      </span>
    </template>
    <input
      :type="type"
      :maxlength="maxLength"
      :required="required"
      :readonly="readOnly"
      :placeholder="placeholder"
      :value="value"
      :class="inputClassName"
      @input="emit('change', ($event.target as HTMLInputElement).value)"
    />
    <slot name="footer" />
  </FormField>
</template>
