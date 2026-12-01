<script setup lang="ts">
import { useId } from 'vue';
import { X } from 'lucide-vue-next';
import AddressFields from '@/components/forms/AddressFields.vue';
import TcActionBar from '@/components/theme/TcActionBar.vue';
import TcButton from '@/components/theme/TcButton.vue';
import TcCheckbox from '@/components/theme/TcCheckbox.vue';
import TcDialog from '@/components/theme/TcDialog.vue';
import SocioContactFields from '@/flows/onboarding/dados-complementares/socios/SocioContactFields.vue';
import SocioOptionalSection from '@/flows/onboarding/dados-complementares/socios/SocioOptionalSection.vue';
import type { SociosEditor } from '@/flows/onboarding/dados-complementares/socios/useSociosEditor';
import { buildMockSocioPendingFields } from '@/mocks/complementaryPending';
import { pickSocioAddress } from '@/utils/socio';

const props = defineProps<{
  editor: SociosEditor;
}>();

const titleId = useId();

// refs/funções estáveis do composable (o objeto `editor` não é recriado)
const {
  form,
  setForm,
  editingId,
  isModalOpen,
  showOptionals,
  toggleOptionals,
  closeModal,
  save,
} = props.editor;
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
        {{ editingId ? 'Editar Sócio' : 'Adicionar Sócio / Administrador' }}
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
      <!-- Obrigatórios Sócio -->
      <div class="flex flex-col gap-[var(--space-4)]">
        <div class="flex flex-col gap-[var(--space-3)] sm:flex-row sm:items-center sm:justify-between">
          <h4
            class="m-0 text-[length:var(--text-sm)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
          >
            Dados Pessoais e de Contato (Obrigatórios)
          </h4>
          <TcCheckbox
            :id="`${titleId}-rep`"
            :model-value="Boolean(form.isRepresentanteLegal)"
            @update:model-value="(checked) => setForm({ ...form, isRepresentanteLegal: checked })"
          >
            Representante legal
          </TcCheckbox>
        </div>

        <div class="grid grid-cols-1 gap-[var(--space-3)] sm:grid-cols-2">
          <SocioContactFields :form="form" :set-form="setForm" />
        </div>
      </div>

      <!-- Endereço do Sócio -->
      <div class="flex flex-col gap-[var(--space-4)] border-t border-[color:var(--border-subtle)] pt-[var(--space-6)]">
        <h4
          class="m-0 text-[length:var(--text-sm)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
        >
          Endereço do Sócio (Obrigatório)
        </h4>

        <AddressFields
          variant="modal"
          :values="pickSocioAddress(form)"
          logradouro-label="Logradouro *"
          uf-label="UF *"
          @field-change="(field, value) => setForm({ ...form, [field]: value })"
        />
      </div>

      <!-- Opcionais Sócio -->
      <div class="border-t border-[color:var(--border-subtle)] pt-[var(--space-6)]">
        <SocioOptionalSection
          :form="form"
          :set-form="setForm"
          :is-open="showOptionals"
          @toggle="toggleOptionals"
        />
      </div>

      <TcActionBar>
        <template #secondary>
          <div class="flex flex-wrap items-center gap-[var(--space-3)]">
            <TcButton type="button" variant="secondary" @click="closeModal">Cancelar</TcButton>
            <!-- Atalho discreto de demonstração: preenche só os campos que ainda estão vazios -->
            <button
              type="button"
              class="cursor-pointer rounded-[var(--radius-sm)] border-0 bg-transparent px-[var(--space-2)] py-[var(--space-1)] text-[length:var(--text-xs)] font-[number:var(--weight-semibold)] text-[color:var(--text-link)] hover:underline focus-visible:outline-none focus-visible:shadow-[var(--focus-ring)]"
              @click="setForm({ ...form, ...buildMockSocioPendingFields(form) })"
            >
              Preencher pendências com dados de exemplo
            </button>
          </div>
        </template>
        <template #primary>
          <TcButton type="submit" variant="primary" arrow>
            {{ editingId ? 'Atualizar Sócio' : 'Salvar Sócio' }}
          </TcButton>
        </template>
      </TcActionBar>
    </form>
  </TcDialog>
</template>
