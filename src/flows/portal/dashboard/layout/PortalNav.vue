<script setup lang="ts">
import { DASHBOARD_NAV_ITEMS } from '@/constants/dashboardNav';
import type { DashboardNavItem, DashboardTab } from '@/types/dashboard';

defineProps<{
  activeTab: DashboardTab;
}>();

const emit = defineEmits<{
  select: [item: DashboardNavItem];
}>();
</script>

<template>
  <nav
    aria-label="Principal"
    class="flex max-w-full items-center gap-[6px] overflow-x-auto rounded-[var(--radius-full)] border border-[color:var(--glass-border)] bg-[var(--glass-bg)] p-[6px]"
  >
    <button
      v-for="item in DASHBOARD_NAV_ITEMS"
      :key="item.id"
      type="button"
      class="inline-flex h-[var(--control-arrow)] shrink-0 cursor-pointer items-center gap-[var(--space-2)] rounded-[var(--radius-full)] border-0 px-[18px] text-[length:var(--text-xs)] font-[number:var(--weight-semibold)] transition-colors duration-[var(--duration-base)] focus-visible:outline-none focus-visible:shadow-[var(--focus-ring)] motion-reduce:transition-none"
      :class="
        item.id === activeTab
          ? 'bg-[var(--surface-card)] text-[color:var(--gci-base)]'
          : 'bg-transparent text-[color:var(--text-on-brand)] hover:bg-[var(--glass-border)]'
      "
      :aria-current="item.id === activeTab ? 'page' : undefined"
      :data-tour="`nav-${item.id}`"
      @click="emit('select', item)"
    >
      {{ item.label }}
      <template v-if="item.badge">
        <span
          class="size-[var(--space-2)] shrink-0 rounded-[var(--radius-full)] bg-[var(--accent)]"
          aria-hidden="true"
        />
        <span class="sr-only">(novo)</span>
      </template>
    </button>
  </nav>
</template>
