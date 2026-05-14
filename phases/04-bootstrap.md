# Phase 4 — Figma File Bootstrap

**Input:** `config`, `componentManifest` from Phase 3
**Output:** Figma file with correct page structure ready for component builds
**MCP Tools:** `mcp_figma_create_new_file` (if new), `mcp_figma_get_design_context`, `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

---

## Step 4.0 — File Setup

### If `config.figmaTarget === 'create-new'`

```javascript
// Create a new Figma file
mcp_figma_create_new_file({ name: config.dsName + ' — Design System' })
// Store returned fileKey in config.figmaFileKey
```

### If `config.figmaTarget` is an existing URL

1. Call `mcp_figma_get_design_context` on the file
2. List existing pages
3. Note which pages already exist — do NOT recreate them

---

## Step 4.1 — Required Pages

Create the following pages if they don't already exist:

| Page Name | Emoji | Purpose |
|---|---|---|
| `🔒 _DS Components` | Lock | ALL component sets. Never used for presentation. |
| `🎨 Foundations` | Palette | Token visualisation: colours, type, spacing, radius |
| `🧱 Showcase` | Bricks | All component variants in context |
| `📋 Inventory` | Clipboard | Gap report, annotation, next steps |

```javascript
// Create pages via Plugin API
const pages = ['🔒 _DS Components', '🎨 Foundations', '🧱 Showcase', '📋 Inventory'];
pages.forEach(name => {
  if (!figma.root.children.find(p => p.name === name)) {
    figma.createPage().name = name;
  }
});
```

> ⚠️ If the file is an existing Figma file (like MMUK test file), append these pages AFTER existing pages. Never rename or delete existing pages.

---

## Step 4.2 — Component Page Layout Setup

On `🔒 _DS Components` page, create three section labels:

```
[ Atoms ]    [ Molecules ]    [ Organisms ]
```

Space them 400px apart horizontally. Place component sets under each label during Phases 5-7.

Layout:
- Atoms: x=0, y=0
- Molecules: x=2000, y=0
- Organisms: x=5000, y=0

---

## Step 4.3 — Verify

```
1. get_screenshot of each newly created page
2. Confirm pages exist, are named correctly, are in the right order
3. Fix before proceeding to Phase 5
```

---

## Step 4.4 — Report

```
Phase 4 complete — Figma File Bootstrap

✅ File: [name] (key: [key])
✅ Pages created: 🔒 _DS Components, 🎨 Foundations, 🧱 Showcase, 📋 Inventory
✅ Component page sections labelled: Atoms, Molecules, Organisms

Ready to build components.
```
