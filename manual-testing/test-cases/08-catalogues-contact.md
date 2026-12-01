# Catalogues and Contact Links

[Catalogue](../Test-Cases.md) · [Execution records](../executions/2026-12-01.md)

Definitions below describe repeatable procedures. Results are held separately in the dated execution record. Example inputs supplement the definition; they are not asserted to be the exact historical inputs.

## TC-069 — Open the Serbian catalogue

**Type:** Functional / localization  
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
2. Click Preuzmite katalog (PDF) and open the resulting document.
3. Check that the file opens and review its cover and internal pages for Serbian content.

### Expected Result
The PDF opens without an error, and its cover and internal content are in Serbian.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-069](../executions/2026-12-01.md#tc-069) — Passed, reported by the tester.

---

## TC-070 — Open the English catalogue

**Type:** Functional / localization  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** EN

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is EN.

### Test Data
Use the page or navigation control identified in the steps; no personal data required.

### Steps
1. Open the English homepage.
2. Click Download Catalog (PDF) and open the resulting document.
3. Check that the file opens and review its cover and internal pages for English content.

### Expected Result
The PDF opens without an error, and its cover and internal content are in English.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-070](../executions/2026-12-01.md#tc-070) — Passed, reported by the tester.

---

## TC-071 — Open the Viber contact

**Type:** Functional  
**Priority:** P2  
**Environment:** D/M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant app or handler is available; the intended contact number/location is known from the business requirements.

### Test Data
Compare the recipient or destination with the advertised contact details. Do not send a message or place a call.

### Steps
1. Open the contact section on a device with Viber available.
2. Activate the Viber link and allow the app handoff if prompted.
3. Compare the chat recipient with the advertised contact number, then close without sending.

### Expected Result
Viber opens the chat for the correct contact number.

### Postconditions / Cleanup
Close the app/dialler without sending a message or placing a call.

### Recorded Execution
[MAN-2026-12-01 / TC-071](../executions/2026-12-01.md#tc-071) — Passed, reported by the tester.

---

## TC-072 — Open the WhatsApp contact

**Type:** Functional  
**Priority:** P2  
**Environment:** D/M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant app or handler is available; the intended contact number/location is known from the business requirements.

### Test Data
Compare the recipient or destination with the advertised contact details. Do not send a message or place a call.

### Steps
1. Open the website contact section.
2. Activate the WhatsApp link and follow the browser or app handoff.
3. Compare the recipient with the advertised contact number, then close without sending.

### Expected Result
WhatsApp opens the chat for the correct contact number.

### Postconditions / Cleanup
Close the app/dialler without sending a message or placing a call.

### Recorded Execution
[MAN-2026-12-01 / TC-072](../executions/2026-12-01.md#tc-072) — Passed, reported by the tester.

---

## TC-073 — Open the telephone dialler

**Type:** Functional  
**Priority:** P2  
**Environment:** M — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant app or handler is available; the intended contact number/location is known from the business requirements.

### Test Data
Compare the recipient or destination with the advertised contact details. Do not send a message or place a call.

### Steps
1. On the Honor 70, open the contact section in Chrome.
2. Tap the displayed telephone link.
3. Compare the prefilled dialler number with the website number and close without calling.

### Expected Result
The dialler opens with the correct number.

### Postconditions / Cleanup
Close the app/dialler without sending a message or placing a call.

### Recorded Execution
[MAN-2026-12-01 / TC-073](../executions/2026-12-01.md#tc-073) — Passed, reported by the tester.

---

## TC-074 — Open the business map location

**Type:** Functional  
**Priority:** P2  
**Environment:** D — see execution record  
**Language:** SR

### Preconditions
- The production website is accessible in the selected browser.
- The starting language is SR.
- The relevant app or handler is available; the intended contact number/location is known from the business requirements.

### Test Data
Compare the recipient or destination with the advertised contact details. Do not send a message or place a call.

### Steps
1. Open the website contact section.
2. Click the business address.
3. Compare the Google Maps destination with the intended business location.

### Expected Result
Google Maps opens the correct business location.

### Postconditions / Cleanup
No persistent change expected; return to the starting page before the next case.

### Recorded Execution
[MAN-2026-12-01 / TC-074](../executions/2026-12-01.md#tc-074) — Passed, reported by the tester.

---
