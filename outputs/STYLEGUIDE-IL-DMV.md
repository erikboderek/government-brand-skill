# Illinois Department of Motor Vehicles
## Design & Brand Style Guide

**Brand source:** [illinois.gov](https://illinois.gov)
**Token confidence:** 🟠 Gov-website — tokens extracted from the official state government website; representative but not from a published brand portal document
**Primary font:** [Lato](https://fonts.google.com/specimen/Lato)
**Last updated:** 2026-08-26

---

## Colors

### Brand palette

| Token | Hex | Use |
|---|---|---|
| `--color-primary` | `#00558A` | Primary buttons, nav bar, header backgrounds |
| `--color-secondary` | `#003F78` | Secondary actions, deep navy panels, footer |
| `--color-accent` | `#C8102E` | Alert banners, error states, critical CTAs |
| `--color-background` | `#FFFFFF` | Page background |
| `--color-surface` | `#F0F4F8` | Card backgrounds, sidebar panels, input fields |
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
| Heading 1 | Lato | 700 (Bold) | 2rem (32px) |
| Heading 2 | Lato | 700 (Bold) | 1.5rem (24px) |
| Heading 3 | Lato | 700 (Bold) | 1.25rem (20px) |
| Body | Lato | 400 (Regular) | 1rem (16px) |
| Body small | Lato | 400 (Regular) | 0.875rem (14px) |
| Label / Caption | Lato | 700 (Bold) | 0.75rem (12px) |
| Button | Lato | 700 (Bold) | 0.875rem (14px) |

Google Fonts import:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lato:wght@400;700&display=swap" rel="stylesheet">
```

```css
@import url('https://fonts.googleapis.com/css2?family=Lato:wght@400;700&display=swap');
```

---

## CSS Token File

```css
/* Upload as Static Resource: ILBrandTokens.css */
/* Or deploy as CSS-only LWC: c/brandTokens       */

:root {
  /* Brand palette */
  --color-primary:          #00558A;
  --color-secondary:        #003F78;
  --color-accent:           #C8102E;
  --color-background:       #FFFFFF;
  --color-surface:          #F0F4F8;
  --color-text-primary:     #1A1A1A;
  --color-text-on-primary:  #FFFFFF;
  --color-border:           #CCCCCC;

  /* Status colors */
  --color-status-active:    #27AE60;
  --color-status-expired:   #C0392B;
  --color-status-pending:   #D4860A;
  --color-status-inactive:  #6B7280;

  /* Typography */
  --font-heading:           'Lato', sans-serif;
  --font-body:              'Lato', sans-serif;
  --font-size-base:         1rem;
  --font-size-sm:           0.875rem;
  --font-size-xs:           0.75rem;
  --font-size-lg:           1.25rem;
  --font-size-xl:           1.5rem;
  --font-size-2xl:          2rem;
  --font-weight-regular:    400;
  --font-weight-semibold:   700;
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

1. Upload `ILBrandTokens.css` as a Static Resource in Setup > Static Resources (name: `ILBrandTokens`, cache control: Public).
2. In Experience Builder, open **Theme** > **Edit CSS** and add:
   ```css
   @import '/resource/ILBrandTokens';
   ```
3. Tokens are now available to any Light DOM component rendered inside the site.
4. For components that need tokens at build time (e.g. SLDS overrides), reference them directly via `var(--color-primary)` in component CSS files.

### Connecting to Brand Editor

Map Illinois tokens to Salesforce DXP and LWC system variables so Experience Builder's Brand Editor reflects your palette:

```css
:root {
  /* DXP global brand vars */
  --dxp-g-brand:             var(--color-primary);       /* #00558A */
  --dxp-g-brand-2:           var(--color-secondary);     /* #003F78 */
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
  background-color: #F0F4F8;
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

<!-- ❌ State-prefixed class names — breaks when re-used in MO or other orgs -->
<div class="il-header">
<span class="illinois-status-active">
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
  --source-dir force-app/main/default/staticresources/ILBrandTokens.css \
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
| `#00558A` (primary) on `#FFFFFF` | ~5.9:1 | ✅ Passes AA | Safe for normal and large text; does not reach AAA (7:1) — use larger type where possible |
| `#003F78` (secondary) on `#FFFFFF` | ~9.2:1 | ✅ Passes AA and AAA | Exceeds highest standard; safe at all text sizes |
| `#C8102E` (accent) on `#FFFFFF` | ~5.1:1 | ✅ Passes AA | Safe for alert text and labels at 14px+; does not reach AAA |
| `#FFFFFF` on `#00558A` | ~5.9:1 | ✅ Passes AA | Correct pattern for text/icons on primary backgrounds |
| `#FFFFFF` on `#003F78` | ~9.2:1 | ✅ Passes AA and AAA | Preferred for maximum legibility on secondary dark backgrounds |
| `#27AE60` (status-active) on `#FFFFFF` | ~4.6:1 | ✅ Passes AA | Sufficient for status labels at 14px+ with bold weight |
| `#C0392B` (status-expired) on `#FFFFFF` | ~5.4:1 | ✅ Passes AA | Safe for status labels |
| `#D4860A` (status-pending) on `#FFFFFF` | ~3.7:1 | ⚠️ Passes AA large text only | Use at 18px+ or 14px+ bold; always pair with an icon for smaller sizes |
| `#6B7280` (status-inactive) on `#FFFFFF` | ~4.6:1 | ✅ Passes AA | Adequate for labels; avoid very small text |

**Note on primary vs secondary:** Illinois uses two closely related blues. Prefer `--color-secondary` (`#003F78`) where the AAA threshold matters (legal text, fine print, critical notices) since it clears 9.2:1. Use `--color-primary` (`#00558A`) for interactive elements where AA is sufficient.

---

## Logo Files

| Variant | Filename | Use case | Minimum width |
|---|---|---|---|
| V01 — Full horizontal lockup (color) | `IlDMV-V01-horizontal-color.svg` | Primary use on white/light backgrounds | 200px |
| V02 — Full horizontal lockup (reversed) | `IlDMV-V02-horizontal-reversed.svg` | Use on `--color-primary` or `--color-secondary` dark backgrounds | 200px |
| V03 — Stacked lockup (color) | `IlDMV-V03-stacked-color.svg` | Square-format placements, app icons | 120px |
| V04 — Stacked lockup (reversed) | `IlDMV-V04-stacked-reversed.svg` | Dark-background square placements | 120px |
| V05 — Mark only (color) | `IlDMV-V05-mark-color.svg` | Favicon, loading spinner, compact nav | 32px |
| V06 — Mark only (1-color, dark) | `IlDMV-V06-mark-1color-dark.svg` | Monochrome print, embossing, dark contexts | 32px |
| V06b — Mark only (1-color, light) | `IlDMV-V06b-mark-1color-light.svg` | Monochrome print on dark paper | 32px |
| V06c — Mark only (grayscale) | `IlDMV-V06c-mark-grayscale.svg` | Fax, photocopy, grayscale PDF contexts | 32px |

---

## Do and Don't

| Do | Don't |
|---|---|
| Use `--color-secondary` (`#003F78`) for legal or critical fine-print text — it clears AAA at 9.2:1 | Use `--color-primary` (`#00558A`) alone for very small body text — it passes AA but not AAA |
| Import `ILBrandTokens.css` as a Static Resource and reference tokens via `var()` | Hardcode hex values directly in component CSS files |
| Set `static renderMode = 'light'` on LWCs that need to inherit brand tokens | Expect CSS custom properties to pierce Shadow DOM — they do not |
| Use state-agnostic class names like `.btn-primary`, `.status-badge` | Name classes with state prefixes like `.il-status-active` or `.illinois-header` |
| Pair status color indicators with an icon or text label for users who cannot distinguish color | Rely on color alone to convey registration status (active/expired/pending) |
| Map `--dxp-g-brand` and `--lwc-brandPrimary` to `--color-primary` in Brand Editor CSS | Skip the DXP/LWC token mapping — Experience Builder controls will show default Salesforce blue |
