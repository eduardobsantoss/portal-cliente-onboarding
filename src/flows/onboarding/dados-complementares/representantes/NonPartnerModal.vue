<script setup lang="ts">
import { useId } from 'vue';
import { X } from 'lucide-vue-next';
import MaritalStatusFields from '@/components/forms/MaritalStatusFields.vue';
import PepField from '@/components/forms/PepField.vue';
import PersonFields from '@/components/forms/PersonFields.vue';
import TcActionBar from '@/components/theme/TcActionBar.vue';
import TcButton from '@/components/theme/TcButton.vue';
import TcDialog from '@/components/theme/TcDialog.vue';
import SelectField from '@/components/ui/SelectField.vue';
import TextField from '@/components/ui/TextField.vue';
import { VINCULOS_REPRESENTANTE } from '@/constants/complementaryForm';
import { FIELD_VARIANT_STYLES } from '@/constants/formStyles';
import type { NonPartnerEditor } from '@/flows/onboarding/dados-complementares/representantes/useNonPartnerEditor';
import type { NonPartnerRepresentative } from '@/types/representante';
import { applyMaritalStatusChange, pickMaritalStatus } from '@/utils/maritalStatus';

const props = defineProps<{
  editor: NonPartnerEditor;
}>();

const titleId = useId();
const INPUT_CLASS = FIELD_VARIANT_STYLES.modal.input;

// refs/funções estáveis do composable (o objeto `editor` não é recriado)
const { form, setForm, editingId, isModalOpen, closeModal, save } = props.editor;
</script>

<template>
  <TcDialog
    :open="isModalOpen"
    variant="centered"
    wide
    :labelledby="titleId"
    @close="closeModal"
  >
    <div class="flex items-start justify-between gap-[var(--space-4)]">
      <h2
        :id="titleId"
        class="m-0 text-[length:var(--text-lg)] font-[number:var(--weight-black)] leading-[var(--leading-heading)] tracking-[var(--tracking-tight)] text-[color:var(--text-strong)]"
      >
        {{
          editingId ? 'Editar Representante Não Sócio' : 'Adicionar Representante Que Não É Sócio'
        }}
      </h2>
      <button
        type="button"
        class="inline-flex size-[var(--control-arrow)] shrink-0 cursor-pointer items-center justify-center rounded-[var(--radius-full)] border-[1.5px] border-[color:var(--border-strong)] text-[color:var(--text-strong)] transition-colors duration-[var(--duration-base)] hover:bg-[var(--surface-soft)] focus-visible:outline-none focus-visible:shadow-[var(--focus-ring)] motion-reduce:transition-none"
        aria-label="Fechar"
        @click="closeModal"
      >
        <X :size="18" aria-hidden="true" />
      </button>
    </div>

    <form class="mt-[var(--space-6)] flex flex-col gap-[var(--space-6)]" @submit="save">
      <div class="flex flex-col gap-[var(--space-4)]">
        <h4
          class="m-0 text-[length:var(--text-sm)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
        >
          Dados do Administrador Não Sócio ou Procurador
        </h4>

        <div class="grid grid-cols-1 gap-[var(--space-3)] sm:grid-cols-2">
          <TextField
            wrapper-class-name="sm:col-span-2"
            required
            placeholder="Nome completo do representante"
            :value="form.nome || ''"
            :input-class-name="INPUT_CLASS"
            @change="setForm({ ...form, nome: $event })"
          >
            <template #label>Nome Completo *</template>
          </TextField>

          <TextField
            required
            placeholder="000.000.000-00"
            :value="form.cpf || ''"
            :input-class-name="INPUT_CLASS"
            @change="setForm({ ...form, cpf: $event })"
          >
            <template #label>CPF *</template>
          </TextField>

          <SelectField
            required
            :value="form.vinculo || 'Administrador não sócio'"
            :options="VINCULOS_REPRESENTANTE"
            :input-class-name="INPUT_CLASS"
            @change="
              setForm({ ...form, vinculo: $event as NonPartnerRepresentative['vinculo'] })
            "
          >
            <template #label>Tipo de Vínculo *</template>
          </SelectField>

          <TextField
            required
            placeholder="Ex: Diretor Financeiro, Procurador Legal"
            :value="form.cargo || ''"
            :input-class-name="INPUT_CLASS"
            @change="setForm({ ...form, cargo: $event })"
          >
            <template #label>Cargo / Função *</template>
          </TextField>

          <PersonFields
            variant="modal"
            :values="{ dataNascimento: form.dataNascimento || '' }"
            :fields="['dataNascimento']"
            @field-change="(field, value) => setForm({ ...form, [field]: value })"
          />

          <TextField
            type="email"
            required
            placeholder="representante@email.com"
            :value="form.email || ''"
            :input-class-name="INPUT_CLASS"
            @change="setForm({ ...form, email: $event })"
          >
            <template #label>E-mail *</template>
          </TextField>

          <TextField
            required
            placeholder="(00) 00000-0000"
            :value="form.telefone || ''"
            :input-class-name="INPUT_CLASS"
            @change="setForm({ ...form, telefone: $event })"
          >
            <template #label>Celular / Telefone *</template>
          </TextField>

          <MaritalStatusFields
            variant="modal"
            :values="pickMaritalStatus(form)"
            @estado-civil-change="
              (estadoCivil) => setForm((prev) => applyMaritalStatusChange(prev, estadoCivil))
            "
            @field-change="(field, value) => setForm({ ...form, [field]: value })"
          />

          <PepField
            :checked="form.pep || false"
            label="Pessoa Politicamente Exposta (PEP)"
            @change="(checked) => setForm({ ...form, pep: checked })"
          />
        </div>
      </div>

      <TcActionBar>
        <template #secondary>
          <TcButton type="button" variant="secondary" @click="closeModal">Cancelar</TcButton>
        </template>
        <template #primary>
          <TcButton type="submit" variant="primary" arrow>
            {{ editingId ? 'Atualizar Representante' : 'Salvar Representante' }}
          </TcButton>
        </template>
      </TcActionBar>
    </form>
  </TcDialog>
</template>
