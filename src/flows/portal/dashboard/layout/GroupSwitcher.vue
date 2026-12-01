<script setup lang="ts">
import { Building2 } from 'lucide-vue-next';
import TcMenuItem from '@/components/theme/TcMenuItem.vue';
import { CORPORATE_GROUPS } from '@/mocks/economicGroups';

/** Lista de grupos econômicos para troca de grupo. */
defineProps<{
  selectedGroup: string;
}>();

const emit = defineEmits<{
  selectGroup: [group: string];
}>();
</script>

<template>
  <div>
    <p
      class="m-0 px-[var(--space-4)] py-[var(--space-2)] text-[length:var(--text-xs)] font-[number:var(--weight-semibold)] text-[color:var(--text-muted)]"
    >
      Grupo Selecionado
    </p>
    <TcMenuItem
      v-for="group in CORPORATE_GROUPS"
      :key="group"
      role="menuitemradio"
      :checked="selectedGroup === group"
      :icon="Building2"
      @click="emit('selectGroup', group)"
    >
      {{ group }}
    </TcMenuItem>
  </div>
</template>
