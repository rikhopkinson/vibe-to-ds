# Phase 1 — Codebase Scan & Token Extraction

**Input:** `config` object from Phase 0
**Output:** `rawTokens` manifest (in-memory JSON)

See [references/tailwind-extractor.md](../references/tailwind-extractor.md) for the full Tailwind extraction strategy.
See [references/css-extractors.md](../references/css-extractors.md) for CSS vars and CSS Modules strategies.

---

## Step 1.1 — Locate Config File

### Tailwind

Search for (in order of priority):
1. `{projectRoot}/tailwind.config.ts`
2. `{projectRoot}/tailwind.config.js`
3. `{projectRoot}/tailwind.config.cjs`

If found, read and parse `theme.extend` (and `theme` for base overrides).

### CSS Custom Properties

Search for:
1. `{projectRoot}/src/styles/variables.css`
2. `{projectRoot}/src/styles/tokens.css`
3. Any `.css` file containing `:root {`
4. Any `.css` file with `--color-`, `--spacing-`, `--font-` prefixes

### CSS Modules / Styled Components

Scan all `*.module.css`, `*.styled.ts`, `theme.ts`, `tokens.ts` files.

---

## Step 1.2 — Extract Token Categories

### Colours

From `theme.extend.colors` (Tailwind):
```typescript
// Input (tailwind.config.ts)
colors: {
  brand: { mint: '#00f4e0', pink: '#fe01ae' },
  surface: { DEFAULT: '#191824', light: '#211a3b' },
}

// Output (rawTokens.color)
{
  "brand": {
    "mint": { "value": "#00f4e0", "type": "color", "source": "tailwind" },
    "pink": { "value": "#fe01ae", "type": "color", "source": "tailwind" }
  },
  "surface": {
    "base": { "value": "#191824", "type": "color", "source": "tailwind" },
    "light": { "value": "#211a3b", "type": "color", "source": "tailwind" }
  }
}
```

Handle:
- `DEFAULT` keys → rename to `base`
- `rgba()` values → store as-is, flag in annotation as "transparency token"
- Nested objects → flatten to two levels max (group.name)

### Typography

From `theme.extend.fontSize`:
```typescript
// Input
fontSize: {
  'display': ['clamp(3rem, 8vw, 6rem)', { lineHeight: '1', letterSpacing: '-0.02em', fontWeight: '900' }],
}

// Output
{
  "display": {
    "size": { "value": "clamp(3rem,8vw,6rem)", "type": "dimension" },
    "lineHeight": { "value": "1", "type": "number" },
    "letterSpacing": { "value": "-0.02em", "type": "dimension" },
    "fontWeight": { "value": "900", "type": "fontWeight" }
  }
}
```

Also extract:
- `theme.extend.fontFamily` → `rawTokens.typography.family`
- `theme.extend.fontWeight` (if present)

For clamp values: store the **max value** as the Figma token value (Figma doesn't support clamp natively). Add a note to the annotation.

### Spacing

From `theme.extend.spacing` (if present).

**If not present:** Infer from component class frequency analysis:
1. Scan all `.tsx` / `.jsx` files in `{projectRoot}/src`
2. Extract all Tailwind classes matching: `p-`, `py-`, `px-`, `pt-`, `pb-`, `pl-`, `pr-`, `m-`, `my-`, `mx-`, `gap-`, `space-x-`, `space-y-`
3. Convert Tailwind units to px (1 unit = 4px): `p-4` → 16px, `gap-6` → 24px
4. Build frequency table → top 15 values = spacing scale

Spacing scale output:
```json
{
  "1": { "value": "4px", "type": "dimension" },
  "2": { "value": "8px", "type": "dimension" },
  "4": { "value": "16px", "type": "dimension" },
  "5": { "value": "20px", "type": "dimension" },
  "6": { "value": "24px", "type": "dimension" },
  "8": { "value": "32px", "type": "dimension" },
  "12": { "value": "48px", "type": "dimension" },
  "16": { "value": "64px", "type": "dimension" },
  "20": { "value": "80px", "type": "dimension" },
  "24": { "value": "96px", "type": "dimension" }
}
```

### Border Radius

From `theme.extend.borderRadius`:
```json
{
  "card": { "value": "24px", "type": "dimension" },
  "button": { "value": "9999px", "type": "dimension" },
  "none": { "value": "0px", "type": "dimension" }
}
```

Convert rem to px: 1.5rem → 24px.

### Gradients

From `theme.extend.backgroundImage`:
```json
{
  "pink-purple": { "value": "linear-gradient(135deg, #fe01ae 0%, #5B01DD 100%)", "type": "gradient" },
  "footer-accent": { "value": "linear-gradient(90deg, #fe01ae 0%, #5B01DD 50%, #00f4e0 100%)", "type": "gradient" }
}
```

### Shadows

From `theme.extend.boxShadow` (if present).
Also extract from inline `style` props in JSX: `boxShadow: '0 0 11px 2px rgba(0, 244, 224, 0.22)'` — flag in annotation.

---

## Step 1.3 — Scan Component Files for Hardcoded Values

Walk all `*.tsx` / `*.jsx` files in `{projectRoot}/src/components/**`:

1. Extract inline `style={{ color: '...', background: '...' }}` values
2. Extract Tailwind arbitrary values: `bg-[#191824]`, `text-[#fe01ae]`
3. Match each against extracted token values
4. Unmatched values → add to `rawTokens._gaps.hardcoded`

---

## Step 1.4 — Build Raw Token Manifest

Assemble final `rawTokens` object:

```json
{
  "color": { ... },
  "typography": { ... },
  "spacing": { ... },
  "radius": { ... },
  "gradient": { ... },
  "shadow": { ... },
  "_meta": {
    "source": "tailwind",
    "configFile": "tailwind.config.ts",
    "extractedAt": "ISO timestamp",
    "spacingInferred": true
  },
  "_gaps": {
    "hardcoded": ["#1A1528", "rgba(33,26,59,0.65)"],
    "animationsOnly": ["boxShadow glow on JumbleButton"],
    "clampValues": ["display fontSize — Figma will use max value 6rem/96px"]
  }
}
```

---

## Step 1.5 — Report to User

Print a summary before Phase 2:

```
## Phase 1 complete — Token Manifest

Colours: N tokens (N groups)
Typography: N scale steps + family: [name]
Spacing: N values (inferred: yes/no)
Radius: N values
Gradients: N values
Shadows: N values

⚠️ Gaps found:
  - N hardcoded values not matching any token
  - N clamp() values (Figma will use max value)

Proceeding to Phase 2 — Figma Variable Creation...
```
