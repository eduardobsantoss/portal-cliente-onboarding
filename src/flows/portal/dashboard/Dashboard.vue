<script setup lang="ts">
import { computed, onMounted, reactive } from 'vue';
import TcButton from '@/components/theme/TcButton.vue';
import TcDisplayHeading from '@/components/theme/TcDisplayHeading.vue';
import TcEyebrow from '@/components/theme/TcEyebrow.vue';
import TcPageFooter from '@/components/theme/TcPageFooter.vue';
import TcPageHero from '@/components/theme/TcPageHero.vue';
import { DASHBOARD_NAV_ITEMS } from '@/constants/dashboardNav';
import { getDashboardHeading } from '@/utils/dashboardHeading';
import { publicAsset } from '@/utils/publicAsset';
import DashboardModals from './DashboardModals.vue';
import DashboardNotices from './DashboardNotices.vue';
import DashboardTabContent from './DashboardTabContent.vue';
import { useCanhotoUpload } from './hooks/useCanhotoUpload';
import { useCarteira } from './hooks/useCarteira';
import { useDashboardNavigation } from './hooks/useDashboardNavigation';
import { useDashboardOverlays } from './hooks/useDashboardOverlays';
import { useGroupSwitch } from './hooks/useGroupSwitch';
import { useLinkSelection } from './hooks/useLinkSelection';
import { useOperations } from './hooks/useOperations';
import { useResolveScreen } from './hooks/useResolveScreen';
import { useSacadoContacts } from './hooks/useSacadoContacts';
import ProductTour from '../tour/ProductTour.vue';
import { useProductTour } from '../tour/useProductTour';
import NotificationsMenu from './layout/NotificationsMenu.vue';
import PendingBlockToast from './toasts/PendingBlockToast.vue';
import PortalNav from './layout/PortalNav.vue';
import UserMenu from './layout/UserMenu.vue';

/** Portal do Cliente: orquestra navegação, estado das áreas e a composição de layout, abas e modais. */
const props = defineProps<{
  /** Primeiro acesso: oferece o tour guiado ao abrir o portal. */
  offerTour?: boolean;
}>();

const emit = defineEmits<{
  logout: [];
  tourSeen: [];
}>();

// Cada composable devolve refs; `reactive(...)` as desembrulha para repassar o estado aos filhos
// (mesmo formato de objetos de estado do original em React).
// A navegação precisa abrir a solicitação de operação, que por sua vez depende de `nav.setActiveTab`;
// por isso o callback só acessa `ops` quando é chamado (depois da inicialização).
const nav = reactive(
  useDashboardNavigation({
    openOperationRequest: (serviceName = '') => {
      ops.selectedService = serviceName;
      ops.showOperationRequest = true;
    },
  }),
);
const group = reactive(useGroupSwitch());
const ops = reactive(useOperations({ selectedGroup: () => group.selectedGroup, setActiveTab: nav.setActiveTab }));
const carteiraRefs = useCarteira();
const carteira = reactive(carteiraRefs);
const overlays = reactive(useDashboardOverlays());
const sacadoRefs = useSacadoContacts();
const sacado = reactive(sacadoRefs);
const resolveScreenRefs = useResolveScreen({
  titulosList: carteiraRefs.titulosList,
  hasPendingConfirmations: carteiraRefs.hasPendingConfirmations,
});
const resolveScreen = reactive(resolveScreenRefs);
const resolution = {
  resolutionTitulo: resolveScreenRefs.resolutionTitulo,
  titulosList: carteiraRefs.titulosList,
};
const canhoto = reactive(useCanhotoUpload(resolution));
const link = reactive(
  useLinkSelection({
    ...resolution,
    hasPendingConfirmations: carteiraRefs.hasPendingConfirmations,
    sacadoContacts: sacadoRefs.sacadoContacts,
  }),
);

// Tour do primeiro acesso: o convite aparece uma vez; "Refazer tutorial" (menu do perfil) o reinicia.
const tour = reactive(useProductTour({ onSeen: () => emit('tourSeen') }));
onMounted(() => {
  if (props.offerTour) tour.offer();
});

const goToCarteira = () => {
  nav.setActiveTab('carteira');
  overlays.activePendingToastSource = null;
};

const isHome = computed(() => nav.activeTab === 'home');
const photoSrc = computed(() =>
  publicAsset(
    isHome.value
      ? 'assets/refactor/homem-tablet-campo-espelhada.jpg'
      : 'assets/refactor/campo-soja.jpeg',
  ),
);
const photoPosition = computed(() => (isHome.value ? 'right 25%' : 'center 55%'));
const heading = computed(() => getDashboardHeading(nav.activeTab, group.selectedGroup));
const tabLabel = computed(
  () => DASHBOARD_NAV_ITEMS.find((item) => item.id === nav.activeTab)?.label ?? '',
);

// A pílula do topo substitui a sidebar. O tour ainda emite `sidebar` nos passos do menu;
// aqui só traz o alvo para dentro da área rolável, senão a medição não o encontra.
const onTourSidebarRequest = () => {
  const target = tour.currentStep?.target;
  if (!target) return;
  document
    .querySelector<HTMLElement>(`[data-tour="${target}"]`)
    ?.scrollIntoView({ block: 'nearest', inline: 'nearest' });
};
</script>

<template>
  <div class="theme-client flex min-h-[100dvh] min-w-0 flex-col gap-[var(--space-5)] p-[var(--page-gutter)]">
    <!-- Véu horizontal: padrão do TcPageHero (`--scrim-photo`). Home fica em 800px; as outras abas, compactas. -->
    <TcPageHero
      :variant="isHome ? 'full' : 'compact'"
      :src="photoSrc"
      :position="photoPosition"
      :min-height="isHome ? '800px' : undefined"
    >
      <template #header-nav>
        <PortalNav :active-tab="nav.activeTab" @select="nav.handleSelectNavItem" />
      </template>

      <template #header-actions>
        <div class="flex items-center gap-[var(--space-3)]" data-tour="header-actions">
          <NotificationsMenu @select-pending="overlays.selectedPendingTask = $event" />
          <UserMenu
            :selected-group="group.selectedGroup"
            @group-change="group.handleGroupChange"
            @start-tour="tour.start()"
            @logout="emit('logout')"
          />
        </div>
      </template>

      <template v-if="!isHome">
        <TcEyebrow tone="onDark">{{ tabLabel }}</TcEyebrow>
        <TcDisplayHeading as="h1" size="4xl" tone="onDark" class="mt-[var(--space-4)]">
          {{ heading.title }}
        </TcDisplayHeading>
        <p
          class="m-0 mt-[var(--space-4)] max-w-[48ch] text-[length:var(--text-md)] leading-[var(--leading-body)] text-[color-mix(in_srgb,var(--white)_92%,transparent)]"
        >
          {{ heading.subtitle }}
        </p>
        <div v-if="nav.activeTab === 'operacoes'" class="relative mt-[var(--space-6)]">
          <TcButton type="button" variant="inverse" arrow @click="nav.onAnticipateClick">
            Fazer antecipação
          </TcButton>
          <PendingBlockToast
            v-if="overlays.activePendingToastSource === 'header'"
            source="header"
            @close="overlays.activePendingToastSource = null"
            @go-to-carteira="goToCarteira"
          />
        </div>
      </template>
    </TcPageHero>

    <DashboardNotices
      :nav="nav"
      :resolve-screen="resolveScreen"
      :canhoto="canhoto"
      :link="link"
      :titulos-list="carteira.titulosList"
    />

    <DashboardTabContent
      :nav="nav"
      :ops="ops"
      :carteira="carteira"
      :overlays="overlays"
      :resolve-screen="resolveScreen"
      @go-to-carteira="goToCarteira"
    />

    <TcPageFooter />

    <ProductTour
      :phase="tour.phase"
      :step="tour.currentStep"
      :step-index="tour.stepIndex"
      :total-steps="tour.totalSteps"
      :is-first-step="tour.isFirstStep"
      :is-last-step="tour.isLastStep"
      @start="tour.start()"
      @skip="tour.close()"
      @next="tour.next()"
      @previous="tour.previous()"
      @sidebar="onTourSidebarRequest"
    />

    <DashboardModals
      :ops="ops"
      :group="group"
      :carteira="carteira"
      :overlays="overlays"
      :sacado="sacado"
      :canhoto="canhoto"
      :link="link"
      :resolution-titulo="resolveScreen.resolutionTitulo"
    />
  </div>
</template>
