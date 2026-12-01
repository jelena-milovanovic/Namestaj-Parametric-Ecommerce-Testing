# Homepage and Navigation

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-001 — Load the Serbian homepage

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Navigate to https://namestajparametric.com/.
2. Wait for the page content to finish loading.
3. Inspect the main content and any visible error messages.

### Expected Result
The homepage loads with its main content visible and no error message.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-001](../executions/2026-12-01.md#tc-001) — Passed, reported by the tester.

---

## TC-002 — Display homepage content

**Type:** Content / visual inspection  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open the Serbian homepage.
2. Inspect the logo, hero image, heading, and introductory text.
3. Check each element for clipping, overlap, or a broken-image indicator.

### Expected Result
All elements display completely, without broken images or overlapping content.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-002](../executions/2026-12-01.md#tc-002) — Passed, reported by the tester.

---

## TC-003 — Navigate to Shop

**Type:** Functional  
**Priority:** P1  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open the Serbian homepage.
2. Click Shop in the main navigation.
3. Inspect the destination URL and category cards.

### Expected Result
The shop opens and displays product categories.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-003](../executions/2026-12-01.md#tc-003) — Passed, reported by the tester.

---

## TC-004 — Return home using the logo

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
1. Open Shop or a product page and note the selected language.
2. Click the header logo.
3. Check that the destination is the homepage in that language.

### Expected Result
The homepage opens in the currently selected language.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-004](../executions/2026-12-01.md#tc-004) — Passed, reported by the tester.

---

## TC-005 — Navigate using the homepage menu item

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
1. Open a page other than the homepage.
2. Click Početna in the main menu.
3. Inspect the destination and main homepage content.

### Expected Result
The homepage opens successfully.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-005](../executions/2026-12-01.md#tc-005) — Passed, reported by the tester.

---

## TC-006 — Open company information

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
1. Open the Serbian homepage.
2. Click O nama.
3. Inspect the resulting page or section for company information.

### Expected Result
The corresponding page or section displays company information.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-006](../executions/2026-12-01.md#tc-006) — Passed, reported by the tester.

---

## TC-007 — Open the offer gallery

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
1. Open the Serbian homepage.
2. Click Naša ponuda.
3. Inspect the heading and gallery content at the destination.

### Expected Result
The corresponding offer gallery opens.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-007](../executions/2026-12-01.md#tc-007) — Passed, reported by the tester.

---

## TC-008 — Open P Style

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
1. Open the Serbian homepage.
2. Click P Style.
3. Inspect the destination for the content associated with that menu item.

### Expected Result
The content associated with P Style opens.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-008](../executions/2026-12-01.md#tc-008) — Passed, reported by the tester.

---

## TC-009 — Navigate to the contact anchor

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
1. Open the homepage at the top.
2. Click Kontakt in the header.
3. Observe the scroll destination and check whether the header covers contact information.

### Expected Result
The page scrolls to the contact section, and contact details are not hidden behind the header.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-009](../executions/2026-12-01.md#tc-009) — Passed, reported by the tester.

---

## TC-010 — Return to top with smooth scrolling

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
1. Open the homepage and scroll below the first screen.
2. Click the back-to-top arrow.
3. Observe the movement and check that the top content becomes visible without a page reload.

### Expected Result
The page smoothly scrolls to the top without reloading.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-010](../executions/2026-12-01.md#tc-010) — Passed, reported by the tester.

---
