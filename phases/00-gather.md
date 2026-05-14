# Phase 0 — Information Gathering

> ⛔ **BLOCKING** — Do NOT proceed to Phase 1 until the user has provided all required inputs.
> If the user says "defaults" or provides partial info, use defaults and confirm before proceeding.

---

## Required Inputs

Present these questions. Accept all answers before starting Phase 1.

| # | Input | Default | Notes |
|---|---|---|---|
| 1 | **Project root path** | — | Absolute path to React project root. Required. |
| 2 | **CSS approach** | `tailwind` | `tailwind` / `css-modules` / `css-vars` / `styled-components` / `auto-detect` |
| 3 | **Token file** | `none` | Path to existing `tokens.json`, `theme.ts`, `variables.css`, etc. Or `none` to extract from scratch. |
| 4 | **Figma target** | `create-new` | Full Figma file URL or `create-new` |
| 5 | **DS name** | Derived from project root folder name | Used in Figma file title + annotation |
| 6 | **Dark mode** | `yes` | Whether to generate dual-mode semantic colour variables |
| 7 | **Component scope** | `all` | `all` or a comma-separated list of component names to build |

---

## Example Prompts That Trigger This Skill

- `"Extract a design system from /projects/my-app into figma.com/design/abc123"`
- `"Build me a Figma DS from this React codebase"`
- `"vibe-to-ds /projects/my-app"`
- `"Reverse-engineer my React app into Figma"`

---

## Config Object

Once inputs are collected, assemble a config object. Confirm with the user before proceeding.

```json
{
  "projectRoot": "/absolute/path/to/project",
  "cssApproach": "tailwind",
  "tokenFile": null,
  "figmaTarget": "https://www.figma.com/design/FILE_KEY/...",
  "figmaFileKey": "FILE_KEY",
  "dsName": "My Project DS",
  "darkMode": true,
  "componentScope": "all"
}
```

---

## Figma File Key Extraction

If the user provides a Figma URL, extract the file key:

```
https://www.figma.com/design/oD6RbMHBlerX2ugeNslZfk/My-File?node-id=0-1
                              ^^^^^^^^^^^^^^^^^^^^^^^^
                              This is the file key
```

Store as `config.figmaFileKey`.

---

## Silent Defaults (Not Asked)

- Spacing inference: enabled (inferred from class frequency if not in config)
- Annotation page: always created
- Token export: always written to `{projectRoot}/tokens.json`
- Component manifest confirmation: always required before Figma writes

---

## Pre-flight Checks

Before Phase 1, verify:
1. Project root path exists on disk
2. If `css-approach: tailwind`, check that `tailwind.config.ts` or `tailwind.config.js` exists at root or one level up
3. If Figma target provided, confirm file key is extractable from the URL
4. If `create-new`, note that `mcp_figma_create_new_file` will be called in Phase 4

If any check fails, report the issue and ask for a corrected value. Do not proceed with invalid config.
