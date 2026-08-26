# state-brand

A design token system and brand generation toolkit for US state government portals, Experience Cloud sites, and LWC component libraries.

---

## What this is

Every US state has official brand colors, typography, and design standards. This repo captures those as a structured JSON token schema — identical keys for every state, only values differ. The result is a "costume closet" for state government branding: swap a token file and an entire portal re-themes with no code changes.

Works with:
- Salesforce Experience Cloud (CSS static resource + Brand Editor variables)
- Custom LWCs (CSS-only `c/brandTokens` module)
- React portals (CSS custom properties + Tailwind config)

---

## Repo structure

```
state-brand/
├── tokens/
│   ├── state-brand-tokens.json     Master file — all 51 states + DC in one object
│   └── states/                     One JSON file per state (al.json … wy.json + dc.json)
├── outputs/                        Generated brand assets (color palettes, logo specs, style guides)
│   ├── color-scheme-*.html         Color palette preview pages
│   ├── logo-*.html                 Logo variant specification pages (6 variants, downloadable SVGs)
│   └── STYLEGUIDE-*.md             Developer handoff documents
└── docs/
    ├── STATE-BRAND-REFERENCE.md    Human-readable reference for all 51 state palettes
    └── SKILL.md                    Claude skill instructions for generating new brand assets
```

---

## Token schema

Every state file has the same structure:

```json
{
  "state": { "name": "Ohio", "abbreviation": "OH" },
  "color": {
    "primary":         "#BB0000",
    "secondary":       "#002B5C",
    "accent":          "#FFFFFF",
    "background":      "#FFFFFF",
    "surface":         "#F5F5F5",
    "text-primary":    "#1A1A1A",
    "text-on-primary": "#FFFFFF",
    "border":          "#CCCCCC"
  },
  "typography": {
    "font-heading": "Source Sans Pro, Helvetica Neue, Arial, sans-serif",
    "font-body":    "Source Sans Pro, Helvetica Neue, Arial, sans-serif",
    "font-mono":    null
  },
  "theme": {
    "design-system-url": "https://ohio.gov",
    "source": "official-brand-guide",
    "notes": "Ohio Brand Guide v1.9. Ohio Red #BB0000 primary, Navy Blue #002B5C secondary."
  }
}
```

### Token confidence levels

| Badge | Source | Meaning |
|-------|--------|---------|
| 🟢 | `official-design-system` | Pulled directly from a public GitHub design system repo |
| 🟡 | `official-brand-guide` | From a published state brand guide PDF or brand standards page |
| 🟠 | `gov-website` | Inspected from live .gov CSS or design system documentation |
| ⚪ | `inferred` | Derived from state flag, seal, and .gov UI patterns — spot-check recommended |

States with verified design system tokens: **CA, NJ, NY, MA, UT, PA, DE**

---

## Using tokens in Salesforce Experience Cloud

### 1. Create the CSS token file

Copy the `:root` block from the relevant `STYLEGUIDE-*.md` file (or generate one — see below).

### 2. Upload as Static Resource

Upload `[StateAbbr]BrandTokens.css` as a Salesforce Static Resource.

### 3. Apply in Experience Builder

Theme → Advanced → CSS Resource → select your static resource.

### 4. Bridge to Brand Editor

Add to your static resource CSS:

```css
:root {
  --dxp-g-brand:         var(--color-primary);
  --dxp-g-brand-2:       var(--color-secondary);
  --lwc-brandPrimary:    var(--color-primary);
  --lwc-colorBackground: var(--color-surface);
}
```

### 5. Custom LWCs

Use Light DOM for Experience Cloud components so they inherit `:root` tokens:

```javascript
export default class MyComponent extends LightningElement {
  static renderMode = 'light';
}
```

In component CSS, always use token variables — never hardcode hex values:

```css
.header { background: var(--color-primary); color: var(--color-text-on-primary); }
.card   { background: var(--color-surface);  border: 1px solid var(--color-border); }
```

### Re-theming for a new state

Replace `c/brandTokens` with the new state's token values and redeploy:

```bash
sf project deploy start --source-dir force-app/main/default/lwc/brandTokens
```

No other component files change.

---

## Using tokens in React

```css
/* tokens.css — import at app entry point */
:root {
  --color-primary:   #BB0000;
  --color-secondary: #002B5C;
  /* ... */
}
```

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: {
          primary:   'var(--color-primary)',
          secondary: 'var(--color-secondary)',
          accent:    'var(--color-accent)',
        },
      },
      fontFamily: {
        heading: ['var(--font-heading)'],
        body:    ['var(--font-body)'],
      },
    },
  },
};
```

---

## Generating brand assets with Claude

This repo works with the `state-brand` Claude skill. With the skill active, say:

| What you want | What to say |
|---------------|-------------|
| Color palette preview | "Create a color palette for the Ohio Department of Health" |
| Logo variants (6 variants, downloadable SVGs) | "Create a logo for the Michigan Department of Transportation" |
| Developer style guide | "Create a style guide for the Florida Department of Motor Vehicles" |
| All three at once | "Create a logo, color scheme, and style guide for the Indiana Department of Revenue" |

Generated files save to a `GovernmentBrandOutputs/` folder inside whatever directory the Claude conversation is running in — not inside this skill repo. For example, running the skill from `/path/to/my-demo-project` writes files to `/path/to/my-demo-project/GovernmentBrandOutputs/`. The `outputs/` folder in this repo holds historical/reference samples only.

The skill reads token data from `tokens/state-brand-tokens.json` in this repo. If you move this repo, update the token file path in `docs/SKILL.md`.

---

## Class naming convention

All CSS classes in generated components are **state-agnostic** — no state name or abbreviation appears in any class name. This is what makes re-theming work:

```css
/* ✅ Correct — works for any state */
.nav-primary   { background: var(--color-primary); }
.btn-action    { background: var(--color-primary); color: var(--color-text-on-primary); }
.status-active { color: var(--color-status-active); }

/* ❌ Wrong — breaks re-theming */
.oh-nav        { background: #BB0000; }
.florida-btn   { background: #003087; }
```


## License

Brand colors and typography referenced here are derived from official state government brand guides and design systems. All state brand standards are the property of their respective state governments. This toolkit is for use in building government digital services. This is used for demonstration purposes only based on publicly available information. 
