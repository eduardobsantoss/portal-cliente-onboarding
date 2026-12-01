<script setup lang="ts">
import { AlertCircle, X } from 'lucide-vue-next';
import TcIconButton from '@/components/theme/TcIconButton.vue';
import TcNotice from '@/components/theme/TcNotice.vue';

defineProps<{
  message: string;
}>();

const emit = defineEmits<{ dismiss: [] }>();
</script>

<template>
  <TcNotice tone="danger" :icon="AlertCircle">
    {{ message }}
    <template #action>
      <TcIconButton label="Fechar aviso" :icon="X" variant="outline" :size="40" @click="emit('dismiss')" />
    </template>
  </TcNotice>
</template>
