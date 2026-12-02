# Design System Specification — Track The Crack

> **Branch:** `ui-redesign`  
> **Target Stylesheet:** `css/style.css` (shared foundation to replace legacy `style.css`)  
> **Baseline Reference:** [ARCHITECTURE.md](file:///c:/Projects/hacksagon2025--trackthecrack-/ARCHITECTURE.md)  
> **Scope:** Design system tokens, shared component styles, and mobile-first responsive specifications derived from the 5 Stitch UI mockups (Home, Live Hazard Map, Report Hazard, Sign Up/Login, About Us). No HTML, CSS, or JS files have been edited yet.

---

## 1. Design Direction & Visual Unification

The redesign replaces the legacy fixed `240px` sidebar (`#123458`), beige `#d4c9be` canvas, and unstyled map/auth shells documented in [ARCHITECTURE.md](file:///c:/Projects/hacksagon2025--trackthecrack-/ARCHITECTURE.md) with a unified, civic-tech visual system inspired by the 5 Stitch mockups:

- **Authority & Trust (Slate Navy):** Deep slate-navy surfaces (`#0B162C` and `#0F172A`) ground the dark blueprint hero sections (About Us, Auth split panel), footer, active filter controls, and primary typography.
- **Clarity & Scannability (Off-White Surfaces):** Crisp `#F8FAFC` page canvas and `#FFFFFF` elevated cards with `#E2E8F0` hairline borders create clean separation for dense civic data, forms, and map sidebars.
- **Urgency & Action (Safety Amber):** `#F59E0B` serves as the unified primary CTA and active-navigation highlight across all 5 pages. Dark `#0F172A` text on `#F59E0B` maintains WCAG AAA contrast (`> 9:1`), avoiding low-contrast white-on-amber buttons.
- **Palette Unification Across Mockups:** In the Stitch mockups, Home, Auth, and About Us use Slate Navy + Safety Amber, whereas Live Hazard Map and Report Hazard use deep teal (`#0F766E`) for primary buttons and active pills. For production consistency, **all 5 pages standardize primary CTAs and active navigation states on Slate Navy + Safety Amber**, reserving teal/emerald strictly for **Verified / Resolved / Fixed** status badges.

---

## 2. CSS Custom Properties (`:root` Variables)

Place these tokens at the top of `css/style.css` so every page and page-specific stylesheet (`index.css`, `report.css`, `hazardmap.css`, `aboutus.css`, `signup.css`) consumes a single source of truth.

```css
:root {
  /* ==========================================================================
     1. COLOR PALETTE
     ========================================================================== */

  /* --- Slate Navy (Brand, Dark Surfaces, Primary Text) --- */
  --color-navy-950: #0B162C;       /* Dark hero, auth panel, global footer */
  --color-navy-900: #0F172A;       /* Primary headings, active pills, dark CTAs */
  --color-navy-800: #1E293B;       /* Dark elevated surfaces, secondary headings */
  --color-slate-700: #334155;      /* Strong body text, nav links */
  --color-slate-600: #475569;      /* Secondary body text */
  --color-slate-500: #64748B;      /* Muted metadata, timestamps, placeholders */
  --color-slate-400: #94A3B8;      /* Subtle icons, disabled labels */

  /* --- Off-White Surfaces & Borders --- */
  --color-bg-canvas: #F8FAFC;      /* Main page background */
  --color-surface: #FFFFFF;        /* Primary card, navbar, and form surface */
  --color-surface-subtle: #F1F5F9; /* Segmented track, neutral chip, metric tile */
  --color-surface-hover: #F8FAFC;  /* Subtle row/card hover fill */
  --color-surface-dark-card: rgba(255, 255, 255, 0.05); /* Translucent card on navy-950 */
  --color-border: #E2E8F0;         /* Default 1px card & input border */
  --color-border-strong: #CBD5E1;  /* Hover/emphasized input border */
  --color-border-dark: rgba(255, 255, 255, 0.12); /* Hairline on dark navy surfaces */

  /* --- Safety Amber (Primary Brand Accent & CTAs) --- */
  --color-amber-500: #F59E0B;      /* Primary CTA fill, active nav underline, pin badge */
  --color-amber-600: #D97706;      /* Primary CTA hover */
  --color-amber-700: #B45309;      /* Primary CTA active/pressed */
  --color-amber-100: #FEF3C7;      /* Soft amber tint (icon tile, subtle badge) */
  --color-amber-50: #FFFBEB;       /* Proximity alert banner background */
  --color-amber-border: #FDE68A;   /* Proximity alert banner border */
  --color-on-amber: #0F172A;       /* High-contrast text/icon on Safety Amber */

  /* --- Semantic Status & Severity Badges --- */
  /* Reported / Pending / Moderate Severity / Pothole */
  --badge-amber-bg: #FEF3C7;
  --badge-amber-text: #92400E;
  --badge-amber-dot: #D97706;
  --badge-amber-border: #FDE68A;

  /* In Progress / Flooded Road */
  --badge-blue-bg: #DBEAFE;
  --badge-blue-text: #1D4ED8;
  --badge-blue-dot: #2563EB;
  --badge-blue-border: #BFDBFE;

  /* Verified (Community / Inspector Confirmed) */
  --badge-teal-bg: #CCFBF1;
  --badge-teal-text: #0F766E;
  --badge-teal-dot: #0D9488;
  --badge-teal-border: #99F6E4;

  /* Resolved / Fixed */
  --badge-green-bg: #DCFCE7;
  --badge-green-text: #15803D;
  --badge-green-dot: #16A34A;
  --badge-green-border: #BBF7D0;

  /* High Severity / Open Manhole / Error / Destructive */
  --badge-red-bg: #FEE2E2;
  --badge-red-text: #B91C1C;
  --badge-red-dot: #DC2626;
  --badge-red-border: #FECACA;

  /* Low Severity / Neutral */
  --badge-neutral-bg: #F1F5F9;
  --badge-neutral-text: #475569;
  --badge-neutral-dot: #64748B;
  --badge-neutral-border: #E2E8F0;

  /* ==========================================================================
     2. TYPOGRAPHY SCALE
     ========================================================================== */
  --font-sans: 'Plus Jakarta Sans', 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;

  --text-xs: 0.75rem;      /* 12px — badges, timestamps, form hints */
  --text-sm: 0.875rem;     /* 14px — body secondary, nav links, buttons */
  --text-base: 1rem;       /* 16px — base body, form inputs (prevents iOS zoom) */
  --text-lg: 1.125rem;     /* 18px — lead copy, card titles */
  --text-xl: 1.25rem;      /* 20px — section subheadings */
  --text-2xl: 1.5rem;      /* 24px — page titles (mobile), modal headings */
  --text-3xl: clamp(1.75rem, 3vw, 2.25rem);     /* 28px–36px — section headings, KPI stats */
  --text-display: clamp(2rem, 4.5vw, 3.25rem);  /* 32px–52px — hero headline */

  --weight-regular: 400;
  --weight-medium: 500;
  --weight-semibold: 600;
  --weight-bold: 700;
  --weight-extrabold: 800;

  --leading-tight: 1.15;
  --leading-snug: 1.3;
  --leading-normal: 1.5;
  --leading-relaxed: 1.65;

  --tracking-tight: -0.025em;
  --tracking-normal: 0em;
  --tracking-wide: 0.04em;

  /* ==========================================================================
     3. SPACING & LAYOUT SCALE (4px / 8px Rhythm)
     ========================================================================== */
  --space-1: 0.25rem;   /* 4px */
  --space-2: 0.5rem;    /* 8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.25rem;   /* 20px */
  --space-6: 1.5rem;    /* 24px */
  --space-8: 2rem;      /* 32px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */
  --space-16: 4rem;     /* 64px */
  --space-20: 5rem;     /* 80px */

  --navbar-height: 64px;
  --container-max: 1200px;
  --container-narrow: 1080px;
  --map-sidebar-width: 400px;
  --touch-min: 44px;

  /* ==========================================================================
     4. SHADOWS & ELEVATION
     ========================================================================== */
  --shadow-xs: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.08), 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-md: 0 4px 12px -2px rgba(15, 23, 42, 0.08), 0 2px 4px -1px rgba(15, 23, 42, 0.04);
  --shadow-lg: 0 16px 32px -8px rgba(15, 23, 42, 0.14), 0 4px 12px -2px rgba(15, 23, 42, 0.06);
  --shadow-card-hover: 0 10px 24px -4px rgba(15, 23, 42, 0.10), 0 2px 6px rgba(15, 23, 42, 0.05);
  --shadow-amber: 0 4px 14px rgba(245, 158, 11, 0.30);
  --shadow-focus: 0 0 0 3px rgba(245, 158, 11, 0.35);

  /* ==========================================================================
     5. BORDER RADII
     ========================================================================== */
  --radius-xs: 6px;     /* Badges, small icon tiles */
  --radius-sm: 8px;     /* Inputs, small buttons, thumbnails */
  --radius-md: 12px;    /* Hazard cards, segmented controls, alerts */
  --radius-lg: 16px;    /* Feature cards, form containers, auth card */
  --radius-xl: 20px;    /* Hero panels, bottom sheets */
  --radius-full: 9999px;/* Pills, chips, avatars, map markers */

  /* ==========================================================================
     6. MOTION & Z-INDEX LAYERS
     ========================================================================== */
  --transition-fast: 150ms ease;
  --transition-base: 200ms ease;
  --transition-drawer: 260ms cubic-bezier(0.22, 1, 0.36, 1);

  --z-base: 1;
  --z-sticky: 100;
  --z-map-overlay: 400;
  --z-navbar: 900;
  --z-backdrop: 950;
  --z-drawer: 1000;
  --z-toast: 1100;
}
```

### Typography & Surface Rules

- **Tabular Numerals:** Apply `font-variant-numeric: tabular-nums;` to KPI cards (`14,284`, `94.6%`), vote/verification counters, distances (`320 ft`, `0.2 mi`), and timestamps.
- **Monospace Metadata:** Apply `font-family: var(--font-mono);` to GPS coordinate chips (`41.8843° N, 87.6474° W`), ticket IDs (`#TTC-4821`), and character counters (`0 / 280`).
- **Blueprint Grid Surface (`.blueprint-grid-bg`):** Used on the dark Slate Navy hero band in `aboutus.html` and the left brand panel in `signup.html`:
  ```css
  .blueprint-grid-bg {
    background-color: var(--color-navy-950);
    background-image:
      linear-gradient(to right, rgba(255, 255, 255, 0.04) 1px, transparent 1px),
      linear-gradient(to bottom, rgba(255, 255, 255, 0.04) 1px, transparent 1px);
    background-size: 40px 40px;
  }
  ```

---

## 3. Shared Component Styles (`css/style.css`)

All shared layout primitives and interactive components live in `css/style.css` so no page duplicates navigation, button, card, input, or badge styles.

### 3.1 Base Reset & Accessibility Utilities

```css
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-size: 16px;
  -webkit-text-size-adjust: 100%;
  overflow-x: clip;
}

body {
  min-height: 100vh;
  background-color: var(--color-bg-canvas);
  color: var(--color-navy-900);
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  -webkit-font-smoothing: antialiased;
  overflow-x: clip;
  display: flex;
  flex-direction: column;
}

body.nav-open {
  overflow: hidden;
}

img, svg {
  display: block;
  max-width: 100%;
}

button, input, select, textarea {
  font: inherit;
  color: inherit;
}

:focus-visible {
  outline: none;
  box-shadow: var(--shadow-focus);
}

.container {
  width: 100%;
  max-width: var(--container-max);
  margin-inline: auto;
  padding-inline: var(--space-4);
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

### 3.2 Responsive Top Navbar & Mobile Hamburger Drawer

Replaces the legacy fixed `240px` left sidebar across **all 5 pages** (`index.html`, `maps.html`, `Report.html`, `aboutus.html`, `signup.html`).

- **Desktop (`>= 768px` / `1280px`):** Sticky `64px` white top bar (`.site-header`) with brand mark on the left, horizontal text links in the center (active route indicated by a `2px` Safety Amber bottom bar + `--color-navy-900` semibold label), and auth / primary action buttons on the right.
- **Mobile (`< 768px`):** Brand mark on the left + `44px × 44px` hamburger toggle (`.nav-toggle`) on the right. Center links and desktop action buttons collapse into `.mobile-drawer` (`width: min(85vw, 320px)`), sliding in from the right over a dimmed `.nav-backdrop` (`rgba(11, 22, 44, 0.55)`).
- **Accessibility & JS Contract:** `.nav-toggle` manages `aria-expanded="true|false"` and `aria-controls="mobile-drawer"`; opening adds `.is-open` to `.mobile-drawer` + `.nav-backdrop` and `.nav-open` to `body`. Pressing `Escape` or clicking the backdrop closes the drawer.

```css
.site-header {
  position: sticky;
  top: 0;
  z-index: var(--z-navbar);
  height: var(--navbar-height);
  background: rgba(255, 255, 255, 0.96);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--color-border);
}

.navbar {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-4);
}

.nav-brand {
  display: inline-flex;
  align-items: center;
  gap: var(--space-3);
  text-decoration: none;
  color: var(--color-navy-900);
  font-weight: var(--weight-extrabold);
  font-size: var(--text-lg);
  letter-spacing: var(--tracking-tight);
  min-height: var(--touch-min);
  flex-shrink: 0;
}

.nav-brand-icon {
  width: 36px;
  height: 36px;
  border-radius: var(--radius-sm);
  background: var(--color-amber-500);
  color: var(--color-on-amber);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-shadow: var(--shadow-xs);
}

.nav-links {
  display: none; /* Shown >= 768px */
  list-style: none;
  align-items: center;
  gap: var(--space-6);
}

.nav-link {
  position: relative;
  display: inline-flex;
  align-items: center;
  min-height: var(--touch-min);
  padding-inline: var(--space-1);
  color: var(--color-slate-600);
  text-decoration: none;
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  white-space: nowrap;
  transition: color var(--transition-fast);
}

.nav-link:hover {
  color: var(--color-navy-900);
}

.nav-link.is-active {
  color: var(--color-navy-900);
}

.nav-link.is-active::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: 6px;
  height: 2.5px;
  border-radius: var(--radius-full);
  background: var(--color-amber-500);
}

.nav-actions {
  display: none; /* Shown >= 768px */
  align-items: center;
  gap: var(--space-3);
}

.nav-toggle {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: var(--touch-min);
  height: var(--touch-min);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: var(--color-surface);
  color: var(--color-navy-900);
  cursor: pointer;
  transition: background-color var(--transition-fast), border-color var(--transition-fast);
}

.nav-toggle:hover {
  background: var(--color-surface-subtle);
  border-color: var(--color-border-strong);
}

/* Mobile Slide-Over Drawer */
.nav-backdrop {
  position: fixed;
  inset: 0;
  z-index: var(--z-backdrop);
  background: rgba(11, 22, 44, 0.55);
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--transition-base);
}

.nav-backdrop.is-open {
  opacity: 1;
  pointer-events: auto;
}

.mobile-drawer {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  z-index: var(--z-drawer);
  width: min(85vw, 320px);
  background: var(--color-surface);
  border-left: 1px solid var(--color-border);
  box-shadow: var(--shadow-lg);
  padding: var(--space-4);
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
  transform: translateX(100%);
  transition: transform var(--transition-drawer);
}

.mobile-drawer.is-open {
  transform: translateX(0);
}

.mobile-drawer-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: var(--space-3);
  border-bottom: 1px solid var(--color-border);
}

.mobile-drawer-links {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.mobile-drawer-link {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 48px;
  padding: var(--space-3) var(--space-4);
  border-radius: var(--radius-md);
  color: var(--color-slate-700);
  text-decoration: none;
  font-weight: var(--weight-semibold);
  transition: background-color var(--transition-fast), color var(--transition-fast);
}

.mobile-drawer-link:hover {
  background: var(--color-surface-subtle);
  color: var(--color-navy-900);
}

.mobile-drawer-link.is-active {
  background: var(--color-amber-50);
  color: var(--color-navy-900);
  border: 1px solid var(--color-amber-border);
}

.mobile-drawer-footer {
  margin-top: auto;
  padding-top: var(--space-4);
  border-top: 1px solid var(--color-border);
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
}

/* Global Dark Footer */
.site-footer {
  margin-top: auto;
  background: var(--color-navy-950);
  color: var(--color-slate-400);
  border-top: 1px solid var(--color-border-dark);
  padding-block: var(--space-6);
  font-size: var(--text-sm);
}
```

### 3.3 Buttons

Every interactive button guarantees a minimum `44px` touch target height (`min-height: var(--touch-min)`). Primary action buttons use Safety Amber (`.btn-primary`) or Slate Navy (`.btn-dark`).

| Class | Role | Background / Border | Text Color | Usage Examples |
| --- | --- | --- | --- | --- |
| `.btn-primary` | Primary CTA | `--color-amber-500` (hover `-600`) | `--color-on-amber` (`#0F172A`) | "Report a Road Hazard", "Create Account", "Submit Hazard Report" |
| `.btn-dark` | Secondary High-Emphasis | `--color-navy-900` (hover `-800`) | `#FFFFFF` | Navbar "Login / Sign Up", "Verify (18)", active solid controls |
| `.btn-secondary` | Neutral / Outlined | `#FFFFFF` / `1px solid --color-border-strong` | `--color-navy-900` | "Explore Live Map", "Directions", "Continue with Google", "Replace Photo" |
| `.btn-ghost` | Low-Emphasis / Utility | `transparent` (hover `--color-surface-subtle`) | `--color-slate-700` | "Back to Map", "Use My Current Location", dismiss/close |
| `.btn-danger-ghost` | Destructive Text Action | `transparent` (hover `--badge-red-bg`) | `--badge-red-text` | "Remove" uploaded photo |
| `.btn-icon` | Square Icon Control | `44px × 44px`, `--radius-sm` | `--color-slate-700` | Hamburger menu, password toggle, alert dismiss, map zoom/locate |

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  min-height: var(--touch-min);
  padding: 10px 18px;
  border-radius: var(--radius-sm);
  border: 1px solid transparent;
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  line-height: 1.2;
  text-decoration: none;
  cursor: pointer;
  white-space: nowrap;
  transition: background-color var(--transition-fast), border-color var(--transition-fast),
              color var(--transition-fast), transform var(--transition-fast), box-shadow var(--transition-fast);
}

.btn:active:not(:disabled) {
  transform: translateY(1px);
}

.btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.btn-primary {
  background: var(--color-amber-500);
  color: var(--color-on-amber);
  box-shadow: var(--shadow-amber);
}
.btn-primary:hover:not(:disabled) {
  background: var(--color-amber-600);
}

.btn-dark {
  background: var(--color-navy-900);
  color: #FFFFFF;
}
.btn-dark:hover:not(:disabled) {
  background: var(--color-navy-800);
}

.btn-secondary {
  background: var(--color-surface);
  color: var(--color-navy-900);
  border-color: var(--color-border-strong);
}
.btn-secondary:hover:not(:disabled) {
  background: var(--color-surface-subtle);
}

.btn-ghost {
  background: transparent;
  color: var(--color-slate-700);
}
.btn-ghost:hover:not(:disabled) {
  background: var(--color-surface-subtle);
  color: var(--color-navy-900);
}

.btn-danger-ghost {
  background: transparent;
  color: var(--badge-red-text);
}
.btn-danger-ghost:hover:not(:disabled) {
  background: var(--badge-red-bg);
}

.btn-icon {
  width: var(--touch-min);
  height: var(--touch-min);
  padding: 0;
  flex-shrink: 0;
}

.btn-lg {
  min-height: 48px;
  padding: 12px 24px;
  font-size: var(--text-base);
}

.btn-pill {
  border-radius: var(--radius-full);
}

.btn-block {
  width: 100%;
}
```

### 3.4 Cards

Unified card containers replace the disconnected `.report-card`, `.container`, and `.footer-container` blocks:

- **`.card`:** White surface, `1px solid var(--color-border)`, `--radius-lg` (`16px`), `--shadow-sm`.
- **`.card-interactive`:** Adds hover border highlight (`--color-border-strong`), subtle lift (`translateY(-2px)`), and `--shadow-card-hover`; `.is-selected` applies a `2px` `--color-navy-900` / `--color-amber-500` ring (used on selected map sidebar items).
- **`.card-dark`:** Translucent card (`--color-surface-dark-card`, `--color-border-dark`) for stats inside `.blueprint-grid-bg` dark sections (About Us impact panel).
- **`.metric-card`:** KPI card (`14,284`, `94.6%`, `318`, `18.4h`) using `--text-3xl`, `--weight-extrabold`, `tabular-nums`, and `--text-xs` muted label.
- **`.hazard-card`:** Supports both the **Home feed / Live Map sidebar** (horizontal flex: `72px × 72px` thumbnail or category icon tile + title/distance + subtitle + badge row + vote/solve action row) and **Map popup preview** (full-bleed top image + overlay severity badge + ticket metadata + Verify/Directions actions).
- **`.accordion-card`:** White bordered container for FAQ items with a `48px+` clickable `<button>` header and rotating chevron.

```css
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  padding: var(--space-5);
  min-width: 0;
}

.card-compact {
  border-radius: var(--radius-md);
  padding: var(--space-4);
}

.card-interactive {
  transition: transform var(--transition-fast), box-shadow var(--transition-fast), border-color var(--transition-fast);
}

.card-interactive:hover {
  transform: translateY(-2px);
  border-color: var(--color-border-strong);
  box-shadow: var(--shadow-card-hover);
}

.card-interactive.is-selected {
  border-color: var(--color-amber-500);
  box-shadow: 0 0 0 2px rgba(245, 158, 11, 0.25);
}

.card-dark {
  background: var(--color-surface-dark-card);
  border: 1px solid var(--color-border-dark);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  color: #FFFFFF;
}

.metric-card-value {
  font-size: var(--text-3xl);
  font-weight: var(--weight-extrabold);
  line-height: var(--leading-tight);
  letter-spacing: var(--tracking-tight);
  font-variant-numeric: tabular-nums;
  color: var(--color-navy-900);
}

.metric-card-label {
  margin-top: var(--space-1);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  color: var(--color-slate-500);
}
```

### 3.5 Form Inputs, Segmented Controls, Filter Chips & Upload Dropzone

All inputs enforce `min-height: 44px` and `font-size: 16px` (`var(--text-base)`) on mobile to prevent automatic viewport zooming on iOS Safari.

- **Text Inputs / Selects / Textareas (`.form-input`, `.form-select`, `.form-textarea`):** White background, `1px solid var(--color-border-strong)`, `--radius-sm` (`8px`), `--shadow-focus` + `--color-amber-500` border on `:focus`.
- **Search Pill (`.search-field`):** Rounded pill (`--radius-full`) for the Home feed search bar and Live Map floating search overlay, with leading magnifying glass icon and `44px` submit/clear button.
- **Segmented Control (`.segmented-control`):** Pill container (`--color-surface-subtle`, `padding: 4px`, `--radius-md`) for:
  1. Auth toggle (`Log In` / `Sign Up`) — active segment gets white bg + `--shadow-xs` + `--color-navy-900`.
  2. Severity selector (`Low` / `Moderate` / `High Severity`) — active segment highlights using semantic severity tint (`--badge-neutral-bg`, `--badge-amber-bg`, or `--badge-red-bg`).
- **Filter & Category Chips (`.chip-group`, `.chip`):** Wrap-friendly horizontal pills (`min-height: 44px` on mobile, `min-height: 36px` on pointer-fine desktop) for map category filters (`All Hazards`, `Potholes`, `Flooded Roads`, `Open Manholes`) and Report Hazard category selection.
- **Photo Upload Dropzone (`.upload-dropzone`):** Replaces the broken `display: none` `#photo` rule noted in `ARCHITECTURE.md` with a clean dashed dropzone (`2px dashed var(--color-border-strong)`), preview thumbnail, visible filename (`#file-name`), and a `44px` `<label for="photo" class="btn btn-secondary">` trigger that keeps `#photo` keyboard-accessible via `.sr-only` rather than `display: none`.

```css
.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.form-label-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
}

.form-label {
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  color: var(--color-navy-900);
}

.form-hint {
  font-size: var(--text-xs);
  color: var(--color-slate-500);
}

.form-input,
.form-select,
.form-textarea {
  width: 100%;
  min-height: var(--touch-min);
  padding: 10px 14px;
  background: var(--color-surface);
  border: 1px solid var(--color-border-strong);
  border-radius: var(--radius-sm);
  font-size: var(--text-base);
  color: var(--color-navy-900);
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: var(--color-slate-400);
}

.form-input:focus,
.form-select:focus,
.form-textarea:focus {
  outline: none;
  border-color: var(--color-amber-500);
  box-shadow: var(--shadow-focus);
}

.form-textarea {
  min-height: 112px;
  resize: vertical;
  line-height: var(--leading-normal);
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-wrapper .form-input.has-leading-icon {
  padding-left: 42px;
}

.input-wrapper .form-input.has-trailing-btn {
  padding-right: 48px;
}

.input-leading-icon {
  position: absolute;
  left: 14px;
  color: var(--color-slate-400);
  pointer-events: none;
}

.input-trailing-btn {
  position: absolute;
  right: 2px;
}

/* Segmented Control (Auth Toggle & Severity Level) */
.segmented-control {
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  gap: var(--space-1);
  padding: 4px;
  background: var(--color-surface-subtle);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
}

.segmented-option {
  min-height: 40px;
  padding: 8px 12px;
  border: 0;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--color-slate-600);
  font-size: var(--text-sm);
  font-weight: var(--weight-semibold);
  cursor: pointer;
  transition: background-color var(--transition-fast), color var(--transition-fast), box-shadow var(--transition-fast);
}

.segmented-option.is-active {
  background: var(--color-surface);
  color: var(--color-navy-900);
  box-shadow: var(--shadow-xs);
}

.segmented-option.is-active[data-severity="high"] {
  background: var(--badge-red-bg);
  color: var(--badge-red-text);
}

.segmented-option.is-active[data-severity="moderate"] {
  background: var(--badge-amber-bg);
  color: var(--badge-amber-text);
}

/* Filter & Category Chips */
.chip-group {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}

.chip {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  min-height: var(--touch-min);
  padding: 8px 14px;
  border-radius: var(--radius-full);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  color: var(--color-slate-700);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  cursor: pointer;
  transition: background-color var(--transition-fast), border-color var(--transition-fast), color var(--transition-fast);
}

.chip:hover {
  border-color: var(--color-border-strong);
  background: var(--color-surface-subtle);
}

.chip.is-active {
  background: var(--color-navy-900);
  border-color: var(--color-navy-900);
  color: #FFFFFF;
}

/* Upload Dropzone */
.upload-dropzone {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
  padding: var(--space-4);
  border: 2px dashed var(--color-border-strong);
  border-radius: var(--radius-md);
  background: var(--color-bg-canvas);
  transition: border-color var(--transition-fast), background-color var(--transition-fast);
}

.upload-dropzone:hover,
.upload-dropzone.is-dragover {
  border-color: var(--color-amber-500);
  background: var(--color-amber-50);
}
```

### 3.6 Status Pills, Severity Badges & Proximity Alert Banner

| Component Class | Appearance | Semantic Mapping |
| --- | --- | --- |
| `.badge-reported` / `.badge-pending` | Amber tint (`#FEF3C7`) + `#92400E` text + `#D97706` dot | Newly submitted / awaiting triage |
| `.badge-in-progress` | Blue tint (`#DBEAFE`) + `#1D4ED8` text + `#2563EB` dot | Municipal crew dispatched |
| `.badge-verified` | Teal tint (`#CCFBF1`) + `#0F766E` text + `#0D9488` dot | Confirmed by community / inspector |
| `.badge-resolved` / `.badge-fixed` | Green tint (`#DCFCE7`) + `#15803D` text + `#16A34A` dot | Repaired & closed |
| `.badge-severity-high` | Red tint (`#FEE2E2`) + `#B91C1C` text | High severity hazard |
| `.badge-severity-moderate` | Amber tint (`#FEF3C7`) + `#92400E` text | Moderate severity hazard |
| `.badge-severity-low` | Neutral slate (`#F1F5F9`) + `#475569` text | Low severity hazard |
| `.alert-banner` | `#FFFBEB` fill + `1px solid #FDE68A` + amber warning icon | Proximity hazard alert (`2 hazards within 500 ft`) |

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border-radius: var(--radius-full);
  border: 1px solid transparent;
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  line-height: 1.25;
  white-space: nowrap;
}

.badge-dot {
  width: 7px;
  height: 7px;
  border-radius: var(--radius-full);
  flex-shrink: 0;
}

.badge-reported,
.badge-pending,
.badge-severity-moderate {
  background: var(--badge-amber-bg);
  color: var(--badge-amber-text);
  border-color: var(--badge-amber-border);
}
.badge-reported .badge-dot,
.badge-pending .badge-dot { background: var(--badge-amber-dot); }

.badge-in-progress {
  background: var(--badge-blue-bg);
  color: var(--badge-blue-text);
  border-color: var(--badge-blue-border);
}
.badge-in-progress .badge-dot { background: var(--badge-blue-dot); }

.badge-verified {
  background: var(--badge-teal-bg);
  color: var(--badge-teal-text);
  border-color: var(--badge-teal-border);
}
.badge-verified .badge-dot { background: var(--badge-teal-dot); }

.badge-resolved,
.badge-fixed {
  background: var(--badge-green-bg);
  color: var(--badge-green-text);
  border-color: var(--badge-green-border);
}
.badge-resolved .badge-dot,
.badge-fixed .badge-dot { background: var(--badge-green-dot); }

.badge-severity-high {
  background: var(--badge-red-bg);
  color: var(--badge-red-text);
  border-color: var(--badge-red-border);
}

.badge-severity-low {
  background: var(--badge-neutral-bg);
  color: var(--badge-neutral-text);
  border-color: var(--badge-neutral-border);
}

.alert-banner {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  background: var(--color-amber-50);
  border: 1px solid var(--color-amber-border);
  border-radius: var(--radius-md);
  color: var(--badge-amber-text);
  font-size: var(--text-sm);
}
```

---

## 4. Mobile-First Responsive Breakpoints (`375px`, `768px`, `1280px`)

All CSS is written **mobile-first**: base rules target **`375px` viewports** (`< 768px`) with single-column stacking, `100%` fluid containers, and `44px+` touch targets. Progressive `min-width` media queries expand grids and split-screen layouts at tablet and desktop widths.

### 4.1 Breakpoint Ladder

| Tier | Media Query | Target Viewport | Layout Behavior |
| --- | --- | --- | --- |
| **Mobile (Base)** | Default (no query) | `375px` (`320px–767px`) | Single-column flow, hamburger drawer nav, stacked map/list and form panels, `16px` container padding |
| **Tablet** | `@media (min-width: 768px)` | `768px` (`768px–1279px`) | Full horizontal navbar visible (hamburger hidden), 2-column KPI & team grids, compact split map (`340px` sidebar + map), `24px` container padding |
| **Desktop** | `@media (min-width: 1280px)` | `1280px` (`>= 1280px`) | Max-width `1200px` centered sections, 4-column KPI & team grids, 3-column "How it works" cards, full split-screen map (`400px` + `1fr`), 2-column Report & Auth split layouts |

> **Pointer Refinement:** On fine-pointer desktop devices (`@media (min-width: 1024px) and (pointer: fine)`), compact filter `.chip` pills may optionally tighten from `44px` to `36px` height; on all touch devices and `< 1024px` viewports, interactive controls remain **`>= 44px`**.

### 4.2 Zero Horizontal Scroll & Touch Ergonomics Rules

1. **Zero Horizontal Overflow:**
   - Never use `width: 100vw` on sections or maps (on Windows browsers with visible scrollbars, `100vw` exceeds viewport width and triggers horizontal scroll). Use `width: 100%` inside `html, body { overflow-x: clip; }`.
   - Apply `min-width: 0;` to every CSS Grid child and Flex item containing text, search bars, or Leaflet containers.
   - Apply `overflow-wrap: anywhere;` on user-generated report titles, addresses, and descriptions inside `#reports-container` and map popups.
   - Wrap chip rows with `flex-wrap: wrap;` (never uncontained horizontal overflow rows that push parent width).
2. **Touch-Friendly 44px+ Targets:**
   - Minimum `44px × 44px` hit box on: `.nav-toggle`, `.mobile-drawer-link` (`48px`), `.btn`, `.chip` (mobile), `.vote-btn` (`44px × 44px`), `.solved-btn` (`min-height: 44px`), `.segmented-option` (`>= 44px` on mobile), alert dismiss button, FAQ accordion triggers (`min-height: 52px`), and Leaflet custom zoom/locate buttons (`44px × 44px`).
   - Maintain at least `8px` (`var(--space-2)`) gap between adjacent tappable controls (vote up/down, filter chips, hero CTAs).

### 4.3 Page-by-Page Responsive Stacking Matrix

| Page | Mobile (`375px` Base) | Tablet (`768px`) | Desktop (`1280px`) |
| --- | --- | --- | --- |
| **Global Shell** (`all pages`) | Sticky `64px` top bar with brand + `44×44px` hamburger; slide-over `.mobile-drawer` with `48px` links and full-width CTAs | Sticky `64px` navbar displays inline `.nav-links` + compact actions; hamburger hidden | Full `1200px` navbar alignment with Safety Amber active underline & CTA |
| **Home** (`index.html`) | 1-col stacked Hero (`16px` padding, full-width stacked CTA buttons) → Nearby Active Hazards card → `2×2` KPI metric grid → 1-col "How It Works" → stacked `#reports-container` feed cards (`44×44px` vote buttons, `100%` image) | 1-col Hero with side-by-side CTA buttons → `2×2` KPI metric grid → 3-col "How It Works" → horizontal `.report-card` feed items | 2-col asymmetric Hero (`1.05fr 1fr`, `gap: 48px`) → `4-col` KPI grid → `3-col` "How It Works" → clean feed cards (`max-width: 1200px`) |
| **Live Hazard Map** (`maps.html`) | **Vertical stack (no horizontal squeeze):** Top search pill + wrapping filter chips → Interactive Leaflet map (`height: 45vh; min-height: 300px; width: 100%`) with `44×44px` zoom/locate controls → Proximity alert & scrollable nearby hazard list below → Selected hazard opens as full-width bottom sheet (`max-width: 100%`) | Split-screen shell (`height: calc(100vh - var(--navbar-height))`): `340px` scrollable left list panel + `1fr` map canvas; floating detail card anchored bottom-left of map | Full split-screen (`height: calc(100vh - var(--navbar-height))`): `400px` left sidebar + `1fr` Leaflet map; floating top search (`max-width: 440px`), top-right legend pill, bottom preview card (`width: 360px`) |
| **Report Hazard** (`Report.html`) | **1-col stacked form card:** Photo Dropzone (stacked preview + `44px` Replace/Remove buttons) → wrapping Hazard Category chips → 3-col Severity segmented control → Description textarea → Pin Location map (`height: 240px; width: 100%`) + `44px` "Use My Current Location" button → Detected Address input → Full-width `48px` Submit CTA | Centered single/compact form card (`max-width: 720px`) with 2-col photo row and full-width map below | 2-col split card (`max-width: 1080px`, `1.05fr 0.95fr`): Left column (Photo, Category, Severity, Description); Right column (`280px` Pin Map, GPS coordinate chip, Address input, full-width `Submit Hazard Report`) |
| **Sign Up / Login** (`signup.html`) | **Vertical stack:** Compact dark navy brand header (`padding: 24px 16px`, logo + concise headline, feature bullets collapsed/compact) → full-width white Auth Card (`padding: 24px 16px`) with `44px` inputs, `44×44px` password toggle, and full-width `48px` CTA | Centered Auth Card (`max-width: 440px`) over `#F8FAFC` or compact stacked brand banner | **50/50 split-screen (`min-height: calc(100vh - var(--navbar-height))`):** Left `.blueprint-grid-bg` dark navy panel (brand, value props, `12,480+` stat footer); Right centered white Auth Card (`max-width: 440px`) |
| **About Us** (`aboutus.html`) | **1-col stack:** Dark navy hero copy + category pills + Community Impact stat card stacked below → 1-col Team Tech Titans cards → wrapping Core Tech Stack pills → full-width FAQ accordions (`>= 52px` headers) | Dark navy hero stacked/2-col → **2×2** Team Tech Titans grid → horizontal Tech Stack bar → FAQ accordions | **2-col dark navy hero** (`1.3fr 0.8fr`) → **4-col** Team Tech Titans grid → single-row Tech Stack card → `max-width: 900px` FAQ accordions |

### 4.4 Reference Responsive CSS Skeleton for `css/style.css`

```css
/* Mobile Base (< 768px) */
.split-map-layout {
  display: flex;
  flex-direction: column;
  width: 100%;
}

.split-map-canvas {
  order: -1;               /* Map appears above the list on mobile for immediate spatial context */
  width: 100%;
  height: 45vh;
  min-height: 300px;
  position: relative;
}

.split-map-panel {
  width: 100%;
  padding: var(--space-4);
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.split-form-grid,
.split-auth-layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-6);
}

/* Tablet (>= 768px) */
@media (min-width: 768px) {
  .container {
    padding-inline: var(--space-6);
  }

  .nav-toggle {
    display: none;
  }

  .nav-links,
  .nav-actions {
    display: flex;
  }

  .split-map-layout {
    display: grid;
    grid-template-columns: 340px minmax(0, 1fr);
    height: calc(100vh - var(--navbar-height));
    overflow: hidden;
  }

  .split-map-canvas {
    order: 0;
    height: 100%;
    min-height: 0;
  }

  .split-map-panel {
    height: 100%;
    overflow-y: auto;
    border-right: 1px solid var(--color-border);
    background: var(--color-surface);
  }
}

/* Desktop (>= 1280px) */
@media (min-width: 1280px) {
  .split-map-layout {
    grid-template-columns: var(--map-sidebar-width) minmax(0, 1fr);
  }

  .split-form-grid {
    grid-template-columns: 1.05fr 0.95fr;
    gap: var(--space-8);
  }

  .split-auth-layout {
    grid-template-columns: 1fr 1fr;
    min-height: calc(100vh - var(--navbar-height));
    gap: 0;
  }
}
```

---

## 5. Implementation Alignment Notes (Bridging `ARCHITECTURE.md` to Phase 3)

When the HTML, CSS, and JS files are refactored in the next phase, keep these contracts intact:

1. **Preserve JavaScript Data Hooks:** Keep `#reports-container` (`index.js`), `.report-form`, `#location`, `#hazard`, `#description`, `#photo`, `#file-name` (`report.js`), `#map` (`maps.js`), and `#signin-toggle`, `#signup-toggle`, `#signin-form`, `#signup-form`, `#signup-name`, `#signup-email`, `#signup-password`, `#signin-email`, `#signin-password` (`signup.js`).
2. **File Path Migration:** `ARCHITECTURE.md` notes all CSS currently lives at repo root (`style.css`, `index.css`, etc.) while this spec targets `css/style.css`. During implementation, either move shared/page CSS into `css/` and update every HTML `<link>` tag, or keep root paths consistent across all 5 HTML pages.
3. **Critical Pre-Redesign Fixes to Pair with UI Rollout:**
   - Remove `reportCard.innerHTML += '<hr>'` in `index.js:164` so vote/solved click listeners remain attached.
   - Wire `Report.html` + `report.js` to capture `latitude` and `longitude` from the new Pin Location map/geolocation button so submitted reports render on `maps.html`.
   - Update `signup.html` tab toggle so `#signin-toggle` highlights itself (`.is-active`) rather than `#signup-toggle`.
   - Use `.sr-only` instead of `display: none` on `#photo` and wire `#file-name` + preview thumbnail updates on file selection.
