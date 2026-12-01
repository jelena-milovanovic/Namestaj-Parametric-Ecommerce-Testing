# Language and Currency

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-041 — Switch the homepage to English

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open the Serbian homepage.
2. Select English in the language control.
3. Review the main navigation and homepage text for the English version.

### Expected Result
The English version opens with translated main navigation and content.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-041](../executions/2026-12-01.md#tc-041) — Passed, reported by the tester.

---

## TC-042 — Switch the homepage to Serbian

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open the English homepage.
2. Select Serbian in the language control.
3. Review the main navigation and homepage text for the Serbian version.

### Expected Result
Serbian navigation and content are displayed.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-042](../executions/2026-12-01.md#tc-042) — Passed, reported by the tester.

---

## TC-043 — Preserve English while navigating

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Select English on the homepage.
2. Navigate to Shop, a category, and a product.
3. At each destination, inspect language indicators, navigation labels, and main content.

### Expected Result
English remains selected throughout navigation.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-043](../executions/2026-12-01.md#tc-043) — Passed, reported by the tester.

---

## TC-044 — Open English informational sections

**Type:** Functional / localization  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Select English on the homepage.
2. Open About Us, Our Collection, P Style, and Contact in turn.
3. Inspect each destination and its text for the appropriate language and content.

### Expected Result
Destinations and content correspond to the English version.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-044](../executions/2026-12-01.md#tc-044) — Passed, reported by the tester.

---

## TC-045 — Preserve product identity on language switch

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open a product and note its identity.
2. Switch to the other language from the product page.
3. Compare the destination product identity with the original.

### Expected Result
The corresponding language version of the same product opens.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-045](../executions/2026-12-01.md#tc-045) — Passed, reported by the tester.

---

## TC-046 — Display Serbian prices in RSD

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Select Serbian and open the shop categories.
2. Inspect prices on product cards and corresponding product details.
3. Check the currency labels in both locations.

### Expected Result
Prices are displayed in RSD.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-046](../executions/2026-12-01.md#tc-046) — Passed, reported by the tester.

---

## TC-047 — Display English prices in EUR

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Select English and open the shop categories.
2. Inspect prices on product cards and corresponding product details.
3. Check the currency labels in both locations.

### Expected Result
Prices are displayed in EUR.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-047](../executions/2026-12-01.md#tc-047) — Passed, reported by the tester.

---

## TC-048 — Convert EUR product prices to RSD

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.
- The configured exchange rate and rounding policy are available as a reference; do not edit production settings.

### Test Data
Same product identity and variation across languages. Record actual prices, currency, configured rate, and computed expectation on rerun; historical numeric values were not supplied.

### Steps
1. Select at least three products and record their EUR prices in English.
2. Obtain the configured conversion rate and rounding rule without changing them, then calculate expected RSD values.
3. Switch each product to Serbian and compare its RSD amount with the calculation.

### Expected Result
RSD prices are correctly converted and rounded, rather than retaining the unchanged EUR amount.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-048](../executions/2026-12-01.md#tc-048) — Passed, reported by the tester.

---

## TC-049 — Convert RSD product prices back to EUR

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.
- The configured exchange rate and rounding policy are available as a reference; do not edit production settings.

### Test Data
Same product identity and variation across languages. Record actual prices, currency, configured rate, and computed expectation on rerun; historical numeric values were not supplied.

### Steps
1. Use the same products and reference values as TC-048.
2. Switch their Serbian pages back to English.
3. Compare the returned EUR values with the reference values, allowing only the configured rounding.

### Expected Result
EUR prices are restored correctly, allowing for the configured rounding rules.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-049](../executions/2026-12-01.md#tc-049) — Passed, reported by the tester.

---

## TC-050 — Convert prices within the cart

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR → EN / EN → SR as specified

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR → EN / EN → SR as specified.
- The configured exchange rate and rounding policy are available as a reference; do not edit production settings.

### Test Data
Same product identity and variation across languages. Record actual prices, currency, configured rate, and computed expectation on rerun; historical numeric values were not supplied.

### Steps
1. Add a selected product variation to the cart and note its quantity, unit price, and subtotal.
2. Switch to the other language and currency.
3. Compare the retained item details and independently calculated converted prices and totals.

### Expected Result
Product, variation, and quantity are preserved; unit prices and totals convert correctly.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-050](../executions/2026-12-01.md#tc-050) — Passed, reported by the tester.

---
