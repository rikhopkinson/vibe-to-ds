# Tailwind CSS Extractor

Extraction strategy for Phase 1 when `config.cssApproach === 'tailwind'`.

---

## Step 1 — Locate Config File

Search in order:
1. `{projectRoot}/tailwind.config.ts`
2. `{projectRoot}/tailwind.config.js`
3. `{projectRoot}/tailwind.config.cjs`

If none found, fall back to `auto-detect` mode and check for a `@tailwind` directive in any CSS file.

---

## Step 2 — Parse `theme.extend`

The primary extraction target. Read `theme.extend` as a JavaScript/TypeScript object.

For TypeScript configs (`.ts`), the file must be evaluated. Use a regex-based extraction approach targeting the object literal structure, or dynamically import the module if the runtime supports it.

### Colour Extraction

```typescript
// Input pattern
colors: {
  brand: {
    mint: '#00f4e0',
    pink: '#fe01ae',
  },
  surface: {
    DEFAULT: '#191824',   // Rename DEFAULT → base
    card: 'rgba(255, 255, 255, 0.02)',  // Keep rgba, flag as transparency token
  }
}
```

Rules:
- `DEFAULT` key → rename to `base` in output
- Rename to maintain the group structure: `{group}/{name}`
- `rgba()` → store as-is, add to `_meta.transparencyTokens[]`
- Nested more than 2 levels deep → flatten to 2 levels, log a warning

### FontSize Extraction

```typescript
// Input (Tailwind extended fontSize supports tuple format)
fontSize: {
  'display': ['clamp(3rem, 8vw, 6rem)', { lineHeight: '1', letterSpacing: '-0.02em', fontWeight: '900' }],
  'body': ['1rem', { lineHeight: '1.5' }],
}
```

Rules:
- Tuple format: `[size, options]` — extract both
- `clamp()` values → extract max value (last param), store original in `$description`
- Convert rem → px at 1rem = 16px: `3rem` → `48px`, `6rem` → `96px`
- If only a string (not tuple): treat as size only, no additional options

### Spacing Extraction

```typescript
// If spacing is defined in theme.extend.spacing:
spacing: {
  'sm': '8px',
  'md': '16px',
}

// Convert Tailwind numeric units if used:
// 1 unit = 4px (Tailwind default base)
```

If `theme.extend.spacing` is not defined, trigger the **class frequency inference** (see below).

### BorderRadius Extraction

```typescript
borderRadius: {
  'card': '1.5rem',    // → 24px
  'button': '9999px',  // Keep as-is
}
```

Convert rem → px. Store `9999` for "full" radius.

### BackgroundImage / Gradients

```typescript
backgroundImage: {
  'gradient-pink-purple': 'linear-gradient(135deg, #fe01ae 0%, #5B01DD 100%)',
}
```

Extract as-is into `rawTokens.gradient`. Named without the `gradient-` prefix in output.

### KeyFrames & Animation

Capture but do NOT add to design tokens. Store in `_meta.animations[]` for the canvas annotation only.

---

## Step 3 — Class Frequency Inference (Spacing)

Triggered when `theme.extend.spacing` is absent.

```
1. Find all .tsx/.jsx files in {projectRoot}/src/**
2. Extract all className strings (including template literals where possible)
3. Match against these patterns:
   - p-{N}, py-{N}, px-{N}, pt-{N}, pb-{N}, pl-{N}, pr-{N}
   - m-{N}, my-{N}, mx-{N}
   - gap-{N}, space-x-{N}, space-y-{N}
4. Convert N → px: multiply by 4 (Tailwind base unit)
5. Build frequency table
6. Take the top 15 unique values by frequency
7. Store in rawTokens.spacing, flag as inferred in _meta.spacingInferred = true
```

Example output from inference:
```json
{
  "spacing": {
    "1": { "value": "4px", "inferred": true },
    "2": { "value": "8px", "inferred": true },
    "4": { "value": "16px", "inferred": true },
    "5": { "value": "20px", "inferred": true },
    "6": { "value": "24px", "inferred": true },
    "8": { "value": "32px", "inferred": true },
    "10": { "value": "40px", "inferred": true },
    "12": { "value": "48px", "inferred": true },
    "16": { "value": "64px", "inferred": true },
    "20": { "value": "80px", "inferred": true },
    "24": { "value": "96px", "inferred": true },
    "25": { "value": "100px", "inferred": true },
    "30": { "value": "120px", "inferred": true }
  }
}
```

---

## Step 4 — Arbitrary Value Detection

Scan all component files for Tailwind arbitrary values and inline styles that may contain design decisions not in the config:

**Arbitrary class patterns:**
- `bg-[#191824]` → extract `#191824`
- `text-[#fe01ae]` → extract `#fe01ae`
- `p-[219px]` → extract spacing value `219`
- `w-[87px]` → extract dimension

**Inline style patterns (JSX):**
```jsx
style={{ background: 'linear-gradient(...)' }}
style={{ color: '#fe01ae' }}
style={{ boxShadow: '0 0 11px 2px rgba(0, 244, 224, 0.22)' }}
```

Match each against extracted token values. Unmatched → add to `rawTokens._gaps.hardcoded` with:
- Component file
- Property name
- Raw value
- Suggested token name

---

## Step 5 — Font Family

```typescript
fontFamily: {
  sans: ['"SF Pro Display"', '-apple-system', 'var(--font-inter-tight)', '"Inter Tight"', 'sans-serif'],
}
```

Extract the full stack as a single string. The first named font is the primary.

---

## Edge Cases

| Situation | Handling |
|---|---|
| Config uses JS variables (`const primary = '#...'`) | Best-effort extraction from the AST / string matching |
| Config imports from another file (`import tokens from './tokens'`) | Follow the import and read that file |
| Config uses CSS variables in Tailwind values (`'var(--color-brand)'`) | Store the CSS variable reference, flag in `_gaps` |
| Nested color objects > 2 levels | Flatten to 2 levels, warn |
| Same colour value in multiple tokens | Keep all — they may have different semantic roles |
