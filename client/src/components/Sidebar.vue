<template>
  <aside class="sidebar" :class="{ collapsed: isCollapsed && !isMobile, open: isMobileOpen }">
    <div class="sidebar-brand">
      <div class="brand-text">
        <h1>{{ t('nav.companyName') }}</h1>
        <span class="subtitle" v-show="!isCollapsed || isMobile">{{ t('nav.subtitle') }}</span>
      </div>
      <button
        v-show="!isMobile"
        class="collapse-toggle"
        type="button"
        :title="isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        @click="toggleCollapse"
      >
        <svg
          width="18"
          height="18"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          :class="{ flipped: isCollapsed }"
        >
          <polyline points="15 18 9 12 15 6"></polyline>
        </svg>
      </button>
    </div>

    <nav class="sidebar-nav">
      <div v-for="section in sections" :key="section.label" class="nav-section">
        <div class="nav-section-label" v-show="!isCollapsed || isMobile">{{ section.label }}</div>
        <router-link
          v-for="link in section.links"
          :key="link.to"
          :to="link.to"
          class="nav-link"
          :class="{ active: $route.path === link.to }"
          :title="isCollapsed ? link.label : null"
          @click="handleLinkClick"
        >
          <span class="nav-icon" v-html="link.icon"></span>
          <span class="nav-label" v-show="!isCollapsed || isMobile">{{ link.label }}</span>
        </router-link>
      </div>
    </nav>

    <div class="sidebar-footer" :class="{ collapsed: isCollapsed && !isMobile }">
      <LanguageSwitcher />
      <ProfileMenu
        @show-profile-details="$emit('show-profile-details')"
        @show-tasks="$emit('show-tasks')"
      />
    </div>
  </aside>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from '../composables/useI18n'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

const props = defineProps({
  isMobileOpen: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['show-profile-details', 'show-tasks', 'close-mobile'])

const { t } = useI18n()
const route = useRoute()

const isCollapsed = ref(localStorage.getItem('sidebar-collapsed') === 'true')

const mobileMediaQuery = window.matchMedia('(max-width: 1024px)')
const isMobile = ref(mobileMediaQuery.matches)
const handleMediaChange = (event) => {
  isMobile.value = event.matches
}

onMounted(() => {
  mobileMediaQuery.addEventListener('change', handleMediaChange)
})

onUnmounted(() => {
  mobileMediaQuery.removeEventListener('change', handleMediaChange)
})

const toggleCollapse = () => {
  isCollapsed.value = !isCollapsed.value
  localStorage.setItem('sidebar-collapsed', isCollapsed.value)
}

const icons = {
  overview: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"></rect><rect x="14" y="3" width="7" height="7"></rect><rect x="14" y="14" width="7" height="7"></rect><rect x="3" y="14" width="7" height="7"></rect></svg>',
  inventory: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"></path><polyline points="3.27 6.96 12 12.01 20.73 6.96"></polyline><line x1="12" y1="22.08" x2="12" y2="12"></line></svg>',
  orders: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 11l3 3L22 4"></path><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"></path></svg>',
  finance: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"></line><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"></path></svg>',
  demand: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"></polyline><polyline points="17 6 23 6 23 12"></polyline></svg>',
  reports: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="20" x2="18" y2="10"></line><line x1="12" y1="20" x2="12" y2="4"></line><line x1="6" y1="20" x2="6" y2="14"></line></svg>'
}

const sections = computed(() => [
  {
    label: t('nav.sectionOperations'),
    links: [
      { to: '/', label: t('nav.overview'), icon: icons.overview },
      { to: '/inventory', label: t('nav.inventory'), icon: icons.inventory },
      { to: '/orders', label: t('nav.orders'), icon: icons.orders }
    ]
  },
  {
    label: t('nav.sectionAnalytics'),
    links: [
      { to: '/spending', label: t('nav.finance'), icon: icons.finance },
      { to: '/demand', label: t('nav.demandForecast'), icon: icons.demand },
      { to: '/reports', label: t('nav.reports'), icon: icons.reports }
    ]
  }
])

const handleLinkClick = () => {
  if (props.isMobileOpen) {
    emit('close-mobile')
  }
}

watch(
  () => route.path,
  () => {
    if (props.isMobileOpen) {
      emit('close-mobile')
    }
  }
)
</script>

<style scoped>
.sidebar {
  width: var(--sidebar-width);
  flex-shrink: 0;
  height: 100vh;
  position: sticky;
  top: 0;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  transition: width 0.2s ease;
}

.sidebar.collapsed {
  width: var(--sidebar-width-collapsed);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-4);
  border-bottom: 1px solid var(--color-border);
  min-height: 70px;
}

.brand-text {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
  overflow: hidden;
}

.sidebar-brand h1 {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-brand .subtitle {
  font-size: 0.75rem;
  color: var(--color-text-secondary);
  font-weight: 400;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.collapse-toggle {
  flex-shrink: 0;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: none;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  color: var(--color-text-secondary);
  cursor: pointer;
  transition: all 0.15s ease;
}

.collapse-toggle:hover {
  background: var(--color-hover);
  color: var(--color-text);
}

.collapse-toggle svg {
  transition: transform 0.2s ease;
}

.collapse-toggle svg.flipped {
  transform: rotate(180deg);
}

.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: var(--space-2);
}

.nav-section {
  margin-bottom: var(--space-2);
}

.nav-section-label {
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--color-text-secondary);
  padding: var(--space-3) var(--space-3) var(--space-1);
}

.nav-link {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  margin-bottom: 2px;
  color: var(--color-text-secondary);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.938rem;
  border-radius: var(--radius-sm);
  position: relative;
  transition: all 0.15s ease;
}

.nav-link:hover {
  color: var(--color-text);
  background: var(--color-hover);
}

.nav-link.active {
  color: var(--color-primary);
  background: var(--color-primary-soft);
}

.nav-link.active::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 60%;
  border-radius: 0 3px 3px 0;
  background: var(--color-primary);
}

.nav-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.nav-icon :deep(svg) {
  width: 20px;
  height: 20px;
}

.nav-label {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar.collapsed .nav-link {
  justify-content: center;
}

.sidebar-footer {
  border-top: 1px solid var(--color-border);
  padding: var(--space-3);
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.sidebar-footer.collapsed {
  padding: var(--space-2);
  align-items: center;
  overflow: hidden;
}

.sidebar-footer.collapsed :deep(.language-switcher),
.sidebar-footer.collapsed :deep(.profile-menu) {
  width: 100%;
  display: flex;
  justify-content: center;
}

.sidebar-footer.collapsed :deep(.language-button),
.sidebar-footer.collapsed :deep(.profile-button) {
  width: 100%;
  padding: var(--space-2);
  justify-content: center;
}

.sidebar-footer.collapsed :deep(.language-label),
.sidebar-footer.collapsed :deep(.profile-name),
.sidebar-footer.collapsed :deep(.chevron) {
  display: none;
}
</style>
