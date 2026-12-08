# App shell: sidebar + top bar

A complete starting implementation. Adapt names, routes, labels, and the components moved out of the old header. Works with both `<script setup>` and Options API `setup()`; match whichever style the project uses.

You can put the shell directly in `App.vue` or split it into `components/AppSidebar.vue` + `components/AppTopbar.vue`. Splitting is cleaner when the old `App.vue` also holds app-level state (modals, tasks): keep that state in `App.vue` and pass events through.

## Contents
1. Nav items and icons
2. Template
3. Script
4. CSS
5. Pitfalls

## 1. Nav items and icons

Drive the sidebar from data so labels, routes, and icons stay in one place.

```js
// Inline 20x20 stroke icons (Lucide-style paths). No dependency needed.
const icons = {
  dashboard: 'M3 3h7v9H3zM14 3h7v5h-7zM14 12h7v9h-7zM3 16h7v5H3z',
  box: 'M21 8l-9-5-9 5 9 5 9-5zM3 8v8l9 5 9-5V8M12 13v8',
  cart: 'M3 3h2l2.4 12.2a2 2 0 0 0 2 1.8h8.2a2 2 0 0 0 2-1.6L21 8H6M9 21h.01M18 21h.01',
  wallet: 'M3 7h18v12H3zM16 13h2M3 7l3-4h12l3 4',
  trend: 'M3 17l6-6 4 4 8-8M15 7h6v6',
  clock: 'M12 7v5l3 3M12 21a9 9 0 1 0 0-18 9 9 0 0 0 0 18z',
  file: 'M14 3H6v18h12V7zM14 3v4h4M8 13h8M8 17h5',
  chevronLeft: 'M15 18l-6-6 6-6',
  menu: 'M3 6h18M3 12h18M3 18h18'
}

// labelKey for i18n projects; use `label` otherwise.
const navSections = [
  {
    title: null,
    items: [
      { to: '/', labelKey: 'nav.overview', icon: 'dashboard', exact: true },
      { to: '/inventory', labelKey: 'nav.inventory', icon: 'box' },
      { to: '/orders', labelKey: 'nav.orders', icon: 'cart' }
    ]
  },
  {
    title: 'nav.sectionAnalytics',
    items: [
      { to: '/spending', labelKey: 'nav.finance', icon: 'wallet' },
      { to: '/demand', labelKey: 'nav.demandForecast', icon: 'trend' },
      { to: '/reports', labelKey: 'nav.reports', icon: 'file' }
    ]
  }
]
```

Choose icons that fit each route's meaning. Include every user-facing route from the router.

## 2. Template

```html
<div class="app-shell" :class="{ 'is-collapsed': collapsed, 'is-mobile-open': mobileOpen }">
  <aside class="sidebar" id="app-sidebar">
    <div class="sidebar-brand">
      <div class="brand-mark" aria-hidden="true">{{ brandInitial }}</div>
      <div class="brand-text">
        <span class="brand-name">{{ t('nav.companyName') }}</span>
        <span class="brand-sub">{{ t('nav.subtitle') }}</span>
      </div>
    </div>

    <nav class="sidebar-nav" aria-label="Main">
      <div v-for="section in navSections" :key="section.title || 'main'" class="nav-section">
        <div v-if="section.title" class="nav-section-title">{{ t(section.title) }}</div>
        <router-link
          v-for="item in section.items"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          :class="{ active: isActive(item) }"
          :aria-current="isActive(item) ? 'page' : undefined"
          :title="collapsed ? t(item.labelKey) : undefined"
        >
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor"
               stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path :d="icons[item.icon]" />
          </svg>
          <span class="nav-label">{{ t(item.labelKey) }}</span>
        </router-link>
      </div>
    </nav>

    <div class="sidebar-footer">
      <button type="button" class="collapse-btn" @click="toggleCollapsed"
              :aria-expanded="!collapsed" aria-controls="app-sidebar"
              :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
          <path :d="icons.chevronLeft" />
        </svg>
      </button>
    </div>
  </aside>

  <div class="sidebar-backdrop" v-if="mobileOpen" @click="mobileOpen = false" />

  <div class="main-column">
    <header class="topbar">
      <button type="button" class="menu-btn" @click="mobileOpen = true"
              :aria-expanded="mobileOpen" aria-controls="app-sidebar" aria-label="Open navigation">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
          <path :d="icons.menu" />
        </svg>
      </button>
      <h1 class="topbar-title">{{ pageTitle }}</h1>
      <div class="topbar-actions">
        <!-- Components moved from the old header, with their original props/listeners -->
        <LanguageSwitcher />
        <ProfileMenu @show-profile-details="showProfileDetails = true" @show-tasks="showTasks = true" />
      </div>
    </header>

    <FilterBar />  <!-- global filters, if the app has them -->

    <main class="main-content">
      <router-view />
    </main>
  </div>

  <!-- App-level modals stay here, unchanged -->
</div>
```

## 3. Script

```js
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue'
import { useRoute } from 'vue-router'

const STORAGE_KEY = 'sidebar-collapsed'
const route = useRoute()

const collapsed = ref(localStorage.getItem(STORAGE_KEY) === '1')
const mobileOpen = ref(false)

const toggleCollapsed = () => {
  collapsed.value = !collapsed.value
  localStorage.setItem(STORAGE_KEY, collapsed.value ? '1' : '0')
}

// Root '/' must match exactly, otherwise it is active on every page.
const isActive = (item) =>
  item.exact ? route.path === item.to : route.path === item.to || route.path.startsWith(item.to + '/')

const allItems = navSections.flatMap(s => s.items)
const pageTitle = computed(() => {
  const match = allItems.find(isActive)
  return match ? t(match.labelKey) : (route.meta?.title || '')
})

// Close the mobile drawer after navigating.
watch(() => route.fullPath, () => { mobileOpen.value = false })

const onKey = (e) => { if (e.key === 'Escape') mobileOpen.value = false }
onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onKey))

const brandInitial = computed(() => (t('nav.companyName') || 'A').charAt(0))
```

If the project uses Options API with `setup()`, put the same code in `setup()` and return what the template uses. Merge with existing `setup()` contents rather than replacing them.

## 4. CSS

Put this in the global (unscoped) stylesheet, after the token block.

```css
.app-shell { min-height: 100vh; }

.sidebar {
  position: fixed; inset: 0 auto 0 0; z-index: 50;
  width: var(--sidebar-width);
  display: flex; flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  transition: width var(--transition), transform var(--transition);
}
.is-collapsed .sidebar { width: var(--sidebar-width-collapsed); }

.sidebar-brand { display: flex; align-items: center; gap: var(--space-3); height: var(--topbar-height); padding: 0 var(--space-4); border-bottom: 1px solid var(--color-border); }
.brand-mark { flex: none; width: 32px; height: 32px; border-radius: var(--radius-md); background: var(--color-text); color: #fff; display: grid; place-items: center; font-weight: 600; }
.brand-text { display: flex; flex-direction: column; min-width: 0; line-height: 1.2; }
.brand-name { font-weight: 600; font-size: var(--text-base); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.brand-sub { font-size: var(--text-xs); color: var(--color-text-muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

.sidebar-nav { flex: 1; overflow-y: auto; padding: var(--space-4) var(--space-3); }
.nav-section + .nav-section { margin-top: var(--space-6); }
.nav-section-title { padding: 0 var(--space-3) var(--space-2); font-size: var(--text-xs); font-weight: 600; text-transform: uppercase; letter-spacing: 0.06em; color: var(--color-text-muted); }

.nav-item {
  display: flex; align-items: center; gap: var(--space-3);
  height: 36px; padding: 0 var(--space-3); margin-bottom: 2px;
  border-radius: var(--radius-md);
  color: var(--color-text-secondary); text-decoration: none; font-weight: 500;
  transition: background var(--transition), color var(--transition);
}
.nav-item:hover { background: var(--color-surface-muted); color: var(--color-text); }
.nav-item.active { background: var(--color-accent-soft); color: var(--color-accent); }
.nav-icon { flex: none; width: 20px; height: 20px; }
.nav-label { white-space: nowrap; overflow: hidden; }

.is-collapsed .brand-text,
.is-collapsed .nav-label,
.is-collapsed .nav-section-title { display: none; }
.is-collapsed .nav-item { justify-content: center; padding: 0; }
.is-collapsed .sidebar-brand { justify-content: center; padding: 0; }

.sidebar-footer { padding: var(--space-3); border-top: 1px solid var(--color-border); }
.collapse-btn, .menu-btn { display: grid; place-items: center; width: 36px; height: 36px; border: 1px solid var(--color-border); border-radius: var(--radius-md); background: var(--color-surface); color: var(--color-text-muted); cursor: pointer; }
.collapse-btn svg, .menu-btn svg { width: 18px; height: 18px; transition: transform var(--transition); }
.is-collapsed .collapse-btn svg { transform: rotate(180deg); }

.main-column { margin-left: var(--sidebar-width); min-width: 0; transition: margin-left var(--transition); }
.is-collapsed .main-column { margin-left: var(--sidebar-width-collapsed); }

.topbar {
  position: sticky; top: 0; z-index: 40;
  display: flex; align-items: center; gap: var(--space-4);
  height: var(--topbar-height); padding: 0 var(--space-8);
  background: rgba(255, 255, 255, 0.85); backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--color-border);
}
.topbar-title { margin: 0; font-size: var(--text-lg); font-weight: 600; }
.topbar-actions { margin-left: auto; display: flex; align-items: center; gap: var(--space-3); }
.menu-btn { display: none; }

.main-content { max-width: var(--content-max-width); margin: 0 auto; padding: var(--space-8); }

.sidebar-backdrop { display: none; }

/* Tablet: icon rail by default is handled in script or here */
@media (max-width: 1024px) {
  .main-content, .topbar { padding-left: var(--space-6); padding-right: var(--space-6); }
}

/* Mobile: off-canvas drawer */
@media (max-width: 768px) {
  .sidebar { width: var(--sidebar-width); transform: translateX(-100%); }
  .is-mobile-open .sidebar { transform: none; box-shadow: var(--shadow-lg); }
  .is-collapsed .brand-text, .is-collapsed .nav-label, .is-collapsed .nav-section-title { display: revert; }
  .main-column, .is-collapsed .main-column { margin-left: 0; }
  .menu-btn { display: grid; }
  .sidebar-footer { display: none; }
  .sidebar-backdrop { display: block; position: fixed; inset: 0; z-index: 45; background: rgba(15, 23, 42, 0.4); }
  .main-content, .topbar { padding-left: var(--space-4); padding-right: var(--space-4); }
}
```

To collapse by default on tablets, initialize `collapsed` with `window.matchMedia('(max-width: 1024px)').matches` when nothing is stored.

## 5. Pitfalls

- **Old header CSS left behind**: delete `.top-nav`, `.nav-tabs`, etc. once nothing uses them, so they don't fight the new layout.
- **`position: sticky` elements in views** (e.g. a sticky filter bar) now need `top: var(--topbar-height)`.
- **Dropdowns in the top bar** (profile menu) must have a z-index above the top bar (> 40) and below modals.
- **Full-width elements** that used `100vw` will overflow under the sidebar; switch to `100%`.
- **Charts sized on mount** may read the wrong width if the sidebar animates; if a chart measures its container, re-measure on resize or after collapse toggles.
- **Hardcoded `/` active check**: `$route.path === '/'` style checks per link are fine to remove once `isActive` drives everything.
