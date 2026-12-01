# Offer Gallery and Sorting

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-021 — Filter the offer gallery by category

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open Naša ponuda.
2. Select a gallery category and inspect its visible images.
3. Repeat for each category and compare images against their intended category membership.

### Expected Result
Only images assigned to the selected category remain visible.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-021](../executions/2026-12-01.md#tc-021) — Passed, reported by the tester.

---

## TC-022 — Restore all gallery items

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open Naša ponuda and note the unfiltered gallery.
2. Select a category to reduce the gallery.
3. Click Sve and compare the restored gallery with its initial state.

### Expected Result
The complete gallery is displayed again.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-022](../executions/2026-12-01.md#tc-022) — Passed, reported by the tester.

---

## TC-023 — Switch gallery filters repeatedly

**Type:** Functional  
**Priority:** P3  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open Naša ponuda.
2. Switch between several available categories, returning to an earlier selection.
3. After each switch, compare the active label with visible images and check for duplicates.

### Expected Result
The highlighted category and displayed images remain consistent, without duplicated items.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-023](../executions/2026-12-01.md#tc-023) — Passed, reported by the tester.

---

## TC-024 — Open and close a gallery image

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Gallery image enlargement is supported. If absent on a rerun, record N/A (or Not run for submission-only email validation), not Passed.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open Naša ponuda and choose an image with an enlargement control.
2. Open the enlarged image and compare it with the selected thumbnail.
3. Close the viewer and confirm that the gallery remains usable.

### Expected Result
The selected image opens correctly, and the enlarged view can be closed.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-024](../executions/2026-12-01.md#tc-024) — Passed, reported by the tester.

---

## TC-025 — Sort products by price

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.
- Price sorting is offered on the selected listing. If absent on a rerun, record N/A (or Not run for submission-only email validation), not Passed.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Open a category containing products with different prices.
2. Select ascending price order and read the prices from first to last.
3. Select descending order and compare the resulting sequence, including any additional pages.

### Expected Result
Displayed prices follow the selected order.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-025](../executions/2026-12-01.md#tc-025) — Passed, reported by the tester.

---

## TC-026 — Filter products by price range

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.
- A price-range filter is present on the selected listing. If absent on a rerun, record N/A (or Not run for submission-only email validation), not Passed.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Open a listing with a price-range filter and note the original products.
2. Set a range that includes some products and excludes others, then apply it.
3. Compare displayed prices with the selected bounds, clear the filter, and compare with the original listing.

### Expected Result
Products within the range are shown; removing the filter restores the full listing.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-026](../executions/2026-12-01.md#tc-026) — Passed, reported by the tester.

---
