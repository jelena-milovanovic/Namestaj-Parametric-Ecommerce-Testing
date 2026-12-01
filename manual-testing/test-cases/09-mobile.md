# Mobile Layout and Functionality

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-075 — Fit the homepage to the phone screen

**Type:** Functional / mobile usability  
**Priority:** P1  
**Environment:** M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Use the physical Honor 70 in Chrome at its normal viewport; browser version and exact viewport were not recorded for the original run.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open the homepage in Chrome on the Honor 70.
2. Scroll through the full page.
3. Inspect text, images, and page width for clipping and unintended horizontal scrolling.

### Expected Result
Text and images fit the screen without unintended horizontal scrolling.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-075](../executions/2026-12-01.md#tc-075) — Passed, reported by the tester.

---

## TC-076 — Operate the mobile menu

**Type:** Functional / mobile usability  
**Priority:** P1  
**Environment:** M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Use the physical Honor 70 in Chrome at its normal viewport; browser version and exact viewport were not recorded for the original run.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open the homepage on the Honor 70.
2. Open the mobile menu and select Shop.
3. Reopen and close the menu, then check that content and controls remain accessible.

### Expected Result
Navigation and menu controls work, and content is not permanently obscured.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-076](../executions/2026-12-01.md#tc-076) — Passed, reported by the tester.

---

## TC-077 — Display mobile categories and products

**Type:** Functional / mobile usability  
**Priority:** P1  
**Environment:** M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Use the physical Honor 70 in Chrome at its normal viewport; browser version and exact viewport were not recorded for the original run.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open Shop on the Honor 70.
2. Open a category and a product.
3. Inspect card layout, text readability, images, and access to controls without overlap.

### Expected Result
Product cards and details are readable, with accessible controls and no overlapping elements.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-077](../executions/2026-12-01.md#tc-077) — Passed, reported by the tester.

---

## TC-078 — Add a mirror variation on mobile

**Type:** Functional / mobile usability  
**Priority:** P1  
**Environment:** M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.
- Use the physical Honor 70 in Chrome at its normal viewport; browser version and exact viewport were not recorded for the original run.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open Parametarsko ogledalo on the Honor 70.
2. Select a colour and add one unit to the cart.
3. Open the cart and compare its product and variation with the selection.

### Expected Result
Colour selection works, and the correct variation appears in the cart.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-078](../executions/2026-12-01.md#tc-078) — Passed, reported by the tester.

---

## TC-079 — Update mobile cart and open checkout

**Type:** Functional / mobile usability  
**Priority:** P1  
**Environment:** M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.
- Use the physical Honor 70 in Chrome at its normal viewport; browser version and exact viewport were not recorded for the original run.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Prepare a non-empty cart on the Honor 70.
2. Change a whole-number quantity and apply the update.
3. Check the calculation and open checkout to inspect field and order-review layout without submitting.

### Expected Result
Calculations update correctly, and the form and order review fit the screen.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-079](../executions/2026-12-01.md#tc-079) — Passed, reported by the tester.

---

## TC-080 — Use mobile language and scroll controls

**Type:** Functional / mobile usability  
**Priority:** P2  
**Environment:** M — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.
- Use the physical Honor 70 in Chrome at its normal viewport; browser version and exact viewport were not recorded for the original run.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. On the Honor 70 homepage, switch between Serbian and English.
2. In each language, use Contact navigation and inspect the contact section.
3. Use the back-to-top arrow and check that the language control and top navigation remain accessible.

### Expected Result
Language switching is accessible, contact details are visible, and the back-to-top control works.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-080](../executions/2026-12-01.md#tc-080) — Passed, reported by the tester.

---
