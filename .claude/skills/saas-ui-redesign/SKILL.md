---
name: saas-ui-redesign
description: Redesign the Factory Inventory Management Vue 3 UI from a horizontal top nav into a modern SaaS-style layout with a left vertical sidebar, design tokens, section-grouped navigation with icons, and a collapsible/responsive shell. Use this skill when asked to modernize the app's UI, move the top nav into a sidebar, or give the interface a polished professional SaaS look.
---

# SaaS UI Redesign (Top Nav → Left Sidebar)

This skill performs a tailored, end-to-end redesign of the Factory Inventory Management System's frontend: it replaces the horizontal top navigation with a modern left sidebar, introduces CSS design tokens for consistent spacing and color, groups navigation into labeled sections with icons, and makes the shell collapsible and responsive. Follow the procedure in order — it names this app's exact files, routes, and values.

## When to Use This Skill

Use this skill when the user asks to:
- Modernize the app's UI or give it a "SaaS" / "polished professional" look
- Move the top navigation bar into a **left vertical sidebar**
- Introduce consistent spacing / a design-token system
- Add a collapsible or responsive navigation shell

## Prerequisites (read before editing anything)

- **MANDATORY — delegate all `.vue` work to `vue-expert`.** Per `CLAUDE.md`, *any* time you create or significantly modify a `.vue` file you **must** use the Task tool with the `vue-expert` subagent. That covers every `.vue` file in this redesign: `App.vue`, the new `Sidebar.vue`, `LanguageSwitcher.vue`, and `ProfileMenu.vue`. Give `vue-expert` the concrete specs from this skill (tokens, markup, CSS) in its prompt.
- **Plain `.js` edits are done directly** — the locale files (`en.js`, `ja.js`) are not `.vue` and do not require delegation.
- **Servers should be running** for verification: frontend `http://localhost:3000`, backend `http://localhost:8001`. If not, start them (`cd server && uv run python main.py`, `cd client && npm run dev`) or use the `start` command.
- **Verify with Playwright MCP** (`mcp__playwright__*`) against `http://localhost:3000` — never assume the redesign works without driving it in the browser.
- **No new dependencies.** Icons are inline SVG (the design system already prefers "Custom SVG"). No icon libraries, no CSS frameworks.

## Redesign Overview

**Before:** `client/src/App.vue` is a vertical flex column — a sticky 70px `header.top-nav` (logo + horizontal `.nav-tabs` + `LanguageSwitcher` + `ProfileMenu`), then `<FilterBar>`, then `<main class="main-content">` with `<router-view>`. All shared CSS lives in App.vue's **unscoped** `<style>` block using hard-coded hex values, with **no CSS variables and no media queries**.

**After:** `.app` becomes a horizontal row: a fixed left `<aside class="sidebar">` (brand at top, scrollable grouped nav in the middle, user controls pinned at the bottom) beside a `.main` region that holds `<FilterBar>` and `<router-view>`. Colors and spacing are driven by `:root` tokens. The sidebar collapses to an icon rail (state persisted) and becomes an off-canvas drawer on narrow screens.

```
BEFORE                              AFTER
┌───────────────────────────┐      ┌────────┬──────────────────┐
│ logo   tabs…   lang  user  │      │ brand  │                  │
├───────────────────────────┤      │        │   FilterBar      │
│ FilterBar                  │      │ ┌ Ops   │                  │
├───────────────────────────┤      │ │ links │   router-view    │
│                            │      │ ┌ Anlx  │                  │
│      router-view           │      │ │ links │                  │
│                            │      │        │                  │
│                            │      │ lang    │                  │
│                            │      │ user   ─┤                  │
└───────────────────────────┘      └────────┴──────────────────┘
```

## Step-by-Step Procedure

Execute in this order. Steps 2–5 touch `.vue` files → route them through `vue-expert`.

1. **Add locale keys** (direct `.js` edit) — add `nav.reports` and the two section headings to `en.js` and `ja.js` (see *Navigation Structure*).
2. **Create `client/src/components/Sidebar.vue`** (via vue-expert) — the full sidebar: brand, grouped nav with icons, collapse toggle, and the relocated `LanguageSwitcher` + `ProfileMenu` at the bottom. Emits the same events App.vue already listens for.
3. **Rewrite `App.vue`** (via vue-expert) — replace `header.top-nav` with `<Sidebar>`, restructure the layout to a row, relocate `<FilterBar>` into the content region, add the `:root` design tokens to the unscoped `<style>`, and update the shared layout classes.
4. **Fix dropdowns** in `LanguageSwitcher.vue` and `ProfileMenu.vue` (via vue-expert) — open **upward** from the sidebar bottom instead of downward.
5. **Add responsive + collapse behavior** (via vue-expert, in `Sidebar.vue`/`App.vue`) — collapse toggle with `localStorage` persistence, and the mobile drawer + overlay + hamburger.
6. **Verify** in the browser with Playwright MCP (see *Verification*).

## Design Tokens

Add this `:root` block at the **top** of App.vue's unscoped `<style>`. Values are derived from the existing palette so nothing shifts unintentionally, then reused across the sidebar and (where low-risk) the existing shared classes.

```css
:root {
  /* Surfaces & borders */
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-hover: #f1f5f9;

  /* Text */
  --color-text: #0f172a;
  --color-text-body: #334155;
  --color-text-secondary: #64748b;
  --color-text-muted: #475569;

  /* Brand & status */
  --color-primary: #2563eb;
  --color-primary-soft: #eff6ff;
  --color-success: #059669;
  --color-warning: #ea580c;
  --color-danger: #dc2626;

  /* Spacing scale (0.25rem step) */
  --space-1: 0.25rem;  --space-2: 0.5rem;  --space-3: 0.75rem;
  --space-4: 1rem;     --space-5: 1.25rem; --space-6: 1.5rem;
  --space-8: 2rem;

  /* Radii */
  --radius-sm: 6px;  --radius-md: 8px;  --radius-lg: 10px;

  /* Sidebar shell */
  --sidebar-width: 260px;
  --sidebar-width-collapsed: 72px;
  --topbar-height: 56px; /* mobile top bar */
}
```

Prefer these tokens for all new sidebar CSS. Migrating existing shared classes (`.card`, `.stat-card`, `.badge`, table styles) onto the tokens is encouraged where obvious, but keep the redesign focused on layout — a full token migration of every rule is optional.

## Sidebar Layout & Markup

Target structure for `Sidebar.vue` (rendered by App.vue as the first child of `.app`):

```html
<aside class="sidebar" :class="{ collapsed: isCollapsed, open: isMobileOpen }">
  <div class="sidebar-brand">
    <h1>{{ t('nav.companyName') }}</h1>
    <span class="subtitle" v-show="!isCollapsed">{{ t('nav.subtitle') }}</span>
    <button class="collapse-toggle" @click="toggleCollapse" :aria-label="..."> … </button>
  </div>

  <nav class="sidebar-nav">
    <div class="nav-section" v-for="section in sections" :key="section.key">
      <p class="nav-section-label" v-show="!isCollapsed">{{ t(section.labelKey) }}</p>
      <router-link
        v-for="link in section.links" :key="link.to"
        :to="link.to" class="nav-link"
        :class="{ active: $route.path === link.to }" :title="t(link.labelKey)">
        <span class="nav-icon" v-html="link.icon"></span>
        <span class="nav-label" v-show="!isCollapsed">{{ t(link.labelKey) }}</span>
      </router-link>
    </div>
  </nav>

  <div class="sidebar-footer">
    <LanguageSwitcher />
    <ProfileMenu @show-profile-details="$emit('show-profile-details')"
                 @show-tasks="$emit('show-tasks')" />
  </div>
</aside>
```

Key CSS (uses the tokens):

```css
.app { display: flex; flex-direction: row; min-height: 100vh; }

.sidebar {
  width: var(--sidebar-width);
  flex-shrink: 0;
  height: 100vh;
  position: sticky;
  top: 0;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);   /* was top-nav border-bottom */
  display: flex;
  flex-direction: column;
  transition: width 0.2s ease;
}
.sidebar.collapsed { width: var(--sidebar-width-collapsed); }

.sidebar-nav { flex: 1; overflow-y: auto; padding: var(--space-2); }
.sidebar-footer { border-top: 1px solid var(--color-border); padding: var(--space-3); }

.nav-section-label {
  font-size: 0.7rem; font-weight: 600; text-transform: uppercase;
  letter-spacing: 0.05em; color: var(--color-text-secondary);
  padding: var(--space-3) var(--space-3) var(--space-1);
}
.nav-link {
  display: flex; align-items: center; gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  color: var(--color-text-secondary);
  text-decoration: none; font-weight: 500; font-size: 0.938rem;
  border-radius: var(--radius-sm);
  position: relative; transition: all 0.15s ease;
}
.nav-link:hover  { color: var(--color-text); background: var(--color-hover); }
.nav-link.active { color: var(--color-primary); background: var(--color-primary-soft); }
.nav-link.active::before {   /* LEFT indicator bar (replaces old bottom ::after) */
  content: ''; position: absolute; left: 0; top: 50%; transform: translateY(-50%);
  width: 3px; height: 60%; border-radius: 0 3px 3px 0; background: var(--color-primary);
}
.nav-icon { width: 20px; height: 20px; flex-shrink: 0; display: inline-flex; }

/* content region */
.main { flex: 1; min-width: 0; display: flex; flex-direction: column; }
.main-content { flex: 1; width: 100%; max-width: 1600px; margin: 0 auto; padding: var(--space-6) var(--space-8); }
```

In `App.vue`, `<FilterBar>` moves inside `.main`, above `.main-content` (or at the top of it). Remove the old `.top-nav`, `.nav-container`, and horizontal `.nav-tabs` rules.

## Navigation Structure

Six existing routes, grouped into two labeled sections, each link with an inline SVG icon. **Preserve i18n** — every label goes through `t()`.

| Section (label key) | Route | i18n label key | Icon (suggested) |
|---|---|---|---|
| Operations (`nav.sectionOperations`) | `/` | `nav.overview` | grid / dashboard |
| | `/inventory` | `nav.inventory` | box / package |
| | `/orders` | `nav.orders` | clipboard / list |
| Analytics (`nav.sectionAnalytics`) | `/spending` | `nav.finance` | dollar / wallet |
| | `/demand` | `nav.demandForecast` | trending-up |
| | `/reports` | `nav.reports` | bar-chart |

**Locale keys to add** (direct edit of `client/src/locales/en.js` and `ja.js`) — the `nav.*` object already exists; append:

```js
// en.js  → nav: { … }
reports: 'Reports',
sectionOperations: 'Operations',
sectionAnalytics: 'Analytics',
```
```js
// ja.js  → nav: { … }
reports: 'レポート',
sectionOperations: '運用',
sectionAnalytics: '分析',
```

This also **fixes the pre-existing bug** where App.vue hard-codes the `Reports` label instead of using i18n. Define nav links as data (a `sections` array) in `Sidebar.vue` rather than repeating markup per link. Use inline SVG strings (24×24, `stroke="currentColor"`, `fill="none"`) so icons inherit the link color.

## Collapsible & Responsive Behavior

**Collapse (desktop):**
- A toggle button in `.sidebar-brand` flips `isCollapsed`.
- Collapsed: `--sidebar-width-collapsed`, labels + section headings + subtitle hidden (`v-show="!isCollapsed"`), icons centered; each link keeps a `:title` for a native tooltip.
- **Persist** to `localStorage` under key `sidebar-collapsed`, mirroring the `app-locale` pattern in `composables/useI18n.js`. Read the initial value when setting up the ref.

**Responsive (mobile) — the app's first `@media` breakpoint:**

```css
@media (max-width: 1024px) {
  .sidebar {
    position: fixed; left: 0; top: 0; z-index: 200;
    transform: translateX(-100%);           /* off-canvas by default */
    transition: transform 0.2s ease;
  }
  .sidebar.open { transform: translateX(0); }
  .mobile-topbar { display: flex; height: var(--topbar-height); }
  .sidebar-overlay.show { display: block; }
  .main-content { padding: var(--space-4); }
}
```
- Add a slim `.mobile-topbar` (hidden ≥1024px) with a hamburger button that sets `isMobileOpen = true`.
- Add a `.sidebar-overlay` (translucent backdrop) that closes the drawer on click.
- Close the drawer automatically on route change / nav-link click.

## Component Dropdown Fixes

`LanguageSwitcher.vue` and `ProfileMenu.vue` currently position their `.dropdown-menu` with `top: calc(100% + 0.5rem); right: 0;` — correct for a top bar, wrong for the sidebar footer (it would open downward and clip off-screen). Change both (via vue-expert) to open **upward and aligned to the sidebar edge**:

```css
.dropdown-menu {
  bottom: calc(100% + 0.5rem);   /* was: top: calc(100% + 0.5rem) */
  left: 0;                        /* was: right: 0 (align to sidebar's left edge) */
  /* keep z-index: 1000 */
}
```
Verify the `ProfileMenu` dropdown's `min-width: 280px` still fits — if it overflows a collapsed sidebar, anchor it to the viewport-left of the footer rather than the button.

## Verification

Drive the running app with Playwright MCP against `http://localhost:3000`:

1. `browser_navigate` to `/`, then `browser_snapshot` — confirm the sidebar renders on the left with both sections and icons, and no top nav remains.
2. Click each of the 6 nav links — confirm routing works and the active link shows the **left** indicator bar.
3. Toggle collapse — confirm labels hide and only icons show; reload the page and confirm the collapsed state **persisted** (localStorage).
4. `browser_resize` to a width < 1024px — confirm the sidebar hides, the hamburger appears, opening shows the drawer + overlay, and clicking a link or the overlay closes it.
5. Open `LanguageSwitcher` and `ProfileMenu` from the footer — confirm both dropdowns open **upward** and are fully visible (not clipped).
6. `browser_console_messages` — confirm no errors. Confirm `FilterBar` still filters data in its new location.
7. `browser_take_screenshot` before/after for a visual record.

## Best Practices

1. **Always delegate `.vue` edits to `vue-expert`** — App.vue, Sidebar.vue, LanguageSwitcher.vue, ProfileMenu.vue. Never edit them directly.
2. **Tokens first** — add `:root` before restyling, and reference tokens (`var(--…)`) instead of new hex literals.
3. **Preserve behavior** — keep the exact events App.vue expects (`show-profile-details`, `show-tasks`) and the `FilterBar` / `router-view` wiring intact.
4. **Keep everything i18n** — no hard-coded labels; add locale keys to both `en.js` and `ja.js`.
5. **Data-drive the nav** — one `sections` array, not repeated per-link markup.
6. **Extract the sidebar** into its own component to keep App.vue's template under the repo's >100-line extraction guideline.
7. **Verify in the browser** — the redesign is not done until Playwright confirms it.

## Key Reminders

- **`.vue` file? → `vue-expert`.** This is mandatory, not optional.
- **Active indicator** moves from a bottom `::after` bar to a **left `::before` bar**.
- **Dropdowns open upward** from the sidebar footer, not downward.
- **Collapse state persists** in `localStorage` (`sidebar-collapsed`), like `app-locale` does.
- **`nav.reports`** must become an i18n key — fix the hard-coded "Reports" label while you're here.
- **First media query in the app** — introduce the `@media (max-width: 1024px)` drawer behavior from scratch.
- **No new dependencies** — inline SVG icons only.
