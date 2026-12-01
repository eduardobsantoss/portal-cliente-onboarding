<script setup lang="ts">
import { computed, ref } from 'vue';
import { AlertCircle, Bell, Info } from 'lucide-vue-next';
import TcIconButton from '@/components/theme/TcIconButton.vue';
import TcMenu from '@/components/theme/TcMenu.vue';
import TcStatusChip from '@/components/theme/TcStatusChip.vue';
import TcToast from '@/components/theme/TcToast.vue';
import { PORTAL_NOTIFICATIONS } from '@/mocks/portalNotifications';
import type { PendingTask, PortalNotification } from '@/types/notification';

const emit = defineEmits<{
  selectPending: [task: PendingTask];
}>();

/** Sino de notificações com o balão de pendências e a lista de avisos. */
const isOpen = ref(false);
// Nunca é ativado no original (o balão "Você possui pendências!" fica oculto).
const showLoginToast = ref(false);
const trigger = ref<HTMLElement | null>(null);

const categories = ['Pendências', 'Notificações'];
const anchor = computed(() => trigger.value?.querySelector('button') ?? null);
const hasUnread = computed(() => PORTAL_NOTIFICATIONS.length > 0);

const handleSelect = (notification: PortalNotification) => {
  if (notification.category === 'Pendências') emit('selectPending', notification);
  isOpen.value = false;
};
</script>

<template>
  <span ref="trigger" class="relative inline-flex">
    <TcIconButton
      variant="glass"
      :size="48"
      label="Notificações"
      :icon="Bell"
      aria-haspopup="menu"
      :aria-expanded="isOpen"
      @click="isOpen = !isOpen"
    />
    <span
      v-if="hasUnread"
      class="pointer-events-none absolute top-[var(--space-2)] right-[var(--space-2)] size-[10px] rounded-[var(--radius-full)] bg-[var(--accent)] ring-2 ring-[var(--surface-brand)]"
      aria-hidden="true"
    />
  </span>

  <TcToast
    v-if="showLoginToast"
    tone="warning"
    :icon="AlertCircle"
    title="Você possui pendências!"
    @close="showLoginToast = false"
  >
    Clique no sino para visualizar.
  </TcToast>

  <TcMenu
    :open="isOpen"
    :anchor="anchor"
    label="Notificações"
    class="w-[380px]"
    @close="isOpen = false"
  >
    <div class="flex items-center justify-between gap-[var(--space-3)] px-[var(--space-4)] py-[var(--space-3)]">
      <h2
        class="m-0 text-[length:var(--text-md)] font-[number:var(--weight-bold)] text-[color:var(--text-strong)]"
      >
        Notificações
      </h2>
      <TcStatusChip tone="neutral">{{ PORTAL_NOTIFICATIONS.length }} novas</TcStatusChip>
    </div>

    <div class="max-h-[400px] overflow-y-auto">
      <section v-for="category in categories" :key="category">
        <p
          class="m-0 px-[var(--space-4)] py-[var(--space-2)] text-[length:var(--text-xs)] font-[number:var(--weight-semibold)] text-[color:var(--text-muted)]"
        >
          {{ category }}
        </p>
        <button
          v-for="notification in PORTAL_NOTIFICATIONS.filter((item) => item.category === category)"
          :key="notification.id"
          type="button"
          role="menuitem"
          tabindex="-1"
          class="flex min-h-[var(--control-arrow)] w-full cursor-pointer items-start gap-[var(--space-3)] rounded-[var(--radius-md)] border-0 bg-transparent px-[var(--space-4)] py-[var(--space-3)] text-left hover:bg-[var(--surface-soft)] focus-visible:bg-[var(--surface-soft)] focus-visible:outline-none focus-visible:shadow-[var(--focus-ring)]"
          @click="handleSelect(notification)"
        >
          <span
            class="inline-flex size-[var(--space-10)] shrink-0 items-center justify-center rounded-[var(--radius-full)] bg-[var(--surface-soft)]"
            aria-hidden="true"
          >
            <AlertCircle
              v-if="notification.category === 'Pendências'"
              class="size-[var(--space-5)] text-[color:var(--warning-dark)]"
            />
            <Info v-else class="size-[var(--space-5)] text-[color:var(--gci-base)]" />
          </span>
          <span class="flex min-w-0 flex-1 flex-col gap-[var(--space-1)]">
            <span class="flex items-baseline justify-between gap-[var(--space-3)]">
              <span
                class="text-[length:var(--text-sm)] font-[number:var(--weight-semibold)] text-[color:var(--text-strong)]"
              >
                {{ notification.title }}
              </span>
              <span class="shrink-0 text-[length:var(--text-xs)] text-[color:var(--text-muted)]">
                {{ notification.date }}
              </span>
            </span>
            <span class="text-[length:var(--text-xs)] leading-[var(--leading-body)] text-[color:var(--text-muted)]">
              {{ notification.description }}
            </span>
          </span>
        </button>
      </section>
    </div>

    <hr />
    <button
      type="button"
      role="menuitem"
      tabindex="-1"
      class="flex h-[var(--control-arrow)] w-full cursor-pointer items-center rounded-[var(--radius-md)] border-0 bg-transparent px-[var(--space-4)] text-left text-[length:var(--text-sm)] font-[number:var(--weight-semibold)] text-[color:var(--text-strong)] hover:bg-[var(--surface-soft)] focus-visible:bg-[var(--surface-soft)] focus-visible:outline-none focus-visible:shadow-[var(--focus-ring)]"
    >
      Marcar todas como lidas
    </button>
  </TcMenu>
</template>
