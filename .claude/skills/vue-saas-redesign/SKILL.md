---
name: vue-saas-redesign
description: Redesign a Vue 3 application's UI into a modern, polished SaaS-style interface - a fixed vertical navigation sidebar on the left (replacing a top nav bar), a slim top bar, a consistent spacing/typography/color token system, and refined cards, tables, and page headers. Use this skill whenever the user wants to modernize, restyle, refresh, "make professional", or give a SaaS / admin-dashboard look to a Vue app, move navigation from the top to a side menu, add a collapsible sidebar, or fix inconsistent spacing across Vue views - even if they don't say "SaaS" or "redesign" explicitly.
---

# Vue 3 SaaS Redesign

Turn an existing Vue 3 app into a modern SaaS-style interface: left sidebar navigation, a slim top bar, one coherent design-token system, and consistent spacing across every view - **without changing what the app does**.

The hard part of a redesign is not drawing a sidebar. It is (a) keeping every feature wired exactly as before, and (b) making spacing and styling consistent *everywhere*, not only in the shell. Most failed redesigns look great on the dashboard and broken on the fourth page. Plan for both.

## Ground rules

- **Behavior is frozen.** Change templates and styles; leave `<script>` logic, API calls, emitted events, props, store/composable usage, and route definitions alone unless a layout change strictly requires it (e.g. moving a component from the header to the sidebar). If you move a component, move its props and event listeners with it.
- **Respect the project's rules.** Read `CLAUDE.md` / contributing docs first. They may fix colors, ban emojis, require delegating `.vue` edits to a specific subagent, or forbid new dependencies. Project rules override the defaults in this skill.
- **No new dependencies** unless the user asks. Inline SVG icons and plain CSS custom properties are enough. If the project already uses an icon library or Tailwind, use what's there.
- **Keep i18n intact.** If nav labels go through `t('...')`, keep using the same keys; don't hardcode strings that were translated. If you add new visible text, add keys for every locale file.

## Workflow

### 1. Audit (read before writing)

Find and read:
- The root layout: usually `src/App.vue`, or `src/layouts/*.vue`.
- The router (`src/router/*` or `main.js`) to get every route, its name, and path. The sidebar must list all user-facing routes, including ones the old top nav forgot.
- Where global styles live (`App.vue` `<style>` without `scoped`, `src/assets/*.css`, `main.css`). Note existing colors, font stack, and any existing CSS variables.
- Everything currently in the header: logo/brand, nav links, user/profile menu, language switcher, search, notifications, global filter bars. Each one needs a new home (see the placement table below).
- Every view in `src/views/` (or `pages/`). Skim for shared class names (`.card`, `.page-header`, `.stats-grid`, tables) and for one-off hardcoded spacing values. This is your list for step 5.

Write a short plan for yourself: the route list, where each header element goes, and which views need spacing cleanup.

### 2. Establish design tokens

Define tokens as CSS custom properties on `:root` in the global stylesheet. Read `references/design-tokens.md` for the full default token set and the reasoning behind it. Key points:

- **Spacing** on a 4px base (`--space-1` = 4px ... `--space-8` = 32px, `--space-10` = 40px, `--space-12` = 48px). Every margin, padding, and gap in the redesign uses these. This one rule is what makes the result look "consistent".
- **Colors** derived from the project's existing palette when it has one (keep the brand; refine neutrals). Otherwise use the neutral slate scale from the reference.
- **Radius, shadows, font sizes, transitions** - a small fixed set each.
- Sidebar dimensions as tokens (`--sidebar-width`, `--sidebar-width-collapsed`, `--topbar-height`) so layout math stays in one place.

### 3. Build the app shell

Read `references/app-shell.md` for a complete, adaptable sidebar + top bar implementation (template, script, and CSS). Structure:

```
+-----------+--------------------------------------+
|  Brand    |  Top bar: page title | filters | user|
|-----------|--------------------------------------|
|  Nav      |                                      |
|  items    |  <router-view />  (content area,     |
|           |   padded with tokens, max-width)     |
|           |                                      |
|-----------|                                      |
| Collapse  |                                      |
+-----------+--------------------------------------+
```

Element placement - where things from the old header go:

| Old header element | New home |
|---|---|
| Logo / company name / subtitle | Top of sidebar (subtitle hidden when collapsed) |
| Nav links | Sidebar nav, driven by a `navItems` array, each with an icon |
| Profile / user menu | Top bar, right side (or sidebar footer if the top bar is crowded) |
| Language switcher, notifications | Top bar, right side |
| Global filter bar | Directly under the top bar, inside the content column (not full window width) |
| Search | Top bar, left/center |

Requirements for the shell:
- Sidebar is `position: fixed` / sticky, full height, scrolls independently if nav is long. Main column is offset by the sidebar width.
- Active route is visually obvious (accent background or left indicator bar + stronger text) and exposed with `aria-current="page"` (RouterLink does this when you use `exact-active-class` / `active-class` correctly; for the root `/` route use exact matching so it isn't always active).
- Group nav items into sections with small uppercase labels when there are more than ~6 items.
- **Collapsible** on desktop (icons only, labels shown as `title` tooltips), state persisted in `localStorage`.
- **Responsive**: below ~1024px collapse by default; below ~768px the sidebar becomes an off-canvas drawer opened by a hamburger button in the top bar, with a backdrop, closing on backdrop click, `Esc`, and route change.
- Accessible: `<nav aria-label="Main">`, real `<button>`s for toggles with `aria-expanded`, visible `:focus-visible` outlines, sufficient contrast.
- The top bar shows the current page title (from route meta, the nav item label, or the route name).

### 4. Restyle shared components

Upgrade the global building blocks so every view benefits at once:
- **Page header**: title (24px/600), optional subtitle (muted, 14px), actions aligned right; `margin-bottom: var(--space-6)`.
- **Cards**: white surface, 1px border `--color-border`, `--radius-lg`, subtle `--shadow-sm`, padding `--space-6`. Card header separated by spacing, not heavy rules.
- **Stat/KPI cards**: label (12-13px, muted, medium weight), value (28-30px, 600, tabular-nums), optional trend line.
- **Tables**: uppercase 12px muted headers on a subtle background, 12-16px cell padding, row hover, right-aligned numeric columns with `font-variant-numeric: tabular-nums`, horizontal scroll wrapper on small screens.
- **Badges**: pill shape, tinted background + darker text of the same hue (status green/blue/amber/red), 12px medium.
- **Buttons, inputs, selects**: same height (36px), same radius, same focus ring.
- **Modals**: `--radius-xl`, `--shadow-lg`, consistent padding, dimmed backdrop.

Recipes are in `references/design-tokens.md`.

### 5. Consistency pass across every view

Go through each view and component file:
- Replace hardcoded `px` margins/paddings/gaps with spacing tokens; snap odd values (13px, 18px, 22px) to the scale.
- Replace hardcoded colors with color tokens.
- Use the shared classes from step 4 instead of per-view duplicates where the markup already fits. Don't restructure a view's markup just to reuse a class.
- Make grids use `gap` with tokens rather than margins on children.
- Check that charts (custom SVG or libraries) pick up the new palette where colors are defined in the view.

Keep a list of files touched; you will report it.

### 6. Verify

Don't declare success from reading code. Check it running:
1. `npm run build` (or the project's build script) must pass with no new warnings.
2. Start the dev server (and backend, if the app needs one - check for a start skill or README).
3. If a browser tool is available (e.g. Playwright MCP), visit **every route** at 1440px, 1024px, and 390px widths. Screenshot each and look at them. Check: active nav state matches the page, nothing overlaps the sidebar, filters and modals still open and work, mobile drawer opens/closes, no console errors.
4. Click through the interactions that lived in the old header (profile menu, language switch, filters) to confirm they still work from their new location.
5. Fix anything you find and re-check.

If you cannot run a browser, say so explicitly in the report and list what you verified by build only.

### 7. Report

Summarize for the user:
- What changed visually (shell, tokens, components) in a few bullets.
- Where each relocated header element now lives.
- Files changed.
- What was verified (routes, breakpoints, interactions) and anything not verified.
- Any judgment calls worth their review (e.g. "Reports was missing from the top nav's i18n; added a `nav.reports` key").

## Style direction

Aim for the restrained look of modern B2B products: lots of whitespace, a neutral canvas (`#f8fafc`-ish) with white surfaces, one accent color used sparingly (active nav, primary buttons, links, focus rings), 1px borders rather than heavy shadows, 14px base font size with a clear type scale, and no decorative gradients or emojis. When in doubt, remove decoration and add spacing.
