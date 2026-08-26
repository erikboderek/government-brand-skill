# Florida Department of Motor Vehicles
## Design & Brand Style Guide

**Brand source:** [myflorida.com](https://www.myflorida.com)
**Token confidence:** 🟠 Gov-website — tokens sourced from the official state government web presence; not derived from a published brand standards manual
**Primary font:** [Open Sans](https://fonts.google.com/specimen/Open+Sans)
**Last updated:** 2026-08-26

---

## Colors

### Brand palette

| Token | Hex | Use |
|---|---|---|
| `--color-primary` | `#003087` | Primary buttons, headers, nav bar background |
| `--color-secondary` | `#00205B` | Secondary buttons, section headers, hover states |
| `--color-accent` | `#F47920` | Decorative highlights, icons, divider rules — not as text color on white at normal text sizes |
| `--color-background` | `#FFFFFF` | Page background |
| `--color-surface` | `#F0F4F8` | Card backgrounds, form panels, sidebar fills |
| `--color-text-primary` | `#1A1A1A` | Body copy, labels, form field text |
| `--color-text-on-primary` | `#FFFFFF` | Text and icons placed on primary/secondary color fills |
| `--color-border` | `#CCCCCC` | Input borders, table dividers, card outlines |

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
| Heading H1 | Open Sans | 700 (Bold) | 2rem (32px) |
| Heading H2 | Open Sans | 700 (Bold) | 1.5rem (24px) |
| Heading H3 | Open Sans | 600 (SemiBold) | 1.25rem (20px) |
| Body | Open Sans | 400 (Regular) | 1rem (16px) |
| Label / Caption | Open Sans | 400 (Regular) | 0.875rem (14px) |
| Button | Open Sans | 600 (SemiBold) | 0.875rem (14px) |

```html
<!-- Google Fonts import -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap" rel="stylesheet">
```

```css
/* CSS @import alternative */
@import url('https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap');
```

---

## CSS Token File

```css
/* Upload as Static Resource: FLBrandTokens.css */
/* Or deploy as CSS-only LWC: c/brandTokens      */

:root {
  /* --- Brand palette --- */
  --color-primary:          #003087;
  --color-secondary:        #00205B;
  --color-accent:           #F47920;
  --color-background:       #FFFFFF;
  --color-surface:          #F0F4F8;
  --color-text-primary:     #1A1A1A;
  --color-text-on-primary:  #FFFFFF;
  --color-border:           #CCCCCC;

  /* --- Status colors --- */
  --color-status-active:    #27AE60;
  --color-status-expired:   #C0392B;
  --color-status-pending:   #D4860A;
  --color-status-inactive:  #6B7280;

  /* --- Typography --- */
  --font-heading:           'Open Sans', sans-serif;
  --font-body:              'Open Sans', sans-serif;
  --font-weight-regular:    400;
  --font-weight-semibold:   600;
  --font-weight-bold:       700;
  --font-size-h1:           2rem;
  --font-size-h2:           1.5rem;
  --font-size-h3:           1.25rem;
  --font-size-body:         1rem;
  --font-size-label:        0.875rem;

  /* --- Spacing scale --- */
  --space-xs:               0.25rem;
  --space-sm:               0.5rem;
  --space-md:               1rem;
  --space-lg:               1.5rem;
  --space-xl:               2rem;
  --space-2xl:              3rem;

  /* --- Border radius --- */
  --radius-sm:              0.25rem;
  --radius-md:              0.5rem;
  --radius-lg:              0.75rem;

  /* --- Elevation / shadow --- */
  --shadow-card:            0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.08);
  --shadow-modal:           0 4px 16px rgba(0,0,0,0.18);
}
```

---

## Salesforce Experience Cloud

### Setup

1. Upload `FLBrandTokens.css` as a Static Resource named `FLBrandTokens` (Cache Control: Public).
2. Reference it in your Experience Cloud page head markup or via a head-injection LWC.
3. Alternatively, deploy the `c/brandTokens` LWC (CSS-only component, no template) and include it at the top of each page layout.
4. In Experience Builder, navigate to **Branding** and apply the primary color `#003087` to the theme's primary brand slot.
5. Test in both desktop and mobile preview before publishing.

### Connecting to Brand Editor

Map Salesforce DXP and LWC system tokens to the FL brand palette so Experience Builder's theme controls stay in sync:

```css
:root {
  /* DXP global brand tokens */
  --dxp-g-brand:           var(--color-primary);
  --dxp-g-brand-2:         var(--color-secondary);

  /* LWC system overrides */
  --lwc-brandPrimary:      var(--color-primary);
  --lwc-colorBackground:   var(--color-background);
}
```

### Light DOM vs Shadow DOM

Salesforce LWCs use Shadow DOM by default, which blocks external CSS custom properties from reaching component internals. For Experience Cloud pages where brand tokens must cascade into components, render in light DOM:

```js
// myComponent.js
import { LightningElement } from 'lwc';

export default class MyComponent extends LightningElement {
  static renderMode = 'light'; // allows CSS token cascade from parent
}
```

```xml
<!-- myComponent.html — light DOM template -->
<template lwc:render-mode="light">
  <div class="fl-card">
    <slot></slot>
  </div>
</template>
```

Note: light DOM components share the page's CSS scope. Prefer class names that are specific enough to avoid collisions (see Class naming below).

---

## Custom LWC Patterns

### c/brandTokens

`c/brandTokens` is a CSS-only LWC (no template, no JS logic) that declares the `:root` token block. Include it once in your App page layout or as a utility component at the top of any page that needs brand tokens. This avoids duplicating the `:root` block across components and makes re-theming a single-file change.

```
force-app/main/default/lwc/brandTokens/
  brandTokens.css       ← the :root block above
  brandTokens.html      ← <template></template>
  brandTokens.js        ← import { LightningElement } from 'lwc'; export default class BrandTokens extends LightningElement {}
  brandTokens.js-meta.xml
```

### Writing component CSS

```css
/* CORRECT — reference the token */
.brand-button-primary {
  background-color: var(--color-primary);
  color: var(--color-text-on-primary);
}

/* INCORRECT — hardcoded hex makes re-theming require grep-and-replace */
.brand-button-primary {
  background-color: #003087;
  color: #ffffff;
}
```

### Class naming

```html
<!-- CORRECT — state-agnostic class name; works for any state's token set -->
<div class="brand-card surface-panel">...</div>

<!-- INCORRECT — state-prefixed class name breaks if tokens are reused for another state -->
<div class="fl-card fl-surface-panel">...</div>
```

Use state-agnostic class names so the same component markup can be re-themed by swapping the token file alone.

### Re-theming

To deploy an updated token file to a target org:

```bash
sf project deploy start \
  --source-dir force-app/main/default/lwc/brandTokens \
  --target-org <orgAlias>
```

Or if using a Static Resource:

```bash
sf project deploy start \
  --source-dir force-app/main/default/staticresources/FLBrandTokens.css \
  --source-dir force-app/main/default/staticresources/FLBrandTokens.resource-meta.xml \
  --target-org <orgAlias>
```

---

## React Portal

### tokens.css

Copy the same `:root` block from the CSS Token File section above into `src/tokens.css` (or `src/styles/tokens.css`) and import it once at the application root:

```js
// src/index.js or src/main.jsx
import './tokens.css';
```

All components can then reference `var(--color-primary)` etc. in their module CSS without any additional setup.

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
        'text-on-primary': 'var(--color-text-on-primary)',
        border:          'var(--color-border)',
        'status-active':   'var(--color-status-active)',
        'status-expired':  'var(--color-status-expired)',
        'status-pending':  'var(--color-status-pending)',
        'status-inactive': 'var(--color-status-inactive)',
      },
      fontFamily: {
        heading: ['Open Sans', 'sans-serif'],
        body:    ['Open Sans', 'sans-serif'],
      },
      spacing: {
        xs:  'var(--space-xs)',
        sm:  'var(--space-sm)',
        md:  'var(--space-md)',
        lg:  'var(--space-lg)',
        xl:  'var(--space-xl)',
        '2xl': 'var(--space-2xl)',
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
| `#003087` (primary) on `#FFFFFF` | ~8.1:1 | Passes AA and AAA | Safe for all text sizes and UI components |
| `#00205B` (secondary) on `#FFFFFF` | ~13.2:1 | Passes AA and AAA | Excellent contrast; safe for all uses |
| `#F47920` (accent) on `#FFFFFF` | ~2.9:1 | Fails AA for normal text; passes for large text (18px+ or bold 14px+) | Use as decorative accent, icons, and rules only; do not use as text color on white |
| `#FFFFFF` (text-on-primary) on `#003087` | ~8.1:1 | Passes AA and AAA | Safe for button labels and header text on primary fill |
| `#27AE60` (status-active) on `#FFFFFF` | ~3.1:1 | Passes AA for large text only | Pair with an icon or label; do not rely on color alone |
| `#C0392B` (status-expired) on `#FFFFFF` | ~4.7:1 | Passes AA for normal text | Safe for status badges; verify bold weight at small sizes |

**Accent color guidance:** `#F47920` passes WCAG AA only at large text sizes (18px regular or 14px bold) and fails for normal-weight body copy on white. Restrict this color to decorative roles: horizontal rules, icon fills, background stripe highlights, border accents, and non-text indicators. Never render `#F47920` as body copy, link text, or button labels on white or light surfaces.

---

## Logo Files

| Variant | Filename | Use case | Min width |
|---|---|---|---|
| V01 — Full horizontal lockup | `FlDMV-V01-horizontal.svg` | Desktop header, printed letterhead | 240px |
| V02 — Full vertical/stacked lockup | `FlDMV-V02-vertical.svg` | Mobile header, square card slots | 160px |
| V03 — Wordmark only (no mark) | `FlDMV-V03-wordmark.svg` | Co-branded layouts where the icon is shown separately | 180px |
| V04 — Icon/mark only | `FlDMV-V04-icon.svg` | Favicons, app icons, tight nav slots | 32px |
| V05 — Reversed (white on primary) | `FlDMV-V05-reversed.svg` | Dark or primary-color header bands, print on dark paper | 240px |
| V06c — Color on transparent | `FlDMV-V06c-color.svg` | Presentations, PDFs, overlays on light photography | 200px |

---

## Do and Don't

| Do | Don't |
|---|---|
| Use `var(--color-primary)` (`#003087`) for primary buttons and navigation backgrounds | Use `#F47920` (accent) as text color on white at normal text sizes — contrast is 2.9:1 and fails WCAG AA |
| Pair white (`#FFFFFF`) text on primary and secondary fills — both exceed 8:1 contrast | Mix the FL and another state's brand tokens in a single component; keep token files per-tenant |
| Use the accent `#F47920` for icons, decorative rules, and large-text callouts (18px+ or bold 14px+) only | Hardcode hex values in component CSS; always reference the CSS custom property |
| Load Open Sans from Google Fonts at weights 400, 600, and 700 to cover all type roles | Use a state-prefixed class like `.fl-button` if the component will be re-themed across states |
| Render brand-sensitive LWCs in light DOM (`static renderMode = 'light'`) so token cascade works in Experience Cloud | Deploy the entire `force-app/main/default` directory; target only the specific files changed |
| Run a contrast check any time a new color combination is introduced | Rely on `#F47920` alone to convey meaning — always pair with text or an icon for accessibility |
