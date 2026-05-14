# Phase 2 — Token Normalisation → Figma Variables

**Input:** `rawTokens` from Phase 1, `config` from Phase 0
**Output:** Figma variable collections created in the target file
**MCP Tools:** `mcp_figma_get_variable_defs`, `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

---

## Step 2.0 — Idempotency Check

Call `mcp_figma_get_variable_defs` first. If collections already exist matching what we'd create, skip those. Never delete or overwrite existing collections.

---

## Step 2.1 — Collections to Create

| Collection | Modes | Purpose |
|---|---|---|
| `Color/Primitive` | (single) | Raw hex values — source of truth |
| `Color/Semantic` | Light, Dark | Role-based aliases into Primitive |
| `Typography` | (single) | Size, weight, lh per scale step + family |
| `Spacing` | (single) | Spacing scale in px |
| `Radius` | (single) | Corner radius values |
| `Gradient` | (single) | Gradient strings for documentation |

---

## Step 2.2 — Color/Primitive

One variable per colour. Naming: `{group}/{name}`. Type: `COLOR`.

Examples: `brand/mint` → `#00f4e0`, `brand/pink` → `#fe01ae`, `surface/base` → `#191824`, `mono/500` → `#A7A5AF`.

`rgba()` values: store with alpha channel, flag in annotation.

---

## Step 2.3 — Color/Semantic

Maps primitive → semantic roles. Two modes: `Light`, `Dark`.

Key mappings:
- `background/page`: Light `#191824` / Dark `#101010`
- `background/surface`: Light `#211a3b` / Dark `#191824`
- `text/primary`: `#FFFFFF` (both)
- `text/secondary`: `#A7A5AF` (both)
- `interactive/primary`: `#00f4e0` (both)
- `interactive/accent`: `#fe01ae` (both)
- `interactive/danger`: `#EC2253` (both)
- `border/default`: `rgba(255,255,255,0.20)` Light / `rgba(255,255,255,0.10)` Dark

> If the project only has a dark palette, Light = Dark. Flag in annotation.

---

## Step 2.4 — Typography

Type: `NUMBER` for sizes (Figma doesn't support dimension vars for text). Type: `STRING` for family.

Variables: `family/sans`, `scale/{name}/size`, `scale/{name}/lineHeight`, `scale/{name}/weight`, `scale/{name}/letterSpacing`.

For clamp values: use the **max value** in px. Flag in annotation.

---

## Step 2.5 — Spacing

Type: `NUMBER`. Name = Tailwind unit (e.g. `4` = 16px). Store as pixel value.

Common values: 4, 8, 16, 20, 24, 32, 40, 48, 64, 80, 96, 100, 120.

---

## Step 2.6 — Radius

Type: `NUMBER`. Values: `none` (0), `sm` (4), `md` (8), `card` (24), `button` (9999).

---

## Step 2.7 — Gradient (STRING)

Figma has no native gradient variable type. Store as `STRING` for docs. Actual gradient fills in components use `Color/Primitive` tokens directly.

---

## Step 2.8 — Verify After Each Collection

```
After each mcp_figma_use_figma:
  1. get_screenshot
  2. Confirm: collections visible, named correctly, no duplicates
  3. Fix before proceeding
```

---

## Step 2.9 — Report

```
Phase 2 complete — Figma Variables

✅ Color/Primitive: N variables
✅ Color/Semantic: N variables (Light + Dark)
✅ Typography: N variables
✅ Spacing: N variables
✅ Radius: N variables
✅ Gradient: N variables

Total: N variables across N collections.
```
