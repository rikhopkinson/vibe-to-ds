# Figma Plugin API — Rules & Constraints

> Read this file BEFORE the first `mcp_figma_use_figma` call. These rules prevent the most common failures.

---

## Variable Binding Rules

1. **Never hardcode hex values in fills or strokes.** Always bind to a variable:
   ```javascript
   // ❌ Wrong
   node.fills = [{ type: 'SOLID', color: { r: 0, g: 0.957, b: 0.878 } }];
   
   // ✅ Correct
   const variable = figma.variables.getVariableByName('Color/Primitive/brand/mint');
   figma.variables.setBoundVariableForPaint(fill, 'color', variable);
   ```

2. **Variable collections must exist before creating variables.** Create collections first, then variables.

3. **Variable modes must be created before setting mode-specific values.** Add the mode to the collection, then set values per mode.

4. **NUMBER variables for spacing/radius/font-size.** Figma doesn't have a DIMENSION variable type. Use NUMBER and document the unit (px) in the variable description.

5. **STRING variables for font family and gradients.** These cannot be bound to node properties directly — they are documentation references only.

---

## Auto Layout Rules

6. **Auto layout must be set before children are added to a frame:**
   ```javascript
   const frame = figma.createFrame();
   frame.layoutMode = 'HORIZONTAL'; // Set this first
   frame.itemSpacing = 16;
   frame.paddingLeft = 24;
   frame.appendChild(child); // Then add children
   ```

7. **`primaryAxisSizingMode` and `counterAxisSizingMode`:**
   - `'AUTO'` = hug contents
   - `'FIXED'` = fixed size (must set width/height after)
   - For fill-container: set on the child node, not the parent.

8. **Fill-container on children:**
   ```javascript
   child.layoutSizingHorizontal = 'FILL'; // Must be inside an auto-layout parent
   ```

---

## Component Rules

9. **`createComponent()` creates a single component. `createComponentSet()` groups them:**
   ```javascript
   const v1 = figma.createComponent();
   const v2 = figma.createComponent();
   const set = figma.combineAsVariants([v1, v2], figma.currentPage);
   ```

10. **ComponentSet property names must follow the format `PropertyName=Value`:**
    ```javascript
    v1.name = 'Variant=Primary, Size=md, State=Default';
    v2.name = 'Variant=Ghost, Size=md, State=Default';
    ```

11. **Instance swapping:** When building molecules/organisms, use `createInstance()` on atom components, not recreate the structure:
    ```javascript
    const buttonComponent = figma.currentPage.findOne(n => n.name === 'Button' && n.type === 'COMPONENT_SET');
    const instance = buttonComponent.defaultVariant.createInstance();
    ```

---

## Screenshot Verification

12. **Always call `get_screenshot` after every `use_figma` call** that adds or modifies nodes. Do not chain 3+ write calls without an intermediate screenshot.

13. **Common visual failures to check in screenshot:**
    - Collapsed frames (height = 0) — usually missing `primaryAxisSizingMode = 'AUTO'`
    - White fills instead of variable fills — variable binding failed silently
    - Overlapping nodes — missing auto layout
    - Text overflow — fixed-size text frame with no wrapping

---

## Page Switching

14. **Switch to the correct page before creating nodes:**
    ```javascript
    const componentsPage = figma.root.children.find(p => p.name === '🔒 _DS Components');
    figma.currentPage = componentsPage;
    ```

---

## Error Handling

15. If `use_figma` returns an error:
    - Read the error message carefully
    - Common causes: variable not found by name, wrong node type for operation, incorrect mode ID
    - Fix the specific line — do not retry the entire script
    - Never delete existing nodes to work around errors

---

## Performance

16. Batch variable creation into a single `use_figma` call where possible. Creating 50 variables in one call is much faster than 50 separate calls.

17. Large `combineAsVariants()` calls (>20 components) can time out. Split into batches of 10-12.
