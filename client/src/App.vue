<template>
  <div class="app-shell" :class="{ 'is-collapsed': collapsed, 'is-mobile-open': mobileOpen }">
    <aside id="app-sidebar" class="sidebar">
      <div class="sidebar-brand">
        <div class="brand-mark" aria-hidden="true">{{ brandInitial }}</div>
        <div class="brand-text">
          <span class="brand-name">{{ t('nav.companyName') }}</span>
          <span class="brand-sub">{{ t('nav.subtitle') }}</span>
        </div>
      </div>

      <nav class="sidebar-nav" aria-label="Main">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          :class="{ active: isActive(item) }"
          :aria-current="isActive(item) ? 'page' : undefined"
          :title="collapsed && !isMobile ? t(item.labelKey) : undefined"
        >
          <svg
            class="nav-icon"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.75"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <path :d="icons[item.icon]" />
          </svg>
          <span class="nav-label">{{ t(item.labelKey) }}</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <button
          type="button"
          class="collapse-btn"
          :aria-expanded="!collapsed"
          aria-controls="app-sidebar"
          :aria-label="collapsed ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
          :title="collapsed ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
          @click="toggleCollapsed"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path :d="icons.chevronLeft" />
          </svg>
        </button>
      </div>
    </aside>

    <div v-if="mobileOpen" class="sidebar-backdrop" @click="mobileOpen = false"></div>

    <div class="main-column">
      <header class="topbar">
        <button
          type="button"
          class="menu-btn"
          :aria-expanded="mobileOpen"
          aria-controls="app-sidebar"
          :aria-label="t('nav.openMenu')"
          @click="mobileOpen = true"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
            <path :d="icons.menu" />
          </svg>
        </button>
        <h1 class="topbar-title">{{ pageTitle }}</h1>
        <div class="topbar-actions">
          <LanguageSwitcher />
          <ProfileMenu
            @show-profile-details="showProfileDetails = true"
            @show-tasks="showTasks = true"
          />
        </div>
      </header>

      <FilterBar />

      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

// Inline 24x24 stroke icon paths (no icon dependency)
const icons = {
  dashboard: 'M3 3h7v9H3zM14 3h7v5h-7zM14 12h7v9h-7zM3 16h7v5H3z',
  box: 'M21 8l-9-5-9 5 9 5 9-5zM3 8v8l9 5 9-5V8M12 13v8',
  cart: 'M3 3h2l2.4 12.2a2 2 0 0 0 2 1.8h8.2a2 2 0 0 0 2-1.6L21 8H6M9 21h.01M18 21h.01',
  wallet: 'M3 7h18v12H3zM16 13h2M3 7l3-4h12l3 4',
  trend: 'M3 17l6-6 4 4 8-8M15 7h6v6',
  file: 'M14 3H6v18h12V7zM14 3v4h4M8 13h8M8 17h5',
  chevronLeft: 'M15 18l-6-6 6-6',
  menu: 'M3 6h18M3 12h18M3 18h18'
}

const navItems = [
  { to: '/', labelKey: 'nav.overview', icon: 'dashboard', exact: true },
  { to: '/inventory', labelKey: 'nav.inventory', icon: 'box' },
  { to: '/orders', labelKey: 'nav.orders', icon: 'cart' },
  { to: '/spending', labelKey: 'nav.finance', icon: 'wallet' },
  { to: '/demand', labelKey: 'nav.demandForecast', icon: 'trend' },
  { to: '/reports', labelKey: 'nav.reports', icon: 'file' }
]

const SIDEBAR_STORAGE_KEY = 'sidebar-collapsed'
const TABLET_QUERY = '(max-width: 1024px)'
const MOBILE_QUERY = '(max-width: 768px)'

// localStorage can throw (private mode / blocked storage); fall back to "no saved choice"
const readStoredCollapsed = () => {
  try {
    return localStorage.getItem(SIDEBAR_STORAGE_KEY)
  } catch (e) {
    return null
  }
}

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const route = useRoute()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    // Sidebar state. A saved choice ('1'/'0') wins; otherwise collapse by default on tablet widths.
    const tabletMql = window.matchMedia(TABLET_QUERY)
    const mobileMql = window.matchMedia(MOBILE_QUERY)
    const storedCollapsed = readStoredCollapsed()
    const collapsed = ref(storedCollapsed === null ? tabletMql.matches : storedCollapsed === '1')
    const isMobile = ref(mobileMql.matches)
    const mobileOpen = ref(false)

    const toggleCollapsed = () => {
      collapsed.value = !collapsed.value
      try {
        localStorage.setItem(SIDEBAR_STORAGE_KEY, collapsed.value ? '1' : '0')
      } catch (e) {
        // Persistence is best-effort
      }
    }

    // Follow viewport changes only while the user has not chosen explicitly
    const onTabletChange = (e) => {
      if (readStoredCollapsed() === null) collapsed.value = e.matches
    }
    const onMobileChange = (e) => {
      isMobile.value = e.matches
      if (!e.matches) mobileOpen.value = false
    }

    // The root '/' must match exactly, otherwise it would be active on every page
    const isActive = (item) =>
      item.exact
        ? route.path === item.to
        : route.path === item.to || route.path.startsWith(item.to + '/')

    const pageTitle = computed(() => {
      const match = navItems.find(isActive)
      return match ? t(match.labelKey) : ''
    })

    const brandInitial = computed(() => (t('nav.companyName') || 'A').charAt(0))

    // Close the mobile drawer after navigating
    watch(() => route.fullPath, () => { mobileOpen.value = false })

    const onKeydown = (e) => {
      if (e.key === 'Escape') mobileOpen.value = false
    }

    onMounted(() => {
      loadTasks()
      window.addEventListener('keydown', onKeydown)
      tabletMql.addEventListener('change', onTabletChange)
      mobileMql.addEventListener('change', onMobileChange)
    })

    onBeforeUnmount(() => {
      window.removeEventListener('keydown', onKeydown)
      tabletMql.removeEventListener('change', onTabletChange)
      mobileMql.removeEventListener('change', onMobileChange)
    })

    return {
      icons,
      navItems,
      collapsed,
      isMobile,
      mobileOpen,
      toggleCollapsed,
      isActive,
      pageTitle,
      brandInitial,
      t,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
/* Design tokens: 4px spacing base, slate neutrals, one blue accent */
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;

  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-surface-muted: #f1f5f9;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-text: #0f172a;
  --color-text-secondary: #475569;
  --color-text-muted: #64748b;
  --color-text-subtle: #94a3b8;

  --color-accent: #2563eb;
  --color-accent-hover: #1d4ed8;
  --color-accent-soft: #eff6ff;
  --color-focus: rgba(37, 99, 235, 0.3);

  /* Status: soft tint + strong text; *-solid for icons/values, *-faint for large light fills */
  --color-success: #065f46;
  --color-success-soft: #d1fae5;
  --color-success-solid: #059669;
  --color-info: #1e40af;
  --color-info-soft: #dbeafe;
  --color-warning: #92400e;
  --color-warning-soft: #fed7aa;
  --color-warning-faint: #fffbeb;
  --color-warning-solid: #d97706;
  --color-danger: #991b1b;
  --color-danger-soft: #fee2e2;
  --color-danger-border: #fecaca;
  --color-danger-faint: #fef2f2;
  --color-danger-solid: #dc2626;

  /* Chart series colors (custom SVG charts) */
  --chart-blue: #3b82f6;
  --chart-green: #10b981;
  --chart-amber: #f59e0b;
  --chart-red: #ef4444;
  --chart-purple: #8b5cf6;

  /* Dark sidebar */
  --sidebar-bg: #0f172a;
  --sidebar-text: #cbd5e1;
  --sidebar-text-muted: #94a3b8;
  --sidebar-hover: rgba(255, 255, 255, 0.07);
  --sidebar-border: rgba(255, 255, 255, 0.08);

  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  --text-xs: 12px;
  --text-sm: 13px;
  --text-base: 14px;
  --text-md: 16px;
  --text-lg: 18px;
  --text-xl: 24px;
  --text-2xl: 30px;

  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --radius-xl: 12px;
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
  --shadow-lg: 0 12px 32px rgba(15, 23, 42, 0.16);

  --sidebar-width: 248px;
  --sidebar-width-collapsed: 68px;
  --topbar-height: 60px;
  --content-max-width: 1440px;
  --transition: 150ms ease;
}

*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: 1.5;
  background: var(--color-bg);
  color: var(--color-text);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* ---------- App shell ---------- */
.app-shell {
  min-height: 100vh;
}

.sidebar {
  position: fixed;
  inset: 0 auto 0 0;
  z-index: 50;
  width: var(--sidebar-width);
  display: flex;
  flex-direction: column;
  background: var(--sidebar-bg);
  color: var(--sidebar-text);
  transition: width var(--transition), transform var(--transition), visibility var(--transition);
}

.is-collapsed .sidebar {
  width: var(--sidebar-width-collapsed);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: var(--topbar-height);
  padding: 0 var(--space-4);
  border-bottom: 1px solid var(--sidebar-border);
  flex: none;
}

.brand-mark {
  flex: none;
  width: 32px;
  height: 32px;
  border-radius: var(--radius-md);
  background: rgba(255, 255, 255, 0.12);
  color: #ffffff;
  display: grid;
  place-items: center;
  font-weight: 600;
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
  line-height: 1.25;
}

.brand-name {
  font-weight: 600;
  font-size: var(--text-base);
  color: #ffffff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-sub {
  font-size: var(--text-xs);
  color: var(--sidebar-text-muted);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: var(--space-4) var(--space-3);
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: 36px;
  padding: 0 var(--space-3);
  margin-bottom: 2px;
  border-radius: var(--radius-md);
  color: var(--sidebar-text);
  text-decoration: none;
  font-weight: 500;
  transition: background var(--transition), color var(--transition);
}

.nav-item:hover {
  background: var(--sidebar-hover);
  color: #ffffff;
}

.nav-item.active {
  background: var(--color-accent);
  color: #ffffff;
}

.nav-icon {
  flex: none;
  width: 20px;
  height: 20px;
}

.nav-label {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Icon-only rail */
.is-collapsed .brand-text,
.is-collapsed .nav-label {
  display: none;
}

.is-collapsed .nav-item {
  justify-content: center;
  padding: 0;
}

.is-collapsed .sidebar-brand {
  justify-content: center;
  padding: 0;
}

.sidebar-footer {
  flex: none;
  padding: var(--space-3);
  border-top: 1px solid var(--sidebar-border);
}

.collapse-btn,
.menu-btn {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  border-radius: var(--radius-md);
  cursor: pointer;
}

.collapse-btn {
  border: 1px solid var(--sidebar-border);
  background: transparent;
  color: var(--sidebar-text-muted);
  transition: background var(--transition), color var(--transition);
}

.collapse-btn:hover {
  background: var(--sidebar-hover);
  color: #ffffff;
}

.is-collapsed .collapse-btn {
  margin: 0 auto;
}

.menu-btn {
  display: none;
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  color: var(--color-text-secondary);
}

.menu-btn:hover {
  background: var(--color-surface-muted);
}

.collapse-btn svg,
.menu-btn svg {
  width: 18px;
  height: 18px;
  transition: transform var(--transition);
}

.is-collapsed .collapse-btn svg {
  transform: rotate(180deg);
}

.sidebar-backdrop {
  display: none;
}

.main-column {
  margin-left: var(--sidebar-width);
  min-width: 0;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  transition: margin-left var(--transition);
}

.is-collapsed .main-column {
  margin-left: var(--sidebar-width-collapsed);
}

/* z-index 40: above the sticky filter bar so profile/language dropdowns overlap it, below modals (1000+) */
.topbar {
  position: sticky;
  top: 0;
  z-index: 40;
  display: flex;
  align-items: center;
  gap: var(--space-4);
  height: var(--topbar-height);
  padding: 0 var(--space-8);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.topbar-title {
  font-size: var(--text-lg);
  font-weight: 600;
  color: var(--color-text);
  letter-spacing: -0.01em;
}

.topbar-actions {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: var(--space-3);
}

.main-content {
  flex: 1;
  width: 100%;
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--space-6) var(--space-8);
}

/* Tablet: tighter gutters (the rail itself is handled in script) */
@media (max-width: 1024px) {
  .topbar,
  .main-content {
    padding-left: var(--space-6);
    padding-right: var(--space-6);
  }
}

/* Mobile: off-canvas drawer opened from the top bar hamburger */
@media (max-width: 768px) {
  .sidebar,
  .is-collapsed .sidebar {
    width: var(--sidebar-width);
    transform: translateX(-100%);
    visibility: hidden; /* keep closed drawer links out of the tab order */
  }

  .is-mobile-open .sidebar {
    transform: none;
    visibility: visible;
    box-shadow: var(--shadow-lg);
  }

  /* The drawer always shows labels, even if the desktop rail is collapsed */
  .is-collapsed .brand-text {
    display: flex;
  }

  .is-collapsed .nav-label {
    display: block;
  }

  .is-collapsed .nav-item {
    justify-content: flex-start;
    padding: 0 var(--space-3);
  }

  .is-collapsed .sidebar-brand {
    justify-content: flex-start;
    padding: 0 var(--space-4);
  }

  .main-column,
  .is-collapsed .main-column {
    margin-left: 0;
  }

  .menu-btn {
    display: grid;
  }

  .sidebar-footer {
    display: none;
  }

  .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 45;
    background: rgba(15, 23, 42, 0.5);
  }

  .topbar,
  .main-content {
    padding-left: var(--space-4);
    padding-right: var(--space-4);
  }

  .topbar {
    gap: var(--space-3);
  }

  .topbar-actions {
    gap: var(--space-2);
  }
}

/* ---------- Shared components ---------- */
.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: var(--text-xl);
  font-weight: 600;
  color: var(--color-text);
  margin-bottom: var(--space-1);
  letter-spacing: -0.01em;
}

.page-header p {
  color: var(--color-text-muted);
  font-size: var(--text-base);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: var(--space-4);
  margin-bottom: var(--space-6);
}

.stat-card {
  background: var(--color-surface);
  padding: var(--space-5);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  transition: border-color var(--transition), box-shadow var(--transition);
}

.stat-card:hover {
  border-color: var(--color-border-strong);
  box-shadow: var(--shadow-md);
}

.stat-label {
  color: var(--color-text-muted);
  font-size: var(--text-sm);
  font-weight: 500;
  margin-bottom: var(--space-2);
}

.stat-value {
  font-size: var(--text-2xl);
  font-weight: 600;
  color: var(--color-text);
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em;
}

.stat-card.warning .stat-value {
  color: var(--color-warning-solid);
}

.stat-card.success .stat-value {
  color: var(--color-success-solid);
}

.stat-card.danger .stat-value {
  color: var(--color-danger-solid);
}

.stat-card.info .stat-value {
  color: var(--color-accent);
}

.card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  margin-bottom: var(--space-6);
}

.card-header {
  display: flex;
  flex-wrap: wrap; /* title and actions stack on narrow screens */
  gap: var(--space-2) var(--space-4);
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-3);
  border-bottom: 1px solid var(--color-border);
}

.card-title {
  font-size: var(--text-md);
  font-weight: 600;
  color: var(--color-text);
}

.table-container {
  overflow-x: auto;
  max-width: 100%;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--text-base);
}

/* Cells never wrap (keeps SKUs, IDs, dates, numbers and badges on one line);
   a table wider than its card scrolls inside .table-container instead */
th,
td {
  white-space: nowrap;
}

thead {
  background: var(--color-surface-muted);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: var(--space-3) var(--space-4);
  font-weight: 600;
  color: var(--color-text-muted);
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

td {
  padding: var(--space-3) var(--space-4);
  border-top: 1px solid var(--color-surface-muted);
  color: var(--color-text-secondary);
  font-size: var(--text-base);
  font-variant-numeric: tabular-nums;
}

tbody tr {
  transition: background-color var(--transition);
}

tbody tr:hover {
  background: var(--color-bg);
}

.badge {
  white-space: nowrap;
  display: inline-flex;
  align-items: center;
  padding: 2px var(--space-2);
  border-radius: 999px;
  font-size: var(--text-xs);
  font-weight: 500;
  line-height: 1.6;
}

.badge.success,
.badge.increasing {
  background: var(--color-success-soft);
  color: var(--color-success);
}

.badge.warning,
.badge.medium {
  background: var(--color-warning-soft);
  color: var(--color-warning);
}

.badge.danger,
.badge.decreasing,
.badge.high {
  background: var(--color-danger-soft);
  color: var(--color-danger);
}

.badge.info,
.badge.low {
  background: var(--color-info-soft);
  color: var(--color-info);
}

.badge.stable {
  background: var(--color-surface-muted);
  color: var(--color-text-secondary);
}

.loading {
  text-align: center;
  padding: var(--space-12);
  color: var(--color-text-muted);
  font-size: var(--text-base);
}

.error {
  background: var(--color-danger-faint);
  border: 1px solid var(--color-danger-border);
  color: var(--color-danger);
  padding: var(--space-4);
  border-radius: var(--radius-lg);
  margin: var(--space-4) 0;
  font-size: var(--text-base);
}
</style>
