# Missouri Department of Motor Vehicles
## Design & Brand Style Guide

**Brand source:** [mo.gov](https://mo.gov)
**Token confidence:** ⚪ Inferred — tokens derived from state visual identity; not pulled directly from an official brand portal
**Primary font:** [Open Sans](https://fonts.google.com/specimen/Open+Sans)
**Last updated:** 2026-08-26

---

## Colors

### Brand palette

| Token | Hex | Use |
|---|---|---|
| `--color-primary` | `#003087` | Primary buttons, nav bar, header backgrounds |
| `--color-secondary` | `#C8102E` | Secondary actions, highlights, alert banners |
| `--color-accent` | `#F0C040` | Decorative accents only — never use as text color on white |
| `--color-background` | `#FFFFFF` | Page background |
| `--color-surface` | `#F5F5F5` | Card backgrounds, sidebar panels, input fields |
| `--color-text-primary` | `#1A1A1A` | Body text, headings, labels |
| `--color-text-on-primary` | `#FFFFFF` | Text/icons placed on primary-colored backgrounds |
| `--color-border` | `#CCCCCC` | Dividers, input borders, table rules |

### Status colors

| Token | Hex | Use |
|---|---|---|
| `--color-status-active` | `#27AE60` | Active / Valid registration |
| `--color-status-expired` | `#C0392B` | Expired / Suspended |
| `--color-status-pending` | `#D4860A` | Pending renewal |
| `--color-status-inactive` | `#6B7280` | Cancelled / Surrendered |

---

## Typography

| Role | Font | Weight | Default size |
|---|---|---|---|
| Heading 1 | Open Sans | 700 (Bold) | 2rem (32px) |
| Heading 2 | Open Sans | 700 (Bold) | 1.5rem (24px) |
| Heading 3 | Open Sans | 600 (SemiBold) | 1.25rem (20px) |
| Body | Open Sans | 400 (Regular) | 1rem (16px) |
| Body small | Open Sans | 400 (Regular) | 0.875rem (14px) |
| Label / Caption | Open Sans | 600 (SemiBold) | 0.75rem (12px) |
| Button | Open Sans | 600 (SemiBold) | 0.875rem (14px) |

Google Fonts import:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap" rel="stylesheet">
```

```css
@import url('https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap');
```

---

## CSS Token File

```css
/* Upload as Static Resource: MOBrandTokens.css */
/* Or deploy as CSS-only LWC: c/brandTokens           */

:root {
  /* Brand palette */
  --color-primary:          #003087;
  --color-secondary:        #C8102E;
  --color-accent:           #F0C040;
  --color-background:       #FFFFFF;
  --color-surface:          #F5F5F5;
  --color-text-primary:     #1A1A1A;
  --color-text-on-primary:  #FFFFFF;
  --color-border:           #CCCCCC;

  /* Status colors */
  --color-status-active:    #27AE60;
  --color-status-expired:   #C0392B;
  --color-status-pending:   #D4860A;
  --color-status-inactive:  #6B7280;

  /* Typography */
  --font-heading:           'Open Sans', sans-serif;
  --font-body:              'Open Sans', sans-serif;
  --font-size-base:         1rem;
  --font-size-sm:           0.875rem;
  --font-size-xs:           0.75rem;
  --font-size-lg:           1.25rem;
  --font-size-xl:           1.5rem;
  --font-size-2xl:          2rem;
  --font-weight-regular:    400;
  --font-weight-semibold:   600;
  --font-weight-bold:       700;
  --line-height-base:       1.5;
  --line-height-tight:      1.25;

  /* Spacing */
  --space-1:  0.25rem;
  --space-2:  0.5rem;
  --space-3:  0.75rem;
  --space-4:  1rem;
  --space-6:  1.5rem;
  --space-8:  2rem;
  --space-12: 3rem;
  --space-16: 4rem;

  /* Border radius */
  --radius-sm:  0.25rem;
  --radius-md:  0.5rem;
  --radius-lg:  1rem;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm:  0 1px 2px 0 rgba(0,0,0,0.08);
  --shadow-md:  0 4px 6px -1px rgba(0,0,0,0.10), 0 2px 4px -1px rgba(0,0,0,0.06);
  --shadow-lg:  0 10px 15px -3px rgba(0,0,0,0.10), 0 4px 6px -2px rgba(0,0,0,0.05);
}
```

---

## Salesforce Experience Cloud

### Setup

1. Upload `MOBrandTokens.css` as a Static Resource in Setup > Static Resources (name: `MOBrandTokens`, cache control: Public).
2. In Experience Builder, open **Theme** > **Edit CSS** and add:
   ```css
   @import '/resource/MOBrandTokens';
   ```
3. Tokens are now available to any Light DOM component rendered inside the site.
4. For components that need tokens at build time (e.g. SLDS overrides), reference them directly via `var(--color-primary)` in component CSS files.

### Connecting to Brand Editor

Map Missouri tokens to Salesforce DXP and LWC system variables so Experience Builder's Brand Editor reflects your palette:

```css
:root {
  /* DXP global brand vars */
  --dxp-g-brand:             var(--color-primary);       /* #003087 */
  --dxp-g-brand-2:           var(--color-secondary);     /* #C8102E */
  --dxp-g-brand-contrast:    var(--color-text-on-primary);

  /* LWC design tokens */
  --lwc-brandPrimary:        var(--color-primary);
  --lwc-colorBackground:     var(--color-background);
  --lwc-colorBackgroundAlt:  var(--color-surface);
  --lwc-colorBorder:         var(--color-border);
  --lwc-colorTextDefault:    var(--color-text-primary);
}
```

### Light DOM vs Shadow DOM

Shadow DOM components are style-isolated — CSS custom properties defined outside the component do not pierce the shadow boundary. To consume the brand token file, components must render in Light DOM.

```js
// force/app or LWC component — opt into Light DOM
import { LightningElement } from 'lwc';

export default class MyComponent extends LightningElement {
  static renderMode = 'light'; // required for token inheritance
}
```

Light DOM components inherit all `:root` variables from the page, including those loaded via the Static Resource import.

---

## Custom LWC Patterns

### c/brandTokens

`c/brandTokens` is a CSS-only LWC (no template, no JS) that declares the `:root` token block. Other components import it as a dependency, guaranteeing tokens are available even outside Experience Builder.

```
force-app/main/default/lwc/brandTokens/
  brandTokens.css     ← the full :root { } block above
  brandTokens.html    ← empty template: <template></template>
  brandTokens.js      ← empty: import { LightningElement } from 'lwc'; export default class BrandTokens extends LightningElement {}
```

### Writing component CSS

```css
/* ✅ Correct — use token references */
.card {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  color: var(--color-text-primary);
}

.btn-primary {
  background-color: var(--color-primary);
  color: var(--color-text-on-primary);
  font-family: var(--font-heading);
}
```

```css
/* ❌ Wrong — hardcoded hex values break re-theming */
.card {
  background-color: #F5F5F5;
  border: 1px solid #CCCCCC;
  color: #1A1A1A;
}
```

### Class naming

```html
<!-- ✅ State-agnostic class names — portable across all state orgs -->
<div class="brand-header">
<span class="status-badge status-active">
<button class="btn-primary">

<!-- ❌ State-prefixed class names — breaks when re-used in IL or other orgs -->
<div class="mo-header">
<span class="missouri-status-active">
```

### Re-theming

To deploy updated tokens to a target org:

```bash
sf project deploy start \
  --source-dir force-app/main/default/lwc/brandTokens \
  --target-org <org-alias>
```

To also update the Static Resource:

```bash
sf project deploy start \
  --source-dir force-app/main/default/staticresources/MOBrandTokens.css \
  --target-org <org-alias>
```

---

## React Portal

### tokens.css

Place the same `:root { }` block from the CSS Token File section above in `src/tokens.css` and import it once at the application entry point:

```js
// src/index.js or src/main.tsx
import './tokens.css';
```

All components can then consume tokens via `var(--color-primary)` etc. in their CSS modules or styled components.

### tailwind.config.js

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ['./src/**/*.{js,jsx,ts,tsx}'],
  theme: {
    extend: {
      colors: {
        primary:         'var(--color-primary)',
        secondary:       'var(--color-secondary)',
        accent:          'var(--color-accent)',
        background:      'var(--color-background)',
        surface:         'var(--color-surface)',
        'text-primary':  'var(--color-text-primary)',
        'on-primary':    'var(--color-text-on-primary)',
        border:          'var(--color-border)',
        'status-active':   'var(--color-status-active)',
        'status-expired':  'var(--color-status-expired)',
        'status-pending':  'var(--color-status-pending)',
        'status-inactive': 'var(--color-status-inactive)',
      },
      fontFamily: {
        heading: ['var(--font-heading)', 'sans-serif'],
        body:    ['var(--font-body)', 'sans-serif'],
      },
    },
  },
  plugins: [],
};
```

---

## Accessibility Notes

| Color pair | Contrast ratio | Result | Notes |
|---|---|---|---|
| `#003087` (primary) on `#FFFFFF` | ~8.1:1 | ✅ Passes AA and AAA | Safe for all text sizes including small body copy |
| `#C8102E` (secondary) on `#FFFFFF` | ~5.1:1 | ✅ Passes AA | Safe for normal and large text; does not reach AAA (7:1) |
| `#F0C040` (accent) on `#FFFFFF` | ~1.7:1 | ⚠️ FAILS AA | Never use as text color on white backgrounds — decorative use only (borders, graphic accents) |
| `#FFFFFF` on `#003087` | ~8.1:1 | ✅ Passes AA and AAA | Correct pattern for text/icons on primary backgrounds |
| `#27AE60` (status-active) on `#FFFFFF` | ~4.6:1 | ✅ Passes AA | Sufficient for status labels at 14px+ with semibold weight |
| `#C0392B` (status-expired) on `#FFFFFF` | ~5.4:1 | ✅ Passes AA | Safe for status labels |
| `#D4860A` (status-pending) on `#FFFFFF` | ~3.7:1 | ⚠️ Passes AA large text only | Use at 18px+ or 14px+ bold; pair with an icon for small sizes |
| `#6B7280` (status-inactive) on `#FFFFFF` | ~4.6:1 | ✅ Passes AA | Adequate for labels; avoid very small text |

**Key warning:** `--color-accent` (`#F0C040`) must never appear as a foreground text color on white or light backgrounds. Reserve it for graphic/decorative purposes such as horizontal rules, badge backgrounds with dark text, or icon fills where text contrast is not a factor.

---

## Logo Files

| Variant | Filename | Use case | Minimum width |
|---|---|---|---|
| V01 — Full horizontal lockup (color) | `MoDMV-V01-horizontal-color.svg` | Primary use on white/light backgrounds | 200px |
| V02 — Full horizontal lockup (reversed) | `MoDMV-V02-horizontal-reversed.svg` | Use on `--color-primary` dark backgrounds | 200px |
| V03 — Stacked lockup (color) | `MoDMV-V03-stacked-color.svg` | Square-format placements, app icons | 120px |
| V04 — Stacked lockup (reversed) | `MoDMV-V04-stacked-reversed.svg` | Dark-background square placements | 120px |
| V05 — Mark only (color) | `MoDMV-V05-mark-color.svg` | Favicon, loading spinner, compact nav | 32px |
| V06 — Mark only (1-color, dark) | `MoDMV-V06-mark-1color-dark.svg` | Monochrome print, embossing, dark contexts | 32px |
| V06b — Mark only (1-color, light) | `MoDMV-V06b-mark-1color-light.svg` | Monochrome print on dark paper | 32px |
| V06c — Mark only (grayscale) | `MoDMV-V06c-mark-grayscale.svg` | Fax, photocopy, grayscale PDF contexts | 32px |

---

## Do and Don't

| Do | Don't |
|---|---|
| Use `var(--color-primary)` (`#003087`) for all primary buttons and navigation elements | Use `--color-accent` (`#F0C040`) as a text color on white — it fails contrast at 1.7:1 |
| Import `MOBrandTokens.css` as a Static Resource and reference tokens via `var()` | Hardcode hex values directly in component CSS files |
| Set `static renderMode = 'light'` on LWCs that need to inherit brand tokens | Expect CSS custom properties to pierce Shadow DOM — they do not |
| Use state-agnostic class names like `.btn-primary`, `.status-badge` | Name classes with state prefixes like `.mo-status-active` or `.missouri-header` |
| Pair status color indicators with an icon or text label for users who cannot distinguish color | Rely on color alone to convey registration status (active/expired/pending) |
| Map `--dxp-g-brand` and `--lwc-brandPrimary` to `--color-primary` in Brand Editor CSS | Skip the DXP/LWC token mapping — Experience Builder controls will show default Salesforce blue |
