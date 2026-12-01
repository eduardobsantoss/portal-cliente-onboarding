<script setup lang="ts">
import { AlertTriangle } from 'lucide-vue-next';
import TcNotice from '@/components/theme/TcNotice.vue';
</script>

<template>
  <TcNotice tone="warning" :icon="AlertTriangle" title="Regularização necessária na documentação">
    Identificamos que alguns arquivos anexados necessitam de substituição para validação cadastral. Por favor, anexe novas versões nítidas e reenvie para aprovação.
  </TcNotice>
</template>
