# Manual Test Approach

## Objective
Check customer-facing shopping paths and bilingual presentation on the live Nameštaj Parametric website. The plan documents the scope of the existing 80-case portfolio suite; it does not claim formal client acceptance or release approval.

## Basis
- Requirements described by the website developer/tester following client discussions.
- Existing storefront structure and the original 80-case checklist.
- Historical EUR/RSD conversion defect.

## Scope and Risks
Prioritize correct product/variation selection, price conversion, cart quantities and totals, and access to checkout. Supporting coverage includes navigation, gallery controls, translated content, catalogues, contact handoffs, and mobile usability.

## Design Techniques
- Positive functional scenarios for shopping and navigation.
- Negative input scenarios for quantities and incomplete email input.
- State transitions for variations, cart contents, and language selection.
- Consistency comparisons between listing, details, cart, and checkout.
- Visual/usability checks on desktop and a physical phone.

This suite is not exhaustive boundary-value analysis, security testing, performance testing, accessibility conformance testing, or cross-browser certification.

## Environments
Desktop: Windows / Chrome 158.0.8127.37 (64-bit).
Mobile: physical Honor 70 / Chrome; exact browser version and viewport not recorded.
Production data may change; record the product and price references for each new run.

## Entry Conditions
Website available; selected products and required controls accessible; configured exchange rate known for currency calculations; necessary contact apps available for handoff checks.

## Execution Rules
Execute cases independently with appropriate starting cart state. Check applicability before running conditional cases. Never submit a production order, make a payment, send a contact message, or place a call in this suite. Do not alter production settings to prepare tests.

## Result Recording
Keep case definitions separate from dated results. Preserve original outcomes and record retests as new observations. A test passes only when all its applicable expected outcomes are observed. Record Failed for a mismatch, Blocked for an obstacle, Not run when skipped, and N/A when a feature is outside the actual implementation.

## Completion Criteria
Every selected case has a recorded status, outstanding defects are identified, and exclusions are documented. A 100% pass rate applies only to the run scope and does not establish release readiness or a defect-free site.

## Deliverables
- [Case catalogue](Test-Cases.md)
- [Execution report](Test-Execution-Report.md)
- [Detailed execution record](executions/2026-12-01.md)
- [Historical currency defect](../bug-reports/BUG-001-Currency-Conversion.md)
- [Evidence guidance](evidence/README.md)
