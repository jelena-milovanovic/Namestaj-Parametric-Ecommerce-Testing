# Manual Test Cases — Nameštaj Parametric

## Test Run

- **Tester:** Jelena Milovanovic
- **Execution date:** 2026-12-01
- **Environment:** Production — https://namestajparametric.com
- **Desktop:** Windows, Chrome 158.0.8127.37 (64-bit)
- **Mobile:** Honor 70, Chrome — physical device; browser version not recorded
- **Languages:** Serbian and English
- **Results:** Recorded from the tester's confirmation of manual execution.

## Priority Definitions

- **P1 — High:** Core shopping functionality, data correctness, and essential navigation.
- **P2 — Medium:** Supporting functionality, content, and usability.
- **P3 — Low:** Minor interaction and presentation behaviour.

## Preconditions and Execution Notes

- The website is accessible.
- Start each case on the relevant page and in the specified language.
- Cart tests use the products and quantities required by each case.
- Currency calculations use the website's configured exchange rate and rounding rules.
- TC-027–TC-030 cover all approximately 20 products.
- Colour variation tests use the parametric mirror product.
- Use fictional checkout data; do not submit an order.
- Do not send messages or place telephone calls.
- TC-073 and TC-075–TC-080 are performed on the physical phone.
- Conditional features in the cases below were reported as available and passed.
- For every Passed result, the tester reported that the observed behaviour matched the expected result.

## 1. Homepage and Navigation

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-001 | P1 | Open the Serbian homepage. | The homepage loads with its main content visible and no error message. | Passed |
| TC-002 | P2 | Inspect the logo, main image, and introductory text. | All elements display completely, without broken images or overlapping content. | Passed |
| TC-003 | P1 | Click Shop in the main menu. | The shop opens and displays product categories. | Passed |
| TC-004 | P2 | Open another page and click the logo. | The homepage opens in the currently selected language. | Passed |
| TC-005 | P2 | Click the homepage menu item. | The homepage opens successfully. | Passed |
| TC-006 | P2 | Click About Us / O nama. | The corresponding page or section displays company information. | Passed |
| TC-007 | P2 | Click Our Offer / Naša ponuda. | The corresponding offer gallery opens. | Passed |
| TC-008 | P2 | Click P Style. | The content associated with P Style opens. | Passed |
| TC-009 | P2 | On the homepage, click Contact / Kontakt. | The page scrolls to the contact section, and contact details are not hidden behind the header. | Passed |
| TC-010 | P3 | Scroll down and click the back-to-top arrow. | The page smoothly scrolls to the top without reloading. | Passed |

## 2. Categories and Product Listings

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-011 | P1 | Click each category card in the homepage category section. | Each card opens its intended destination in the shop. | Passed |
| TC-012 | P2 | Inspect categories on the shop page. | Category names and images display without empty or broken cards. | Passed |
| TC-013 | P1 | Open each shop category. | Each category displays the products assigned to it. | Passed |
| TC-014 | P2 | Compare each displayed category count with its product listing, including any additional pages. | Displayed counts match the products in the category. | Passed |
| TC-015 | P1 | Inspect product cards in the category listings. | Each product card displays the correct name, image, and price. | Passed |
| TC-016 | P1 | Click a product image in a listing. | The details page for that product opens. | Passed |
| TC-017 | P2 | Click a product name in a listing. | The same product details page opens as when clicking its image. | Passed |
| TC-018 | P2 | From a product page, use the category breadcrumb, where provided. | The corresponding category page opens. | Passed |
| TC-019 | P2 | Click the items in the Popular Products section. | Each item opens its corresponding product page. | Passed |
| TC-020 | P2 | Open Our Offer / Naša ponuda afresh. | All / Sve is selected by default, and all gallery items are displayed. | Passed |

## 3. Offer Gallery and Sorting

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-021 | P2 | Select each category in the offer gallery. | Only images assigned to the selected category remain visible. | Passed |
| TC-022 | P2 | Apply a gallery category filter, then select All / Sve. | The complete gallery is displayed again. | Passed |
| TC-023 | P3 | Switch between gallery categories several times. | The highlighted category and displayed images remain consistent, without duplicated items. | Passed |
| TC-024 | P2 | Open an enlarged gallery image, where supported, then close it. | The selected image opens correctly, and the enlarged view can be closed. | Passed |
| TC-025 | P2 | Select ascending price sorting, then descending price sorting, where available. | Displayed prices follow the selected order. | Passed |
| TC-026 | P2 | Apply a price range filter, where available, then remove it. | Products within the range are shown; removing the filter restores the full listing. | Passed |

## 4. Product Details and Variations

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-027 | P1 | Open every product details page. | Each page opens without an error and displays the selected product's name. | Passed |
| TC-028 | P1 | Compare listing and details-page prices for each product using the same currency and variation. | Prices match; a price range is acceptable where variations have different prices. | Passed |
| TC-029 | P2 | Review descriptions and specifications for all products. | Content is readable and belongs to the corresponding product. | Passed |
| TC-030 | P2 | Inspect main and additional images for all products. | Images load and show the correct product. | Passed |
| TC-031 | P2 | On a product with multiple images, click thumbnails or gallery arrows. | The main image changes to match the selected image. | Passed |
| TC-032 | P2 | Open and close the enlarged product image, where supported. | The image displays correctly, and normal page interaction resumes after closing it. | Passed |
| TC-033 | P1 | Select the white mirror variation. | White is selected, and the image shows the white variation. | Passed |
| TC-034 | P1 | Change the mirror variation from white to brown. | The selection and image change to brown. | Passed |
| TC-035 | P1 | Select the black mirror variation. | The selection and image show the black variation. | Passed |
| TC-036 | P1 | Select the beige mirror variation. | The selection and image show the beige variation. | Passed |
| TC-037 | P1 | Select the custom RAL colour option. | RAL remains selected, and the natural preview image appears as intended. | Passed |
| TC-038 | P2 | Change the mirror colour repeatedly, then return to a previously selected colour. | The image and selected option consistently match the latest selection. | Passed |
| TC-039 | P1 | For a product requiring a colour selection, attempt to add it to the cart without selecting a colour, when no option is preselected. | Adding is prevented or a clear selection warning is displayed. | Passed |
| TC-040 | P1 | Select a colour and add the product to the cart. | The cart contains the correct product and selected variation. | Passed |

## 5. Language and Currency

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-041 | P1 | Switch the homepage from Serbian to English. | The English version opens with translated main navigation and content. | Passed |
| TC-042 | P1 | Switch from English back to Serbian. | Serbian navigation and content are displayed. | Passed |
| TC-043 | P1 | In English, navigate through the homepage, shop, category, and product pages. | English remains selected throughout navigation. | Passed |
| TC-044 | P2 | In English, open About Us, Our Offer, P Style, and Contact. | Destinations and content correspond to the English version. | Passed |
| TC-045 | P1 | Change language while viewing a product. | The corresponding language version of the same product opens. | Passed |
| TC-046 | P1 | Inspect prices in Serbian product listings and product details. | Prices are displayed in RSD. | Passed |
| TC-047 | P1 | Inspect the same price displays in English. | Prices are displayed in EUR. | Passed |
| TC-048 | P1 | Record EUR prices for at least three products, then switch to Serbian and compare against the configured conversion rate. | RSD prices are correctly converted and rounded, rather than retaining the unchanged EUR amount. | Passed |
| TC-049 | P1 | Switch the same products from RSD back to EUR. | EUR prices are restored correctly, allowing for the configured rounding rules. | Passed |
| TC-050 | P1 | Add a product to the cart, then switch language and currency. | Product, variation, and quantity are preserved; unit prices and totals convert correctly. | Passed |

## 6. Shopping Cart

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-051 | P1 | Start with an empty cart and add one product. | The cart displays the product, its price, and quantity 1. | Passed |
| TC-052 | P1 | Add a second, different product. | Both products appear with their correct details. | Passed |
| TC-053 | P1 | Add the same product and variation again. | The resulting quantity and price calculation reflect the total number of added units. | Passed |
| TC-054 | P1 | Add the same product in two different colours. | The variations remain distinguishable in the cart with the correct quantities. | Passed |
| TC-055 | P1 | Increase quantity from 1 to 2 and apply the update. | Quantity, line amount, and cart subtotal update correctly. | Passed |
| TC-056 | P1 | Reduce quantity from 2 to 1 and apply the update. | The line amount and cart subtotal return to the correct values. | Passed |
| TC-057 | P1 | Attempt to enter a negative quantity. | A negative quantity is rejected, and no negative amount is calculated. | Passed |
| TC-058 | P2 | Attempt to enter letters in the quantity field. | Invalid input is prevented or flagged without producing an incorrect calculation. | Passed |
| TC-059 | P2 | Attempt to enter a fractional quantity of 1.5 for a product sold by the unit. | A fractional unit cannot be purchased. | Passed |
| TC-060 | P1 | Add two products with different quantities and calculate their subtotal manually. | The cart subtotal equals the sum of unit price multiplied by quantity; additional charges are clearly separated. | Passed |
| TC-061 | P1 | Remove one item from a cart containing multiple items. | Only the selected item is removed, and the subtotal updates correctly. | Passed |
| TC-062 | P1 | Remove all items from the cart. | An empty-cart message is displayed, with no remaining product amount. | Passed |

## 7. Checkout Without Order Submission

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-063 | P1 | Proceed to checkout with a product in the cart. | Checkout loads with the customer form and order review visible. | Passed |
| TC-064 | P1 | Compare the checkout order review with the cart. | Products, variations, quantities, and subtotal match. | Passed |
| TC-065 | P2 | Inspect required fields and enter fictional customer details without submitting. | Required fields are identifiable, and the form accepts input. | Passed |
| TC-066 | P2 | Enter test@ in the email field, then leave the field without submitting the order. | An invalid-email warning is displayed when leaving the field. | Passed |
| TC-067 | P2 | With a RAL variation selected, enter RAL 9010 in the designated order-notes field. | The field accepts the colour code, and it remains visible while completing the form. | Passed |
| TC-068 | P1 | Open checkout in English. | Checkout labels and order review use the appropriate language and EUR currency. | Passed |

## 8. Catalogues and Contact Links

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-069 | P2 | Open or download the catalogue from the Serbian version. | The PDF opens without an error, and its cover and internal content are in Serbian. | Passed |
| TC-070 | P2 | Open or download the catalogue from the English version. | The PDF opens without an error, and its cover and internal content are in English. | Passed |
| TC-071 | P2 | Click the Viber contact link with the application available; do not send a message. | Viber opens the chat for the correct contact number. | Passed |
| TC-072 | P2 | Click the WhatsApp contact link; do not send a message. | WhatsApp opens the chat for the correct contact number. | Passed |
| TC-073 | P2 | On the phone, tap the telephone number; do not start the call. | The dialler opens with the correct number. | Passed |
| TC-074 | P2 | Click the business address. | Google Maps opens the correct business location. | Passed |

## 9. Mobile Layout and Functionality

These cases were executed in Chrome on a physical Honor 70.
Desktop mobile emulation was not used for this run.

| ID | Priority | Steps | Expected result | Status |
|---|---|---|---|---|
| TC-075 | P1 | Open the homepage on the phone. | Text and images fit the screen without unintended horizontal scrolling. | Passed |
| TC-076 | P1 | Open the mobile menu, select Shop, then reopen and close the menu. | Navigation and menu controls work, and content is not permanently obscured. | Passed |
| TC-077 | P1 | Open a category and a product on the phone. | Product cards and details are readable, with accessible controls and no overlapping elements. | Passed |
| TC-078 | P1 | Change the mirror colour and add the selected variation to the cart. | Colour selection works, and the correct variation appears in the cart. | Passed |
| TC-079 | P1 | Change quantity in the mobile cart, then open checkout without submitting. | Calculations update correctly, and the form and order review fit the screen. | Passed |
| TC-080 | P2 | Switch between Serbian and English, then check Contact navigation and the back-to-top arrow. | Language switching is accessible, contact details are visible, and the back-to-top control works. | Passed |

## Related Document

[Manual Test Execution Report](Test-Execution-Report.md)
