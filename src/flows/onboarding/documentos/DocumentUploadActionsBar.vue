<script setup lang="ts">
import { computed } from 'vue';
import TcActionBar from '@/components/theme/TcActionBar.vue';
import TcButton from '@/components/theme/TcButton.vue';

const props = defineProps<{
  isAllMandatoryUploaded: boolean;
  hasPendingRegularization: boolean;
  hasRegularization: boolean;
}>();

const emit = defineEmits<{
  back: [];
  submit: [];
}>();

const blocked = computed(() => !props.isAllMandatoryUploaded || props.hasPendingRegularization);

const submitLabel = computed(() =>
  props.hasRegularization ? 'Reenviar documentos e avançar' : 'Avançar para assinatura',
);

const onSubmit = () => {
  if (!blocked.value) emit('submit');
};
</script>

<template>
  <TcActionBar>
    <template #secondary>
      <TcButton type="button" variant="secondary" @click="emit('back')">
        Voltar aos dados complementares
      </TcButton>
    </template>
    <template #primary>
      <TcButton
        type="button"
        variant="primary"
        arrow
        :aria-disabled="blocked ? 'true' : undefined"
        :class="blocked ? 'opacity-50' : ''"
        @click="onSubmit"
      >
        {{ submitLabel }}
      </TcButton>
    </template>
  </TcActionBar>
</template>
