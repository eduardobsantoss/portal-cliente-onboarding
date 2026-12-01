<script setup lang="ts">
import { computed, ref } from 'vue';
import { Compass, LogOut } from 'lucide-vue-next';
import TcIconButton from '@/components/theme/TcIconButton.vue';
import TcMenu from '@/components/theme/TcMenu.vue';
import TcMenuItem from '@/components/theme/TcMenuItem.vue';
import { COPY_FEEDBACK_MS } from '@/constants/dashboardTimings';
import { PORTAL_ACCOUNT_CLIPBOARD_TEXT, PORTAL_USER } from '@/mocks/portalAccount';
import AccountDetailsCard from './AccountDetailsCard.vue';
import GroupSwitcher from './GroupSwitcher.vue';

defineProps<{
  selectedGroup: string;
}>();

const emit = defineEmits<{
  groupChange: [group: string];
  startTour: [];
  logout: [];
}>();

/** Menu do usuário: identidade, dados da conta, troca de grupo e saída. */
const isOpen = ref(false);
const copiedAccountInfo = ref(false);
const trigger = ref<HTMLElement | null>(null);
const anchor = computed(() => trigger.value?.querySelector('button') ?? null);

const handleCopyAccountInfo = () => {
  navigator.clipboard.writeText(PORTAL_ACCOUNT_CLIPBOARD_TEXT);
  copiedAccountInfo.value = true;
  setTimeout(() => (copiedAccountInfo.value = false), COPY_FEEDBACK_MS);
};

const handleStartTour = () => {
  isOpen.value = false;
  emit('startTour');
};

const handleSelectGroup = (group: string) => {
  emit('groupChange', group);
  isOpen.value = false;
};
</script>

<template>
  <span ref="trigger" class="inline-flex">
    <TcIconButton
      variant="solid"
      :size="48"
      :label="`Conta de ${PORTAL_USER.name}: perfil e dados da Conta Digital`"
      aria-haspopup="menu"
      :aria-expanded="isOpen"
      @click="isOpen = !isOpen"
    >
      <span class="text-[length:var(--text-sm)] font-[number:var(--weight-bold)]">
        {{ PORTAL_USER.initials }}
      </span>
    </TcIconButton>
  </span>

  <TcMenu :open="isOpen" :anchor="anchor" label="Conta" class="w-[340px]" @close="isOpen = false">
    <div class="flex items-center gap-[var(--space-3)] px-[var(--space-4)] py-[var(--space-3)]">
      <span
        class="inline-flex size-[var(--control-nav)] shrink-0 items-center justify-center rounded-[var(--radius-full)] bg-[var(--surface-brand)] text-[length:var(--text-sm)] font-[number:var(--weight-bold)] text-[color:var(--text-on-brand)]"
        aria-hidden="true"
      >
        {{ PORTAL_USER.initials }}
      </span>
      <span class="min-w-0">
        <span
          class="block truncate text-[length:var(--text-base)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
        >
          {{ PORTAL_USER.name }}
        </span>
        <span class="block truncate text-[length:var(--text-xs)] text-[color:var(--text-muted)]">
          {{ PORTAL_USER.email }}
        </span>
      </span>
    </div>

    <div class="px-[var(--space-2)] py-[var(--space-2)]">
      <AccountDetailsCard
        :copied-account-info="copiedAccountInfo"
        :handle-copy-account-info="handleCopyAccountInfo"
      />
    </div>

    <hr />
    <GroupSwitcher :selected-group="selectedGroup" @select-group="handleSelectGroup" />
    <hr />
    <TcMenuItem :icon="Compass" @click="handleStartTour">Refazer tutorial</TcMenuItem>
    <TcMenuItem :icon="LogOut" @click="emit('logout')">Sair da conta</TcMenuItem>
  </TcMenu>
</template>
