# Shopping Cart

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-051 — Add one item to an empty cart

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Empty the cart using its remove controls.
2. Open a purchasable product, select required options, and add one unit.
3. Open the cart and inspect the name, variation, price, and quantity.

### Expected Result
The cart displays the product, its price, and quantity 1.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-051](../executions/2026-12-01.md#tc-051) — Passed, reported by the tester.

---

## TC-052 — Add a second product

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Prepare a cart containing one product.
2. Open a different product, select required options, and add one unit.
3. Inspect both cart items and their individual details.

### Expected Result
Both products appear with their correct details.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-052](../executions/2026-12-01.md#tc-052) — Passed, reported by the tester.

---

## TC-053 — Add the same variation again

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Prepare a cart with one unit of a selected product variation.
2. Return to the same product and add the same variation again.
3. Inspect the combined quantity and calculated amount in the cart.

### Expected Result
The resulting quantity and price calculation reflect the total number of added units.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-053](../executions/2026-12-01.md#tc-053) — Passed, reported by the tester.

---

## TC-054 — Keep two colours distinguishable

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Start with an empty cart and open a variable product.
2. Add one colour, then add the same product with a different colour.
3. Inspect the cart to verify that both variations and their quantities are distinguishable.

### Expected Result
The variations remain distinguishable in the cart with the correct quantities.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-054](../executions/2026-12-01.md#tc-054) — Passed, reported by the tester.

---

## TC-055 — Increase cart quantity

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Quantity transition: 1 → 2 (TC-055) or 2 → 1 (TC-056). Use the displayed unit price as the calculation reference.

### Steps
1. Prepare a cart with one unit of a product.
2. Set its quantity to 2 and apply the update if required.
3. Compare the line amount and subtotal with the unit price multiplied by 2.

### Expected Result
Quantity, line amount, and cart subtotal update correctly.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-055](../executions/2026-12-01.md#tc-055) — Passed, reported by the tester.

---

## TC-056 — Decrease cart quantity

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Quantity transition: 1 → 2 (TC-055) or 2 → 1 (TC-056). Use the displayed unit price as the calculation reference.

### Steps
1. Prepare a cart with two units of a product.
2. Set its quantity to 1 and apply the update if required.
3. Compare the line amount and subtotal with the one-unit value.

### Expected Result
The line amount and cart subtotal return to the correct values.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-056](../executions/2026-12-01.md#tc-056) — Passed, reported by the tester.

---

## TC-057 — Reject a negative quantity

**Type:** Functional — negative input validation  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Negative integer, for example -1. Example supplied for repeatability; original entered value was not recorded.

### Steps
1. Prepare a cart with a valid positive quantity.
2. Attempt to enter a negative value and apply the change if the control permits.
3. Inspect validation and confirm that no negative quantity or negative amount is accepted.

### Expected Result
A negative quantity is rejected, and no negative amount is calculated.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-057](../executions/2026-12-01.md#tc-057) — Passed, reported by the tester.

---

## TC-058 — Reject alphabetic quantity input

**Type:** Functional — negative input validation  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Alphabetic input, for example abc. Example supplied for repeatability; original entered string was not recorded.

### Steps
1. Prepare a cart with a product.
2. Attempt to enter letters in its quantity field and apply the change if possible.
3. Inspect input handling and confirm that totals remain valid.

### Expected Result
Invalid input is prevented or flagged without producing an incorrect calculation.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-058](../executions/2026-12-01.md#tc-058) — Passed, reported by the tester.

---

## TC-059 — Reject fractional quantities for unit products

**Type:** Functional — negative input validation  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Quantity 1.5, using the decimal notation accepted by the field.

### Steps
1. Prepare a cart with a product sold by whole units.
2. Attempt a quantity of 1.5 using the field's accepted decimal notation.
3. Apply the update if possible and inspect quantity validation and the resulting amount.

### Expected Result
A fractional unit cannot be purchased.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-059](../executions/2026-12-01.md#tc-059) — Passed, reported by the tester.

---

## TC-060 — Calculate a multi-item subtotal

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Two different products, with different positive integer quantities. Record unit prices and use subtotal = sum(unit price × quantity).

### Steps
1. Add two different products with different whole-number quantities.
2. Record each current unit price and independently calculate the sum of price multiplied by quantity.
3. Compare the product subtotal with the cart and inspect any separately labelled charges.

### Expected Result
The cart subtotal equals the sum of unit price multiplied by quantity; additional charges are clearly separated.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-060](../executions/2026-12-01.md#tc-060) — Passed, reported by the tester.

---

## TC-061 — Remove one of several items

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Prepare a cart with at least two distinct items.
2. Remove one selected item.
3. Confirm that the other item remains unchanged and recalculate the subtotal.

### Expected Result
Only the selected item is removed, and the subtotal updates correctly.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-061](../executions/2026-12-01.md#tc-061) — Passed, reported by the tester.

---

## TC-062 — Empty the cart

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Prepare a cart containing products.
2. Remove every remaining item.
3. Inspect the empty-cart message and any displayed product total.

### Expected Result
An empty-cart message is displayed, with no remaining product amount.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-062](../executions/2026-12-01.md#tc-062) — Passed, reported by the tester.

---
