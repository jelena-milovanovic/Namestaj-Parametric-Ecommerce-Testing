# Nameštaj Parametric — E-commerce QA Portfolio

Manual testing of a live bilingual furniture store built with
WordPress and WooCommerce.

[Visit the website](https://namestajparametric.com/) ·
[Test cases](manual-testing/Test-Cases.md) ·
[Test execution report](manual-testing/Test-Execution-Report.md)

## Project Overview

I designed and developed the website after gathering requirements
directly from the client. My work included defining product
presentation, shopping functionality, and Serbian and English
language versions.

Alongside development, I tested the website, investigated defects,
implemented fixes, and verified the results.

This repository documents the manual testing of the website.

## My Responsibilities

- Clarified client requirements and expected website behaviour.
- Developed the Serbian and English website versions.
- Tested product details, colour variations, navigation, and cart functionality.
- Checked language consistency, currency conversion, and catalogue access.
- Investigated defects and verified fixes through retesting.
- Documented test cases and execution results.

## QA Documentation

| Document | Contents |
|---|---|
| [Manual test cases](manual-testing/Test-Cases.md) | 80 detailed cases in nine functional areas |
| [Test approach](manual-testing/Test-Plan.md) | Scope, risk priorities, execution rules, and limitations |
| [Execution records](manual-testing/executions/2026-12-01.md) | Dated per-case outcomes, environments, and evidence availability |
| [Historical currency defect](bug-reports/BUG-001-Currency-Conversion.md) | Retrospective report of the resolved conversion issue |
| [Test execution report](manual-testing/Test-Execution-Report.md) | Test environments, execution results, coverage, and limitations |

## Testing Scope

- Homepage and navigation
- Product categories and listings
- Offer gallery, filtering, and sorting
- Product details and colour variations
- Serbian and English language versions
- EUR/RSD currency conversion
- Shopping cart operations and calculations
- Checkout before order submission
- PDF catalogues and contact links
- Mobile layout and functionality

## Recorded Manual Execution

| Item | Details |
|---|---|
| Date | 2026-12-01 |
| Tester | Jelena Milovanović |
| Desktop | Windows, Chrome 158.0.8127.37, 64-bit |
| Mobile | Honor 70, Chrome — physical device |
| Test cases executed | 80 |
| Recorded results | 80 Passed |

Results reflect the tester's recorded manual execution.
They apply to the tested scope and environments, rather than
constituting a guarantee that the website is defect-free.

## Previously Resolved Defect

### Currency label changed without converting the price

During earlier testing, a product priced at EUR 400 appeared as
RSD 400 after switching from English to Serbian. The numerical
amount remained unchanged instead of being converted.
The issue was also observed in the cart.

I configured currency-conversion plugins and repeated checks
in both language versions to verify the correction.

This is a retrospective account of a resolved defect.
Original failure screenshots and discovery dates were not recorded.

## Scope Limitations

- Checkout testing stopped before final order submission.
- Payment processing and order-confirmation notifications were not tested.
- Browser coverage was limited to Chrome on Windows and a physical Honor 70.
- Automated tests are not included in this manual execution report.

## Technologies

WordPress · WooCommerce · Elementor

## Author

Jelena Milovanović
