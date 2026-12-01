<script setup lang="ts">
import { AlertCircle, Plus } from 'lucide-vue-next';
import TcActionBar from '@/components/theme/TcActionBar.vue';
import TcButton from '@/components/theme/TcButton.vue';
import TcNotice from '@/components/theme/TcNotice.vue';
import StepBackButton from '@/flows/onboarding/dados-complementares/empresa/StepBackButton.vue';
import NonPartnerSection from '@/flows/onboarding/dados-complementares/representantes/NonPartnerSection.vue';
import type { NonPartnerEditor } from '@/flows/onboarding/dados-complementares/representantes/useNonPartnerEditor';
import SocioCard from '@/flows/onboarding/dados-complementares/socios/SocioCard.vue';
import type { SociosEditor } from '@/flows/onboarding/dados-complementares/socios/useSociosEditor';
import SubmitDocumentsButton from '@/flows/onboarding/dados-complementares/SubmitDocumentsButton.vue';

const props = defineProps<{
  sociosEditor: SociosEditor;
  nonPartnerEditor: NonPartnerEditor;
  validationErrorNotice: string | null;
}>();

const emit = defineEmits<{ back: []; submit: [] }>();

// refs estáveis do composable (o objeto `sociosEditor` não é recriado)
const { socios, openAdd, toggleRepresentante, openEdit, remove } = props.sociosEditor;

/** PASSO 3: SÓCIOS */
</script>

<template>
  <div class="flex flex-col gap-[var(--space-6)]">
    <div class="flex flex-col justify-between gap-[var(--space-4)] sm:flex-row sm:items-center">
      <div class="flex min-w-0 flex-col gap-[var(--space-1)]">
        <h3
          class="m-0 text-[length:var(--space-5)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
        >
          Sócios e Administradores Cadastrados
        </h3>
        <p class="m-0 text-[length:var(--text-sm)] text-[color:var(--text-muted)]">
          Mantenha as informações conforme o Contrato Social da empresa.
        </p>
      </div>
      <TcButton type="button" variant="secondary" @click="openAdd">
        <span class="inline-flex items-center gap-[var(--space-2)]">
          <Plus class="size-[var(--space-4)]" aria-hidden="true" />
          Adicionar Outro Sócio
        </span>
      </TcButton>
    </div>

    <TcNotice v-if="validationErrorNotice" tone="danger" :icon="AlertCircle">
      {{ validationErrorNotice }}
    </TcNotice>

    <div class="flex flex-col gap-[var(--space-3)]">
      <SocioCard
        v-for="(socio, idx) in socios"
        :key="socio.id"
        :socio="socio"
        :index="idx"
        :on-delete="socios.length > 1 ? remove : undefined"
        @toggle-representante="toggleRepresentante"
        @edit="openEdit"
      />
    </div>

    <NonPartnerSection :editor="nonPartnerEditor" />

    <TcActionBar>
      <template #secondary>
        <StepBackButton label="Voltar para Endereço" @click="emit('back')" />
      </template>
      <template #primary>
        <SubmitDocumentsButton type="button" @click="emit('submit')" />
      </template>
    </TcActionBar>
  </div>
</template>
