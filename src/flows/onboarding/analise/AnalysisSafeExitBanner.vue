<script setup lang="ts">
import { ShieldCheck } from 'lucide-vue-next';
import TcNotice from '@/components/theme/TcNotice.vue';
</script>

<template>
  <TcNotice tone="info" :icon="ShieldCheck" title="Você pode fechar esta aba com total tranquilidade">
    Seu progresso está salvo. Quando a análise for concluída, você poderá retornar ao portal com suas credenciais.
  </TcNotice>
</template>
