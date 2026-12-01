# BUG-001 — Currency label changes without converting the price

| Field | Value |
|---|---|
| Project | Nameštaj Parametric — WordPress / WooCommerce |
| Reporter | Jelena Milovanović |
| Type | Functional — price conversion |
| Severity | High: incorrect customer-facing prices |
| Status | Resolved — historical tester report |
| Documented | 2026-12-01 |
| Discovery / resolution dates | Not recorded |
| Original browser version | Not recorded |

## Preconditions
The English version displays product prices in EUR.

## Original Reproduction Steps
1. Open a product in English and note its EUR price.
2. Switch the website to Serbian.
3. Inspect the product amount and currency label.
4. Inspect the corresponding price in the cart.

## Expected Result
The currency changes to RSD and the amount is converted using the configured exchange rate and rounding rules. Product and cart prices remain consistent.

## Actual Result Before the Fix
The label changed to RSD while the amount stayed unchanged. The tester's example was EUR 400 becoming RSD 400. The problem was also observed in the cart. The original product name and numeric rate were not recorded.

## Impact
Incorrect displayed prices could confuse customers about the amount payable. Effects on submitted orders or actual payments were not established.

## Resolution and Verification
The developer/tester reported installing and configuring currency-conversion plugins, then checking prices and cart behaviour in both languages. Exact plugin versions and configuration changes were not recorded. Follow-up checks were reported as successful.

## Evidence Limitations
This report reconstructs a real historical issue from the tester's account. No original failure screenshot, dated ticket, or execution log is attached. The defect is not presented as currently reproducible.

## Related Coverage
[TC-048–TC-050: currency checks](../manual-testing/test-cases/05-language-currency.md) · [Execution report](../manual-testing/Test-Execution-Report.md)
