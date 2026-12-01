# Product Details and Variations

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-027 — Open all product details pages

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Start from the shop categories.
2. Open each product and compare its heading with the originating card.
3. Repeat across the catalogue and note any page errors.

### Expected Result
Each page opens without an error and displays the selected product's name.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-027](../executions/2026-12-01.md#tc-027) — Passed, reported by the tester.

---

## TC-028 — Match listing and detail prices

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. For each product, note the listing price and selected currency.
2. Open its details and compare the equivalent price or variation range.
3. Keep currency and variation consistent and repeat for all products.

### Expected Result
Prices match; a price range is acceptable where variations have different prices.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-028](../executions/2026-12-01.md#tc-028) — Passed, reported by the tester.

---

## TC-029 — Review product descriptions

**Type:** Content / visual inspection  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Open each product details page.
2. Read the description and available specifications.
3. Compare them with the intended product and check readability.

### Expected Result
Content is readable and belongs to the corresponding product.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-029](../executions/2026-12-01.md#tc-029) — Passed, reported by the tester.

---

## TC-030 — Load product images

**Type:** Content / visual inspection  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Open each product details page.
2. Inspect the main image and all additional images.
3. Confirm that images load and depict the selected product.

### Expected Result
Images load and show the correct product.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-030](../executions/2026-12-01.md#tc-030) — Passed, reported by the tester.

---

## TC-031 — Navigate product image galleries

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Open a product containing more than one gallery image.
2. Select each thumbnail or use the gallery arrows.
3. Compare the main image with the chosen thumbnail or next image.

### Expected Result
The main image changes to match the selected image.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-031](../executions/2026-12-01.md#tc-031) — Passed, reported by the tester.

---

## TC-032 — Enlarge a product image

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.
- Product image enlargement is supported. If absent on a rerun, record N/A (or Not run for submission-only email validation), not Passed.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Open a product with an image enlargement control.
2. Open the enlarged image and inspect it.
3. Close the viewer and interact with the product page again.

### Expected Result
The image displays correctly, and normal page interaction resumes after closing it.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-032](../executions/2026-12-01.md#tc-032) — Passed, reported by the tester.

---

## TC-033 — Select the white mirror variation

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open Parametarsko ogledalo through Shop > Ogledala.
2. Select the white colour option.
3. Inspect the selected-option indicator and main product image.

### Expected Result
White is selected, and the image shows the white variation.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-033](../executions/2026-12-01.md#tc-033) — Passed, reported by the tester.

---

## TC-034 — Change the mirror from white to brown

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open Parametarsko ogledalo and select white.
2. Change the selection to brown.
3. Compare the new selection indicator and image with the prior state.

### Expected Result
The selection and image change to brown.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-034](../executions/2026-12-01.md#tc-034) — Passed, reported by the tester.

---

## TC-035 — Select the black mirror variation

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open Parametarsko ogledalo.
2. Select the black colour option.
3. Inspect the selected-option indicator and image.

### Expected Result
The selection and image show the black variation.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-035](../executions/2026-12-01.md#tc-035) — Passed, reported by the tester.

---

## TC-036 — Select the beige mirror variation

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open Parametarsko ogledalo.
2. Select the beige colour option.
3. Inspect the selected-option indicator and image.

### Expected Result
The selection and image show the beige variation.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-036](../executions/2026-12-01.md#tc-036) — Passed, reported by the tester.

---

## TC-037 — Preview a custom RAL colour

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open Parametarsko ogledalo.
2. Select the custom RAL option.
3. Check that RAL remains selected and that the image uses the intended natural-finish preview.

### Expected Result
RAL remains selected, and the natural preview image appears as intended.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-037](../executions/2026-12-01.md#tc-037) — Passed, reported by the tester.

---

## TC-038 — Switch mirror colours repeatedly

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open Parametarsko ogledalo.
2. Switch through white, brown, black, and beige, then return to an earlier colour.
3. After each selection, compare the selected option with the displayed image.

### Expected Result
The image and selected option consistently match the latest selection.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-038](../executions/2026-12-01.md#tc-038) — Passed, reported by the tester.

---

## TC-039 — Require a variation before adding to cart

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.
- The required colour can be left unselected. If absent on a rerun, record N/A (or Not run for submission-only email validation), not Passed.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Open a variable product without a preselected colour, or clear the selection if a reset control is available.
2. Leave the required colour unselected and attempt Add to cart.
3. Inspect the button or warning and confirm that no unspecified variation is added.

### Expected Result
Adding is prevented or a clear selection warning is displayed.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-039](../executions/2026-12-01.md#tc-039) — Passed, reported by the tester.

---

## TC-040 — Add a selected variation to the cart

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.

### Test Data
Parametarsko ogledalo; available white, brown, black, beige, and custom RAL options, as relevant to the case. RAL uses a natural-finish preview.

### Steps
1. Start with an empty cart and open Parametarsko ogledalo.
2. Select an available colour, note the selection, and add one unit.
3. Open the cart and compare the product name, variation, and quantity with the selection.

### Expected Result
The cart contains the correct product and selected variation.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-040](../executions/2026-12-01.md#tc-040) — Passed, reported by the tester.

---
