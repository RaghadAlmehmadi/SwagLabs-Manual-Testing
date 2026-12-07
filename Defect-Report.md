# Swag Labs — Defect Report

Manual functional testing  |  Training baseline v1.1  |  Execution: 06 Dec 2026

## 1. Project overview

Portfolio project testing the public Swag Labs demonstration application (https://www.saucedemo.com). Requirements are simulated business rules, not an official Sauce Labs specification.

## 2. Document objective

Record observed deviations, reproduction steps, severity, priority, current test case references and original screenshot evidence. No fixes or independent retests are claimed.


## 3. Test Environment

| Item | Details |
| --- | --- |
| Device | MacBook Pro 13-inch |
| Operating System | macOS Sonoma 14.8.9 (Build 23J631) |
| Browser | Google Chrome |
| Browser Version | 158.0.8127.38 (Official Build) (arm64) |
| Application Build | Not supplied (public demo) |
| Execution Date | 06 Dec 2026 |


## 4. Defect summary

49 consolidated cases: 39 Pass, 10 Fail (original outcomes retained). Nine reported application defects against the training baseline, one external dependency issue pending investigation, and one additional observation pending BA review.

| Classification | High | Medium | Low | Total |
| --- | --- | --- | --- | --- |
| Application defects | 3 | 5 | 1 | 9 |
| External issue (pending) | 0 | 0 | 1 | 1 |
| Additional observation (proposed) | 0 | 1 | 0 | 1 |

Release recommendation: NO-GO against the training plan (79.59% pass rate; three High defects). BUG-009 remains a failed recorded test pending disposition, not a confirmed application defect.

## 5. Revision history

v1.1 — aligned current test case IDs, clarified scope and evidence, added pending observation, standardized layout. Original screenshots and recorded results retained.

---

## BUG-001  |  Products Page

### Products page shows the same image for all products when logged in as problem_user

| Field | Details |
| --- | --- |
| Related test / requirement | TC-010 / REQ-012 |
| Status | New — reported against training baseline |
| Severity / Priority | Medium — incorrect product images may mislead shoppers. / High (visible on the main page) |
| Preconditions | User is logged out; on https://www.saucedemo.com |
| Steps to reproduce | 1. Log in with problem_user / secret_sauce
2. Observe the product images on the Products page |
| Expected result | Each product displays its correct corresponding image. |
| Actual result | All six products display the same image; names and prices are correct. |

### Screenshot evidence

![BUG-001 – original screenshot 1](screenshots/BUG-001-01.png)

*BUG-001 — original execution screenshot 1 of 1.*

---

## BUG-002  |  Products Page

### Product sorting does not work for problem_user; dropdown reverts to "Name (A to Z)"

| Field | Details |
| --- | --- |
| Related test / requirement | TC-011 / REQ-013 |
| Status | New — reported against training baseline |
| Severity / Priority | Medium (the sorting feature does not work, but users can still browse and buy) / Medium |
| Preconditions | Logged in as problem_user; Products page displayed |
| Steps to reproduce | 1. Open the sort dropdown
2. Select "Name (Z to A)"
3. Observe the dropdown value and product order
4. Repeat with "Price (low to high)" |
| Expected result | Products are sorted according to the selected option. |
| Actual result | The dropdown reverts to "Name (A to Z)" and the product order does not change for both tested options. |

### Screenshot evidence

![BUG-002 – original screenshot 1](screenshots/BUG-002-01.png)

*BUG-002 — original execution screenshot 1 of 1.*

---

## BUG-003  |  Product Details

### Clicking a product opens the details page of a different product for problem_user

| Field | Details |
| --- | --- |
| Related test / requirement | TC-016 / REQ-014, REQ-015 |
| Status | New — reported against training baseline |
| Severity / Priority | High (the user sees and may buy the wrong product) / High |
| Preconditions | Logged in as problem_user; Products page displayed |
| Steps to reproduce | 1. Click the name "Sauce Labs Backpack"
2. Observe the opened details page |
| Expected result | The Sauce Labs Backpack details page opens, and its name, description, price ($29.99) and image match the list. |
| Actual result | The Sauce Labs Fleece Jacket details page opens ($49.99, URL ?id=5). |

### Screenshot evidence

![BUG-003 – original screenshot 1](screenshots/BUG-003-01.png)

*BUG-003 — original execution screenshot 1 of 1.*

---

## BUG-004  |  Cart

### "Add to cart" does not work for 3 of 6 products when logged in as problem_user or error_user

| Field | Details |
| --- | --- |
| Related test / requirement | TC-027 / REQ-016 |
| Status | New — reported against training baseline |
| Severity / Priority | High (users cannot buy half of the products) / High |
| Preconditions | Logged in as problem_user or error_user; cart is empty |
| Steps to reproduce | 1. Log in as problem_user
2. Click "Add to cart" on all six products
3. Check each button and the cart badge
4. Log out, log in as error_user and repeat steps 2–3 |
| Expected result | All six products are added; every button changes to "Remove"; badge shows 6. |
| Actual result | For both users, only Backpack, Bike Light and Onesie are added. Bolt T-Shirt, Fleece Jacket and Test.allTheThings() T-Shirt (Red) stay "Add to cart". Badge shows 3. |
| Review note | When reproducing with the second account, reset the cart first. The reset between accounts was not documented in the original execution. |

### Screenshot evidence

![BUG-004 – original screenshot 1](screenshots/BUG-004-01.png)

*BUG-004 — original execution screenshot 1 of 2.*

![BUG-004 – original screenshot 2](screenshots/BUG-004-02.png)

*BUG-004 — original execution screenshot 2 of 2.*

---

## BUG-005  |  Checkout

### Checkout Information accepts whitespace-only values in First Name, Last Name and Postal Code

| Field | Details |
| --- | --- |
| Related test / requirement | TC-038 / REQ-033 |
| Status | New — reported against training baseline |
| Severity / Priority | Medium — checkout accepts incomplete information; actual order completion was not verified. / Medium |
| Preconditions | Logged in as standard_user; cart has Sauce Labs Backpack; Checkout: Your Information page open |
| Steps to reproduce | 1. Enter only spaces in First Name
2. Enter "Ali" in Last Name and "41411" in Postal Code
3. Click Continue
4. Repeat with spaces only in Last Name, in Postal Code, and in all three fields |
| Expected result | Whitespace-only input is rejected with an error message, and checkout does not proceed. |
| Actual result | Whitespace-only input is accepted in every field and the Checkout: Overview page opens with no error. |

### Screenshot evidence

![BUG-005 – original screenshot 1](screenshots/BUG-005-01.png)

*BUG-005 — original execution screenshot 1 of 2.*

![BUG-005 – original screenshot 2](screenshots/BUG-005-02.png)

*BUG-005 — original execution screenshot 2 of 2.*

---

## BUG-006  |  Checkout

### Postal Code accepts special characters (ABC@#) at checkout

| Field | Details |
| --- | --- |
| Related test / requirement | TC-039 / REQ-034 |
| Status | New — reported against training baseline |
| Severity / Priority | Low — unsupported postal-code input is accepted at the information step. / Medium |
| Preconditions | Logged in as standard_user; cart has Sauce Labs Backpack; Checkout: Your Information page open |
| Steps to reproduce | 1. Enter "Ahmad" / "Ali" / "ABC@#"
2. Click Continue |
| Expected result | "ABC@#" is rejected with an error message; checkout does not proceed. |
| Actual result | Input is accepted with no error and the Checkout: Overview page opens. |
| Review note | Training assumption: @ and # are unsupported. Requirement does not enumerate all unsupported characters. Order persistence was not verified. |

### Screenshot evidence

![BUG-006 – original screenshot 1](screenshots/BUG-006-01.png)

*BUG-006 — original execution screenshot 1 of 1.*

---

## BUG-007  |  Checkout

### Checkout is allowed with an empty cart; Overview shows $0.00 order with active Finish button

| Field | Details |
| --- | --- |
| Related test / requirement | TC-040 / REQ-035 |
| Status | New — reported against training baseline |
| Severity / Priority | Medium — checkout advances with an empty cart. / Medium |
| Preconditions | Logged in as standard_user; cart is empty |
| Steps to reproduce | 1. Open the cart
2. Click "Checkout"
3. Enter "Ahmad" / "Ali" / "41411" and click Continue |
| Expected result | Checkout is blocked when the cart is empty. |
| Actual result | Checkout proceeds to Overview with no items, Total $0.00, and an active Finish button. |
| Review note | The active Finish button was observed; completion of an empty order was not verified. |

### Screenshot evidence

![BUG-007 – original screenshot 1](screenshots/BUG-007-01.png)

*BUG-007 — original execution screenshot 1 of 2.*

![BUG-007 – original screenshot 2](screenshots/BUG-007-02.png)

*BUG-007 — original execution screenshot 2 of 2.*

---

## BUG-008  |  Checkout

### Text typed in Last Name is written into First Name for problem_user

| Field | Details |
| --- | --- |
| Related test / requirement | TC-041 / REQ-020 |
| Status | New — reported against training baseline |
| Severity / Priority | High — required Last Name cannot be entered correctly; checkout is at risk of being blocked. / High |
| Preconditions | Logged in as problem_user; cart has 1 product; Checkout: Your Information page open |
| Steps to reproduce | 1. Type "Ahmad" in First Name
2. Click the Last Name field and type "Ali"
3. Observe both fields |
| Expected result | "Ali" appears in Last Name; First Name stays "Ahmad". |
| Actual result | "Ali" replaces "Ahmad" in First Name; Last Name stays empty. |

### Screenshot evidence

![BUG-008 – original screenshot 1](screenshots/BUG-008-01.png)

*BUG-008 — original execution screenshot 1 of 1.*

---

## BUG-009  |  Menu & Session

### Menu > About opens saucelabs.com with a "403 Forbidden" error

| Field | Details |
| --- | --- |
| Related test / requirement | TC-047 / REQ-024 |
| Status | External dependency issue — pending investigation |
| Severity / Priority | Low (external informational link) / Low |
| Preconditions | Logged in as standard_user; Products page displayed |
| Steps to reproduce | 1. Open the menu
2. Click "About" |
| Expected result | The Sauce Labs website opens. |
| Actual result | saucelabs.com opens with a "403 Forbidden" page. |
| Review note | Navigation to saucelabs.com succeeded. The 403 response may originate outside Swag Labs. External page functionality is outside scope; retain original Fail pending BA disposition. |

### Screenshot evidence

![BUG-009 – original screenshot 1](screenshots/BUG-009-01.png)

*BUG-009 — original execution screenshot 1 of 1.*

---

## BUG-010  |  Menu & Session

### Reset App State clears the cart badge but product buttons still show "Remove"

| Field | Details |
| --- | --- |
| Related test / requirement | TC-049 / REQ-026 |
| Status | New — reported against training baseline |
| Severity / Priority | Medium (page shows wrong cart state; user may think items are still in the cart) / Medium |
| Preconditions | Logged in as standard_user; Backpack, Bike Light and Bolt T-Shirt in cart |
| Steps to reproduce | 1. Open the menu
2. Click "Reset App State"
3. Close the menu without refreshing
4. Check the product buttons |
| Expected result | Cart badge disappears and all product buttons return to "Add to cart". |
| Actual result | Cart badge disappears, but Backpack, Bike Light and Bolt T-Shirt still show "Remove". |

### Screenshot evidence

![BUG-010 – original screenshot 1](screenshots/BUG-010-01.png)

*BUG-010 — original execution screenshot 1 of 1.*

---

## BUG-011  |  Product Details

### Invalid product page displays invalid price and an active Add to cart button

| Field | Details |
| --- | --- |
| Related test / requirement | TC-017 / REQ-029 (observation beyond current expected result) |
| Status | Pending BA review — not a confirmed defect |
| Severity / Priority | Medium / Medium (proposed) |
| Preconditions | Logged in as standard_user; Products page displayed. |
| Steps | Open https://www.saucedemo.com/inventory-item.html?id=99 and observe the page. |
| Expected result | ITEM NOT FOUND or equivalent message. Whether other product controls must be hidden is not specified. |
| Actual result | ITEM NOT FOUND displayed with unrelated description, invalid price ($√-1), product image and active Add to cart button. |
| Disposition | TC-017 remains Pass against REQ-029. Clarify expected behavior before confirming defect. |
| Evidence | Recorded actual result in Test Cases workbook; no screenshot supplied for this observation. |

