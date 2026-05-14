# W3C Design Token Community Group (DTCG) Format Reference

Used in Phase 10 (Token Export) to produce a `tokens.json` compatible with Token Studio, Style Dictionary, and other DTCG consumers.

Spec: https://design-tokens.org/format/1.0

---

## File Structure

```json
{
  "$schema": "https://design-tokens.org/format/1.0",
  "_readme": "Human-readable note about the file",
  "[group]": {
    "[subgroup]": {
      "[name]": {
        "$value": "...",
        "$type": "color | dimension | fontFamily | fontWeight | number | string | shadow",
        "$description": "Optional human-readable description"
      }
    }
  }
}
```

---

## Type Reference

| `$type` | Used For | Example `$value` |
|---|---|---|
| `color` | Colour tokens | `"#00f4e0"` or `"rgba(255,255,255,0.2)"` |
| `dimension` | Sizes, spacing, radius, font-size | `"16px"` or `"1.5rem"` |
| `fontFamily` | Font stack | `"\"Inter\", sans-serif"` |
| `fontWeight` | Font weight | `"700"` or `"bold"` |
| `number` | Unitless numbers | `1.5` (line-height) |
| `shadow` | Box/drop shadow | `"0 4px 8px rgba(0,0,0,0.2)"` |
| `string` | Arbitrary strings (gradient docs) | `"linear-gradient(...)"` |
| `boolean` | Flags | `true` |

---

## Nesting Groups

Groups can be nested freely. Token Studio and Style Dictionary respect the full nesting path as the token name:

```json
{
  "color": {
    "brand": {
      "mint": { "$value": "#00f4e0", "$type": "color" }
    }
  }
}
```

Token name: `color.brand.mint` (dot-separated path).

In Figma variables: use `/` as separator → `Color/brand/mint`.

---

## Alias References

Tokens can reference other tokens using `{path.to.token}` syntax:

```json
{
  "color": {
    "semantic": {
      "interactive-primary": {
        "$value": "{color.brand.mint}",
        "$type": "color"
      }
    }
  }
}
```

Use aliases for semantic → primitive mappings in Phase 10.

---

## Composite Tokens (Typography)

```json
{
  "typography": {
    "display": {
      "$value": {
        "fontFamily": "{typography.family.sans}",
        "fontSize": "96px",
        "fontWeight": "900",
        "lineHeight": "1",
        "letterSpacing": "-0.02em"
      },
      "$type": "typography"
    }
  }
}
```

---

## vibe-to-ds Conventions

1. All dimension values use `px` (not `rem`) — converts from Tailwind rem at 1rem=16px baseline
2. Clamp values store the **max value** only, with a `$description` noting the original clamp expression
3. Gradients stored as `$type: "string"` (no DTCG gradient type yet — future spec)
4. Spacing keys match Tailwind unit names (e.g. `"4"` = 16px, `"6"` = 24px)
5. `_readme` key at root level contains generation metadata
