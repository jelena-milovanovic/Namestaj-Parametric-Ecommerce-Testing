# Manual Test Execution Report

## Project
Nameštaj Parametric — WordPress / WooCommerce E-commerce Website

## Execution Details

| Field | Value |
|---|---|
| Tester | Jelena Milovanovic |
| Execution date | 2026-12-01 |
| Website | https://namestajparametric.com |
| Environment | Production |
| Desktop | Windows |
| Desktop browser | Chrome 158.0.8127.37 (Official Build), 64-bit |
| Mobile device | Honor 70 — physical device |
| Mobile browser | Chrome; version not recorded |
| Languages | Serbian and English |
| Execution type | Manual |

## Scope

Testing covered:

- Homepage and navigation
- Product categories and listings
- Offer gallery, filtering, and sorting
- Product details, images, and colour variations
- Serbian / English language switching
- EUR / RSD currency display and conversion
- Shopping cart operations and calculations
- Checkout up to, but excluding, order submission
- Serbian and English PDF catalogues
- Contact links
- Mobile layout and functionality

## Execution Summary

| Status | Count |
|---|---:|
| Total test cases | 80 |
| Passed | 80 |
| Failed | 0 |
| Blocked | 0 |
| Not run | 0 |
| Not applicable | 0 |
| Pass rate | 100% |

Results were recorded from the tester's confirmation that all
80 cases were executed and met their expected results.

## Results by Area

| Area | Test IDs | Executed | Passed |
|---|---|---:|---:|
| Homepage and navigation | TC-001–TC-010 | 10 | 10 |
| Categories and product listings | TC-011–TC-020 | 10 | 10 |
| Offer gallery and sorting | TC-021–TC-026 | 6 | 6 |
| Product details and variations | TC-027–TC-040 | 14 | 14 |
| Language and currency | TC-041–TC-050 | 10 | 10 |
| Shopping cart | TC-051–TC-062 | 12 | 12 |
| Checkout without order submission | TC-063–TC-068 | 6 | 6 |
| Catalogues and contact links | TC-069–TC-074 | 6 | 6 |
| Mobile layout and functionality | TC-075–TC-080 | 6 | 6 |
| **Total** | **TC-001–TC-080** | **80** | **80** |

Mobile checks were performed in Chrome on a physical Honor 70.
The telephone-link check was also performed on the phone.
Desktop emulation at 360 px and 390 px was not part of this run.

## Defects

No new defects were reported during this execution.

### Previously Resolved Currency Conversion Defect

During earlier website testing, switching from English to Serbian
changed the currency label from EUR to RSD without converting
the numerical price. The issue affected product prices and the cart.

The currency conversion configuration was corrected, and the
affected functionality was retested.

This is a historical defect, not a new finding from this execution.
The original discovery and resolution dates were not recorded.

## Limitations

- Checkout testing stopped before final order submission.
- Order creation, payment processing, and order-confirmation
  notifications were not verified.
- Browser coverage was limited to Chrome on Windows and Honor 70.
- These results describe one manual execution and do not establish
  that the website is defect-free.
- Automated test execution is outside the scope of this report.

## Conclusion

All 80 manual test cases were reported as passed in the tested
environments. No blocking issues were reported within the executed
scope. Final order submission and payment processing remain untested.

## Traceability and Documentation Revision

[Case catalogue](Test-Cases.md) · [Detailed execution record](executions/2026-12-01.md) · [Historical defect](../bug-reports/BUG-001-Currency-Conversion.md)

The original checklist was subsequently expanded into detailed procedures. This is not a second execution, and supplemental example inputs do not establish which exact values were used during the original run. Statuses preserve the tester's confirmation. No per-case evidence files or original currency calculation logs were supplied.

## Follow-up Review Item

A separate review of search-retrieved English homepage content suggested untranslated Serbian labels and a manufacturer paragraph. That content may be cached and has not been confirmed in a current browser session. Treat it as a candidate for follow-up under TC-041/TC-044, not as a confirmed new defect or an amendment to the historical results.
