# Figma Plugin API Patterns

Tested code patterns for use inside `mcp_figma_use_figma` calls.
Always wrap in an async IIFE. Always handle errors.

---

## Pattern 1 — Create a Variable Collection with Modes

```javascript
async function createCollection() {
  const collection = figma.variables.createVariableCollection('Color/Primitive');
  
  // Rename default mode
  const defaultModeId = collection.defaultModeId;
  collection.renameMode(defaultModeId, 'Default');
  
  // Add a second mode (for dark/light)
  const darkModeId = collection.addMode('Dark');
  
  return { collection, defaultModeId, darkModeId };
}
```

---

## Pattern 2 — Create a Color Variable and Set Values

```javascript
async function createColorVariable(collection, modeId, name, hexValue) {
  const variable = figma.variables.createVariable(name, collection, 'COLOR');
  
  // Parse hex to Figma RGB (0-1 range)
  const r = parseInt(hexValue.slice(1, 3), 16) / 255;
  const g = parseInt(hexValue.slice(3, 5), 16) / 255;
  const b = parseInt(hexValue.slice(5, 7), 16) / 255;
  
  variable.setValueForMode(modeId, { r, g, b, a: 1 });
  return variable;
}

// For rgba values:
async function createColorVariableRGBA(collection, modeId, name, r, g, b, a) {
  const variable = figma.variables.createVariable(name, collection, 'COLOR');
  variable.setValueForMode(modeId, { r: r/255, g: g/255, b: b/255, a });
  return variable;
}
```

---

## Pattern 3 — Create a Number Variable (Spacing, Radius, Font Size)

```javascript
async function createNumberVariable(collection, modeId, name, value) {
  const variable = figma.variables.createVariable(name, collection, 'FLOAT');
  variable.setValueForMode(modeId, value); // Pass the number directly
  variable.description = `${value}px`;
  return variable;
}
```

---

## Pattern 4 — Bind a Variable to a Node Fill

```javascript
async function bindFillToVariable(node, variableName) {
  const variable = figma.variables.getVariableByName(variableName);
  if (!variable) {
    console.error(`Variable not found: ${variableName}`);
    return;
  }
  
  const fill = { type: 'SOLID', color: { r: 0, g: 0, b: 0 } }; // Placeholder
  node.fills = [figma.variables.setBoundVariableForPaint(fill, 'color', variable)];
}
```

---

## Pattern 5 — Bind a Variable to Padding/Gap

```javascript
async function bindSpacingToVariable(node, property, variableName) {
  // property: 'paddingLeft' | 'paddingRight' | 'paddingTop' | 'paddingBottom' | 'itemSpacing'
  const variable = figma.variables.getVariableByName(variableName);
  if (!variable) return;
  node.setBoundVariable(property, variable);
}
```

---

## Pattern 6 — Create a Component with Auto Layout

```javascript
async function createAtomComponent(name) {
  const component = figma.createComponent();
  component.name = name;
  
  // Set auto layout BEFORE adding children
  component.layoutMode = 'HORIZONTAL';
  component.primaryAxisSizingMode = 'AUTO';
  component.counterAxisSizingMode = 'AUTO';
  component.itemSpacing = 8;
  component.paddingLeft = 24;
  component.paddingRight = 24;
  component.paddingTop = 12;
  component.paddingBottom = 12;
  
  // Add a text child
  const label = figma.createText();
  await figma.loadFontAsync({ family: 'Inter', style: 'Bold' });
  label.characters = 'Label';
  component.appendChild(label);
  
  return component;
}
```

---

## Pattern 7 — Create a ComponentSet from Multiple Components

```javascript
async function createComponentSet(components, setName) {
  // Each component.name must follow 'Prop=Value, Prop=Value' format
  components[0].name = 'Variant=Primary, Size=md, State=Default';
  components[1].name = 'Variant=Ghost, Size=md, State=Default';
  // etc.
  
  const set = figma.combineAsVariants(components, figma.currentPage);
  set.name = setName; // e.g. 'Button'
  
  return set;
}
```

---

## Pattern 8 — Switch Page and Position a Node

```javascript
async function switchToPage(pageName) {
  const page = figma.root.children.find(p => p.name === pageName);
  if (!page) throw new Error(`Page not found: ${pageName}`);
  figma.currentPage = page;
  return page;
}

function positionNode(node, x, y) {
  node.x = x;
  node.y = y;
}
```

---

## Pattern 9 — Create an Instance of a Component

```javascript
async function createInstance(componentSetName, variantName) {
  // Find the component set
  const set = figma.currentPage.findOne(
    n => n.name === componentSetName && n.type === 'COMPONENT_SET'
  );
  if (!set) throw new Error(`ComponentSet not found: ${componentSetName}`);
  
  // Find the specific variant
  const variant = set.children.find(c => c.name === variantName);
  if (!variant) {
    // Fall back to default variant
    return set.defaultVariant.createInstance();
  }
  
  return variant.createInstance();
}
```

---

## Pattern 10 — Bind Corner Radius to Variable

```javascript
async function bindRadiusToVariable(node, variableName) {
  const variable = figma.variables.getVariableByName(variableName);
  if (!variable) return;
  node.setBoundVariable('topLeftRadius', variable);
  node.setBoundVariable('topRightRadius', variable);
  node.setBoundVariable('bottomLeftRadius', variable);
  node.setBoundVariable('bottomRightRadius', variable);
}
```

---

## Pattern 11 — Create a Text Style Bound to Typography Variables

```javascript
async function createTextNode(content, scaleKey) {
  const text = figma.createText();
  
  // Load font first (required before setting characters)
  const sizeVar = figma.variables.getVariableByName(`Typography/scale/${scaleKey}/size`);
  const weightVar = figma.variables.getVariableByName(`Typography/scale/${scaleKey}/weight`);
  
  const size = sizeVar ? sizeVar.valuesByMode[Object.keys(sizeVar.valuesByMode)[0]] : 16;
  const weight = weightVar ? String(weightVar.valuesByMode[Object.keys(weightVar.valuesByMode)[0]]) : '400';
  
  const fontStyle = weight === '900' || weight === '800' ? 'Black' :
                    weight === '700' ? 'Bold' :
                    weight === '600' ? 'SemiBold' : 'Regular';
  
  await figma.loadFontAsync({ family: 'Inter', style: fontStyle });
  text.characters = content;
  text.fontSize = size;
  
  return text;
}
```

---

## Common Errors and Fixes

| Error | Cause | Fix |
|---|---|---|
| `Cannot set property on non-auto-layout frame` | Setting itemSpacing/padding on frame without layoutMode | Set `frame.layoutMode = 'HORIZONTAL'` first |
| `Variable not found` | Wrong name format | Use exact name with slashes: `'Color/Primitive/brand/mint'` |
| `Cannot read property of null` | `findOne` returned null | Always null-check before calling methods |
| `Font not loaded` | Setting text content before loadFontAsync | Always await `figma.loadFontAsync()` first |
| `Cannot combineAsVariants on nodes from different pages` | Mixed page nodes | Ensure all components are on the same page |
| `Height collapsed to 0` | Missing `primaryAxisSizingMode = 'AUTO'` | Set sizing mode after setting layoutMode |
