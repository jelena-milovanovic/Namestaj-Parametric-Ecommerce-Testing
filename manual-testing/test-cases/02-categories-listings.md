# Categories and Product Listings

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-011 — Follow homepage category cards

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
1. Open the homepage category section.
2. For each displayed card, note its label and click it.
3. Check the destination against the intended shop destination, then return and repeat for the remaining cards.

### Expected Result
Each card opens its intended destination in the shop.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-011](../executions/2026-12-01.md#tc-011) — Passed, reported by the tester.

---

## TC-012 — Display shop categories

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
1. Open https://namestajparametric.com/products/.
2. Inspect every category card, scrolling as needed.
3. Check that each card has a visible name and a loaded image.

### Expected Result
Category names and images display without empty or broken cards.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-012](../executions/2026-12-01.md#tc-012) — Passed, reported by the tester.

---

## TC-013 — Display products by category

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
1. Open Shop and select a category.
2. Compare the listed products with the intended category membership.
3. Repeat for every category, including any additional listing pages.

### Expected Result
Each category displays the products assigned to it.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-013](../executions/2026-12-01.md#tc-013) — Passed, reported by the tester.

---

## TC-014 — Validate category product counts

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
1. Record the count displayed beside a category name.
2. Open that category and count listed products across all pages.
3. Compare the counts and repeat for the remaining categories with displayed counts.

### Expected Result
Displayed counts match the products in the category.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-014](../executions/2026-12-01.md#tc-014) — Passed, reported by the tester.

---

## TC-015 — Display complete product cards

**Type:** Content / visual inspection  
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
1. Open each product category.
2. Inspect the name, image, and price on every product card.
3. Check that each displayed value belongs to that product.

### Expected Result
Each product card displays the correct name, image, and price.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-015](../executions/2026-12-01.md#tc-015) — Passed, reported by the tester.

---

## TC-016 — Open a product through its image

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
1. Open a category listing and note a product name.
2. Click that product's image.
3. Compare the product details heading with the selected card.

### Expected Result
The details page for that product opens.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-016](../executions/2026-12-01.md#tc-016) — Passed, reported by the tester.

---

## TC-017 — Open a product through its title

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
1. Open a category listing and choose a product.
2. Click its name and note the destination.
3. Return and click its image, then compare both destinations.

### Expected Result
The same product details page opens as when clicking its image.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-017](../executions/2026-12-01.md#tc-017) — Passed, reported by the tester.

---

## TC-018 — Navigate back through a breadcrumb

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant catalogue pages and products are published.
- A category breadcrumb is present. If absent on a rerun, record N/A (or Not run for submission-only email validation), not Passed.

### Test Data
Products and categories present in the catalogue at execution time. For a rerun, record the chosen names and URLs; the original item-level inventory was not supplied.

### Steps
1. Open a product from its category.
2. Locate the category breadcrumb and click it.
3. Confirm that the original category listing opens.

### Expected Result
The corresponding category page opens.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-018](../executions/2026-12-01.md#tc-018) — Passed, reported by the tester.

---

## TC-019 — Follow popular-product links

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
1. Locate the Popularni Proizvodi section.
2. Note an item's name and follow its link.
3. Compare the destination product, then repeat for the other items in the section.

### Expected Result
Each item opens its corresponding product page.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-019](../executions/2026-12-01.md#tc-019) — Passed, reported by the tester.

---

## TC-020 — Default offer-gallery selection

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
1. Navigate freshly to https://namestajparametric.com/nasa-ponuda/.
2. Inspect the active gallery category before interacting.
3. Check that Sve is selected and the unfiltered gallery is displayed.

### Expected Result
All / Sve is selected by default, and all gallery items are displayed.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-020](../executions/2026-12-01.md#tc-020) — Passed, reported by the tester.

---
