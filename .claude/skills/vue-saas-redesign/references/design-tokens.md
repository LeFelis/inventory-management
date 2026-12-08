# Design tokens and component recipes

Default token set for the SaaS redesign. If the project already has a palette (in CLAUDE.md, existing CSS variables, or obviously repeated hex values), map those values onto these token names instead of introducing new colors.

## Contents
1. Token block (`:root`)
2. Why these values
3. Base element styles
4. Component recipes: page header, card, stat card, table, badge, button, form controls, modal

## 1. Token block

```css
:root {
  /* Spacing: 4px base. Use only these for margin, padding, gap. */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;

  /* Neutrals (slate) */
  --color-bg: #f8fafc;          /* app canvas */
  --color-surface: #ffffff;     /* cards, sidebar, top bar */
  --color-surface-muted: #f1f5f9; /* table headers, hover */
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-text: #0f172a;
  --color-text-secondary: #475569;
  --color-text-muted: #64748b;

  /* Accent (swap for brand color) */
  --color-accent: #2563eb;
  --color-accent-hover: #1d4ed8;
  --color-accent-soft: #eff6ff;  /* active nav background */
  --color-focus: rgba(37, 99, 235, 0.35);

  /* Status: tinted bg + strong text */
  --color-success: #15803d;  --color-success-soft: #dcfce7;
  --color-info: #1d4ed8;     --color-info-soft: #dbeafe;
  --color-warning: #a16207;  --color-warning-soft: #fef9c3;
  --color-danger: #b91c1c;   --color-danger-soft: #fee2e2;

  /* Typography */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --text-xs: 12px;
  --text-sm: 13px;
  --text-base: 14px;
  --text-md: 16px;
  --text-lg: 18px;
  --text-xl: 24px;
  --text-2xl: 30px;

  /* Shape and depth */
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --radius-xl: 12px;
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
  --shadow-lg: 0 12px 32px rgba(15, 23, 42, 0.16);

  /* Layout */
  --sidebar-width: 248px;
  --sidebar-width-collapsed: 68px;
  --topbar-height: 60px;
  --content-max-width: 1440px;
  --transition: 150ms ease;
}
```

## 2. Why these values

- A 4px spacing scale with a few skipped steps gives enough choices for any layout but few enough that adjacent elements naturally align. Inconsistent spacing is the single most common reason an app looks "unpolished".
- 14px base text is the norm for dense B2B data screens; 16px makes tables feel bloated.
- Status colors use soft backgrounds with dark text rather than saturated fills: easier to scan, passes contrast.
- One accent color. Using it only for interactive/active states makes it meaningful.
- `Inter` is listed first but not loaded: don't add a web-font request unless the user asks; the system fallback looks fine.

## 3. Base element styles

```css
*, *::before, *::after { box-sizing: border-box; }
body {
  margin: 0;
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: 1.5;
  color: var(--color-text);
  background: var(--color-bg);
  -webkit-font-smoothing: antialiased;
}
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```

## 4. Component recipes

### Page header
```css
.page-header { display: flex; align-items: flex-end; justify-content: space-between; gap: var(--space-4); margin-bottom: var(--space-6); }
.page-header h2 { margin: 0; font-size: var(--text-xl); font-weight: 600; letter-spacing: -0.01em; }
.page-header p { margin: var(--space-1) 0 0; color: var(--color-text-muted); font-size: var(--text-base); }
```

### Card
```css
.card { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-lg); box-shadow: var(--shadow-sm); padding: var(--space-6); }
.card + .card { margin-top: var(--space-6); }
.card-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: var(--space-4); }
.card-title { margin: 0; font-size: var(--text-md); font-weight: 600; }
```

### Stat / KPI card
```css
.stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: var(--space-4); margin-bottom: var(--space-6); }
.stat-card { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-lg); padding: var(--space-5); }
.stat-label { font-size: var(--text-sm); font-weight: 500; color: var(--color-text-muted); }
.stat-value { margin-top: var(--space-2); font-size: var(--text-2xl); font-weight: 600; font-variant-numeric: tabular-nums; letter-spacing: -0.02em; }
```

### Table
```css
.table-container { overflow-x: auto; border: 1px solid var(--color-border); border-radius: var(--radius-lg); }
table { width: 100%; border-collapse: collapse; font-size: var(--text-base); }
th { background: var(--color-surface-muted); text-align: left; font-size: var(--text-xs); font-weight: 600; text-transform: uppercase; letter-spacing: 0.04em; color: var(--color-text-muted); padding: var(--space-3) var(--space-4); border-bottom: 1px solid var(--color-border); }
td { padding: var(--space-3) var(--space-4); border-bottom: 1px solid var(--color-border); }
tbody tr:last-child td { border-bottom: none; }
tbody tr:hover { background: var(--color-surface-muted); }
td.num, th.num { text-align: right; font-variant-numeric: tabular-nums; }
```
If a card already wraps the table, drop the container's border and radius to avoid a double border.

### Badge
```css
.badge { display: inline-flex; align-items: center; padding: 2px var(--space-2); border-radius: 999px; font-size: var(--text-xs); font-weight: 500; line-height: 1.6; }
.badge.success { background: var(--color-success-soft); color: var(--color-success); }
.badge.info    { background: var(--color-info-soft);    color: var(--color-info); }
.badge.warning { background: var(--color-warning-soft); color: var(--color-warning); }
.badge.danger  { background: var(--color-danger-soft);  color: var(--color-danger); }
```
Keep the project's existing badge modifier class names; only change their styles.

### Button
```css
.btn { display: inline-flex; align-items: center; gap: var(--space-2); height: 36px; padding: 0 var(--space-4); border-radius: var(--radius-md); border: 1px solid var(--color-border); background: var(--color-surface); color: var(--color-text); font: inherit; font-weight: 500; cursor: pointer; transition: background var(--transition), border-color var(--transition); }
.btn:hover { background: var(--color-surface-muted); }
.btn-primary { background: var(--color-accent); border-color: var(--color-accent); color: #fff; }
.btn-primary:hover { background: var(--color-accent-hover); }
```

### Form controls
```css
input, select, textarea { height: 36px; padding: 0 var(--space-3); border: 1px solid var(--color-border); border-radius: var(--radius-md); background: var(--color-surface); font: inherit; color: var(--color-text); }
textarea { height: auto; padding: var(--space-2) var(--space-3); }
input:focus, select:focus, textarea:focus { outline: none; border-color: var(--color-accent); box-shadow: 0 0 0 3px var(--color-focus); }
```

### Modal
```css
.modal-overlay { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.45); display: grid; place-items: center; padding: var(--space-4); z-index: 100; }
.modal { background: var(--color-surface); border-radius: var(--radius-xl); box-shadow: var(--shadow-lg); width: min(640px, 100%); max-height: calc(100vh - var(--space-12)); overflow: auto; }
.modal-header, .modal-body, .modal-footer { padding: var(--space-5) var(--space-6); }
.modal-header { border-bottom: 1px solid var(--color-border); }
.modal-footer { border-top: 1px solid var(--color-border); display: flex; justify-content: flex-end; gap: var(--space-3); }
```
Match the project's existing modal class names; the z-index must stay above the sidebar (sidebar uses 40-50).
