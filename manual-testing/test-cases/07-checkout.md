# Checkout Without Order Submission

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-063 — Open checkout from the cart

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
1. Prepare a non-empty cart with valid product options.
2. Use the checkout navigation control.
3. Inspect the customer form and order review without submitting the order.

### Expected Result
Checkout loads with the customer form and order review visible.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-063](../executions/2026-12-01.md#tc-063) — Passed, reported by the tester.

---

## TC-064 — Match checkout with the cart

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
1. Record cart products, variations, quantities, and product subtotal.
2. Proceed to checkout.
3. Compare the order-review values with the recorded cart values, separating any additional charges.

### Expected Result
Products, variations, quantities, and subtotal match.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-064](../executions/2026-12-01.md#tc-064) — Passed, reported by the tester.

---

## TC-065 — Enter checkout details

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Fictional customer details only; example email qa@example.com. Do not submit the order. Original field values were not recorded.

### Steps
1. Open checkout with an item in the cart.
2. Inspect required-field indicators and enter fictional details in editable fields.
3. Check that input is accepted without activating the final order-submission control.

### Expected Result
Required fields are identifiable, and the form accepts input.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-065](../executions/2026-12-01.md#tc-065) — Passed, reported by the tester.

---

## TC-066 — Validate an incomplete email on blur

**Type:** Functional — negative input validation  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.
- Email validation is designed to run on leaving the field. If absent on a rerun, record N/A (or Not run for submission-only email validation), not Passed.

### Test Data
Incomplete email: test@. Trigger validation by leaving the field only.

### Steps
1. Open checkout without submitting an order.
2. Enter test@ in the email field and move focus to another field.
3. Inspect any inline invalid-email warning without clicking the final submission button.

### Expected Result
An invalid-email warning is displayed when leaving the field.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-066](../executions/2026-12-01.md#tc-066) — Passed, reported by the tester.

---

## TC-067 — Enter a RAL code in order notes

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- Parametarsko ogledalo is available via Shop > Ogledala with the required colour options.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Parametarsko ogledalo, custom RAL variation; note text RAL 9010.

### Steps
1. Add the custom RAL mirror variation to the cart and open checkout.
2. Enter RAL 9010 in the designated notes field.
3. Move to another form field and check that the notes remain visible, without submitting.

### Expected Result
The field accepts the colour code, and it remains visible while completing the form.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-067](../executions/2026-12-01.md#tc-067) — Passed, reported by the tester.

---

## TC-068 — Display English checkout

**Type:** Functional / localization  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** EN

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is EN.
- Prepare the specified cart state using normal storefront controls; use available products with required variations selected.

### Test Data
Use the product(s) and quantities specified by the procedure. Exact historical SKU/variation identifiers were not recorded.

### Steps
1. Select English and add a product to the cart.
2. Navigate to checkout.
3. Inspect form labels, product information, and EUR prices without submitting the order.

### Expected Result
Checkout labels and order review use the appropriate language and EUR currency.

### Postconditions / Cleanup
Restore the cart quantity/state or remove test items. Leave checkout without submitting. Do not clear unrelated customer data.

### Recorded Execution
[MAN-2026-12-01 / TC-068](../executions/2026-12-01.md#tc-068) — Passed, reported by the tester.

---
