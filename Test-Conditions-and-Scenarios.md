# Swag Labs — Test Conditions and Test Scenarios

## 1. Project Overview

Swag Labs (https://www.saucedemo.com/) is a demonstration e-commerce web application covering login, product browsing, product details, cart, checkout, menu and session management. This document supports an independent manual testing portfolio.

## 2. Document Objective

Define what must be tested and the high-level scenarios that will verify the approved training requirements REQ-001 through REQ-038. Each scenario is linked to its requirement and test condition to support detailed test case design and the RTM.

## 3. Test Design Conventions

- Expected results are based on the simulated requirements baseline, not observed behavior. No tests have been executed for this document.
- Use `standard_user` unless another account is specified; password: `secret_sauce` unless testing invalid input.
- Start with an appropriate clean state unless the scenario specifically tests retained state.
- Functional scenarios using problem accounts are not automatically negative tests. Negative scenarios exercise invalid input or prohibited actions.
- Scenario and condition IDs are consolidated into new sequential identifiers. Previous draft IDs are retained in a reference column where applicable.
- Exact unspecified error text, product-not-found wording and unsupported postal-code character sets require clarification if needed; no invented exact messages are assumed.

## 4. Test Conditions and Test Scenarios

### 4.1 Login

#### Test Conditions

| ID | Requirement IDs | Test Condition |
| --- | --- | --- |
| TCOND-001 | REQ-001, REQ-006 | Verify Valid credentials |
| TCOND-002 | REQ-002, REQ-005 | Verify Invalid password |
| TCOND-003 | REQ-002, REQ-005 | Verify Invalid username |
| TCOND-004 | REQ-002, REQ-005 | Verify Both credentials invalid |
| TCOND-005 | REQ-003, REQ-005 | Verify Empty username |
| TCOND-006 | REQ-004, REQ-005 | Verify Empty password |
| TCOND-007 | REQ-003, REQ-004, REQ-005, REQ-011 | Verify Both fields empty |
| TCOND-008 | REQ-005 | Verify Login error messages |
| TCOND-009 | REQ-006 | Verify Successful login navigation |
| TCOND-010 | REQ-005, REQ-007 | Verify Locked account |
| TCOND-011 | REQ-002, REQ-005, REQ-008 | Verify Username case sensitivity |
| TCOND-012 | REQ-002, REQ-005, REQ-009 | Verify Password case sensitivity |
| TCOND-013 | REQ-005, REQ-010 | Verify Username whitespace |

#### Test Scenarios

| ID | Type | Requirement IDs | Condition ID | Scenario / Test Data | Expected Result | Previous ID |
| --- | --- | --- | --- | --- | --- | --- |
| SC-001 | Positive | REQ-001, REQ-006 | TCOND-001 | Log in with standard_user / secret_sauce | Login succeeds and Products opens. | PS-01 |
| SC-002 | Negative | REQ-002, REQ-005 | TCOND-002 | Log in with standard_user / wrong123 | Login is rejected; Username and password do not match any user in this service. | NS-01 |
| SC-003 | Negative | REQ-002, REQ-005 | TCOND-003 | Log in with fake_user / secret_sauce | Login is rejected; Username and password do not match any user in this service. | NS-02 |
| SC-004 | Negative | REQ-002, REQ-005 | TCOND-004 | Log in with fake_user / wrong123 | Login is rejected; Username and password do not match any user in this service. | NS-03 |
| SC-005 | Negative | REQ-003, REQ-005 | TCOND-005 | Leave username empty; enter secret_sauce | Login is blocked; Username is required. | NS-04 |
| SC-006 | Negative | REQ-004, REQ-005 | TCOND-006 | Enter standard_user; leave password empty | Login is blocked; Password is required. | NS-05 |
| SC-007 | Negative | REQ-003, REQ-004, REQ-005, REQ-011 | TCOND-007 | Submit both fields empty | Login is blocked; Username is required. | NS-06 |
| SC-008 | Negative | REQ-005 | TCOND-008 | Repeat invalid and locked-account login scenarios | The applicable approved error message is displayed. | — |
| SC-009 | Positive | REQ-006 | TCOND-009 | Log in with standard_user / secret_sauce | Products page opens. | PS-02 |
| SC-010 | Negative | REQ-007, REQ-005 | TCOND-010 | Log in with locked_out_user / secret_sauce | Login is blocked; Sorry, this user has been locked out. | NS-07 |
| SC-011 | Negative | REQ-008, REQ-002, REQ-005 | TCOND-011 | Log in with STANDARD_USER / secret_sauce | Login is rejected with an appropriate error. | NS-08 |
| SC-012 | Negative | REQ-009, REQ-002, REQ-005 | TCOND-012 | Log in with standard_user / SECRET_SAUCE | Login is rejected with an appropriate error. | NS-09 |
| SC-013 | Negative | REQ-010, REQ-005 | TCOND-013 | Test leading, trailing and both-side spaces around standard_user with valid password | Login is rejected with an appropriate error. | NS-10 |

### 4.2 Products Page

#### Test Conditions

| ID | Requirement IDs | Test Condition |
| --- | --- | --- |
| TCOND-014 | REQ-012, REQ-016 | Verify product list display |
| TCOND-015 | REQ-013 | Verify name sorting |
| TCOND-016 | REQ-013 | Verify price sorting |
| TCOND-017 | REQ-014 | Verify product details navigation |
| TCOND-018 | REQ-013 | Verify sorting with alternate account |
| TCOND-019 | REQ-028 | Verify sorting reset on refresh |

#### Test Scenarios

| ID | Type | Requirement IDs | Condition ID | Scenario / Test Data | Expected Result | Previous ID |
| --- | --- | --- | --- | --- | --- | --- |
| SC-014 | Positive | REQ-012 | TCOND-014 | Log in as `standard_user` and view the Products page | Six products display correct name, image, description and price; each shows Add to cart when the cart is empty. | PS-06 |
| SC-015 | Positive | REQ-013 | TCOND-015 | Sort by Name (Z to A) | Products are listed in reverse alphabetical order | PS-07 |
| SC-016 | Positive | REQ-013 | TCOND-016 | Sort by Price (low to high) | Products are listed from the cheapest to the most expensive | PS-08 |
| SC-017 | Positive | REQ-013 | TCOND-016 | Sort by Price (high to low) | Products are listed from the most expensive to the cheapest | PS-09 |
| SC-018 | Positive | REQ-014 | TCOND-017 | Click a product name | The Details page for that same product opens | PS-10 |
| SC-019 | Functional | REQ-012 | TCOND-014 | Log in as `problem_user` and view the products | Each product displays its correct corresponding image. | NS-13 |
| SC-020 | Functional | REQ-013 | TCOND-018 | Sort as `problem_user` | Products are sorted according to the selected option. | NS-14 |
| SC-021 | Functional | REQ-028 | TCOND-019 | Sort, then refresh the page | Sorting resets to Name A–Z after refreshing. | NS-15 |
| SC-022 | Positive | REQ-013 | TCOND-015 | Sort by Name A–Z | Products are listed alphabetically. | New |
| SC-023 | Positive | REQ-014 | TCOND-017 | Click a product image | The selected product details open. | New |
| SC-024 | Positive | REQ-012, REQ-016 | TCOND-014 | Add a product then return to the list | Added product shows Remove; other products not in cart show Add to cart. | New |

### 4.3 Product Details

#### Test Conditions

| ID | Requirement IDs | Test Condition |
| --- | --- | --- |
| TCOND-020 | REQ-014, REQ-015 | Verify matching product details |
| TCOND-021 | REQ-015, REQ-016, REQ-017 | Verify adding from details |
| TCOND-022 | REQ-015 | Verify return to products |
| TCOND-023 | REQ-029 | Verify invalid product ID handling |
| TCOND-024 | REQ-015, REQ-017, REQ-018 | Verify removing from details |

#### Test Scenarios

| ID | Type | Requirement IDs | Condition ID | Scenario / Test Data | Expected Result | Previous ID |
| --- | --- | --- | --- | --- | --- | --- |
| SC-025 | Positive | REQ-015 | TCOND-020 | Open "Sauce Labs Backpack" | Name, description, price ($29.99) and image match the list | PS-11 |
| SC-026 | Positive | REQ-015, REQ-016, REQ-017 | TCOND-021 | Click Add to cart on the details page | The button changes to Remove and the badge shows 1. | PS-12 |
| SC-027 | Positive | REQ-015 | TCOND-022 | Click "Back to products" | The user returns to the Products page | PS-13 |
| SC-028 | Functional | REQ-014, REQ-015 | TCOND-020 | Open a product as `problem_user` | The selected product opens and its details match the list. | NS-16 |
| SC-029 | Negative | REQ-029 | TCOND-023 | Change the product id in the URL to one that does not exist (e.g. `?id=99`) | A product-not-found message is displayed; exact wording is unspecified. | NS-17 |
| SC-030 | Positive | REQ-015, REQ-018, REQ-017 | TCOND-024 | Remove an added product from its details page | Product is removed, button returns to Add to cart and badge updates. | New |

### 4.4 Cart

#### Test Conditions

| ID | Requirement IDs | Test Condition |
| --- | --- | --- |
| TCOND-025 | REQ-016, REQ-017 | Verify adding products |
| TCOND-026 | REQ-017, REQ-018 | Verify cart badge count |
| TCOND-027 | REQ-017, REQ-018 | Verify removing products |
| TCOND-028 | REQ-019 | Verify cart contents |
| TCOND-029 | REQ-019 | Verify continue shopping |
| TCOND-030 | REQ-030 | Verify cart persistence |
| TCOND-031 | REQ-019 | Verify checkout navigation |

#### Test Scenarios

| ID | Type | Requirement IDs | Condition ID | Scenario / Test Data | Expected Result | Previous ID |
| --- | --- | --- | --- | --- | --- | --- |
| SC-031 | Positive | REQ-016, REQ-017 | TCOND-025 | Add 1 product | The button changes to Remove and the badge shows 1 | PS-14 |
| SC-032 | Positive | REQ-017 | TCOND-026 | Add all 6 products | The badge shows 6 | PS-15 |
| SC-033 | Positive | REQ-018 | TCOND-027 | Remove a product from the Cart page | The item disappears and the badge decreases by 1 | PS-16 |
| SC-034 | Positive | REQ-019 | TCOND-028 | Open the cart after adding 2 products | Both products appear with correct name, price and quantity 1 | PS-17 |
| SC-035 | Positive | REQ-019 | TCOND-029 | Click Continue Shopping | The user returns to the Products page and the cart is kept | PS-18 |
| SC-036 | Positive | REQ-030 | TCOND-030 | Add products, log out, then log in again | The same user’s cart contents are retained after logging in again. | PS-19 |
| SC-037 | Functional | REQ-017, REQ-018 | TCOND-026 | Remove all products | All items are removed and the badge disappears. | NS-18 |
| SC-038 | Functional | REQ-019 | TCOND-028 | Open the cart while it is empty | An empty cart is displayed without errors. | NS-19 |
| SC-039 | Functional | REQ-016 | TCOND-025 | Add to cart as `problem_user` or `error_user` | Each selected product is added and its button changes to Remove. | NS-20 |
| SC-040 | Positive | REQ-018, REQ-017 | TCOND-027 | Remove an added product on Products page | Product is removed, button returns to Add to cart and badge updates. | New |
| SC-041 | Positive | REQ-019 | TCOND-028 | Check names, descriptions, prices and quantities against selected products | Cart details match selected products. | New |
| SC-042 | Positive | REQ-019 | TCOND-031 | Click Checkout with a non-empty cart | Checkout Information opens. | New |

### 4.5 Checkout

#### Test Conditions

| ID | Requirement IDs | Test Condition |
| --- | --- | --- |
| TCOND-032 | REQ-020 | Verify valid checkout information |
| TCOND-033 | REQ-022, REQ-037 | Verify checkout totals and tax |
| TCOND-034 | REQ-017, REQ-023 | Verify order completion |
| TCOND-035 | REQ-038 | Verify back home navigation |
| TCOND-036 | REQ-032 | Verify cancel from overview |
| TCOND-037 | REQ-020, REQ-021, REQ-036 | Verify mandatory checkout fields |
| TCOND-038 | REQ-033 | Verify whitespace-only checkout inputs |
| TCOND-039 | REQ-020, REQ-034 | Verify postal code character validation |
| TCOND-040 | REQ-035 | Verify empty-cart checkout restriction |
| TCOND-041 | REQ-031 | Verify cancel from information |

#### Test Scenarios

| ID | Type | Requirement IDs | Condition ID | Scenario / Test Data | Expected Result | Previous ID |
| --- | --- | --- | --- | --- | --- | --- |
| SC-043 | Positive | REQ-020 | TCOND-032 | Fill in all checkout fields; data: `Raghad` / `Ali` / `41411` | The user moves to the Overview page | PS-20 |
| SC-044 | Positive | REQ-022, REQ-037 | TCOND-033 | Check the totals for 2 products; data: Backpack $29.99 + Bike Light $9.99 | Item total = $39.98; Tax = $3.20; Total = $43.18. | PS-21 |
| SC-045 | Positive | REQ-023, REQ-017 | TCOND-034 | Click Finish | Order confirmation page is displayed, cart is emptied and badge disappears. | PS-22 |
| SC-046 | Positive | REQ-038 | TCOND-035 | Click Back Home | Products page opens. | PS-23 |
| SC-047 | Positive | REQ-032 | TCOND-036 | Click Cancel on the Overview | Products page opens without completing the order. | PS-24 |
| SC-048 | Negative | REQ-020, REQ-021 | TCOND-037 | First Name empty; data: `""` / `Ali` / `41411` | "Error: First Name is required" | NS-21 |
| SC-049 | Negative | REQ-020, REQ-021 | TCOND-037 | Last Name empty; data: `Raghad` / `""` / `41411` | "Error: Last Name is required" | NS-22 |
| SC-050 | Negative | REQ-020, REQ-021 | TCOND-037 | Postal Code empty; data: `Raghad` / `Ali` / `""` | "Error: Postal Code is required" | NS-23 |
| SC-051 | Negative | REQ-020, REQ-021, REQ-036 | TCOND-037 | All fields empty; data: `""` / `""` / `""` | Error: First Name is required; checkout cannot proceed. | NS-24 |
| SC-052 | Negative | REQ-033 | TCOND-038 | Fields contain only spaces; data: `"   "` | Whitespace-only input is rejected and checkout cannot proceed. | NS-25 |
| SC-053 | Negative | REQ-034 | TCOND-039 | Postal Code contains letters or symbols; data: `ABC@#` | Unsupported special characters are rejected; ABC@# is a candidate pending clarification of the supported character set. | NS-26 |
| SC-054 | Negative | REQ-035 | TCOND-040 | Check out with an empty cart | Checkout is blocked when the cart is empty. | NS-27 |
| SC-055 | Functional | REQ-020 | TCOND-032 | Enter a Last Name as `problem_user`; data: `Ali` | Valid last name is accepted. | NS-28 |
| SC-056 | Positive | REQ-031 | TCOND-041 | Click Cancel on Checkout Information | Cart page opens. | New |
| SC-057 | Positive | REQ-034, REQ-020 | TCOND-039 | Enter valid names and an alphanumeric postal code AB12 | Input is accepted and Overview opens. | New |
| SC-058 | Negative | REQ-036, REQ-020, REQ-021 | TCOND-037 | Enter valid first name; leave last name and postal code empty | Error: Last Name is required. | New |
| SC-059 | Negative | REQ-033 | TCOND-038 | In separate variations enter spaces only in first name, last name or postal code with other fields valid | Each whitespace-only field is rejected. | New |
| SC-060 | Positive | REQ-022 | TCOND-033 | Compare each Overview item to the cart and sum item prices | Items match cart and item total equals sum of prices. | New |

### 4.6 Menu, Logout & Session

#### Test Conditions

| ID | Requirement IDs | Test Condition |
| --- | --- | --- |
| TCOND-042 | REQ-024 | Verify menu options |
| TCOND-043 | REQ-024 | Verify All Items navigation |
| TCOND-044 | REQ-024 | Verify About navigation |
| TCOND-045 | REQ-025 | Verify logout |
| TCOND-046 | REQ-026 | Verify reset app state |
| TCOND-047 | REQ-027 | Verify unauthenticated access |

#### Test Scenarios

| ID | Type | Requirement IDs | Condition ID | Scenario / Test Data | Expected Result | Previous ID |
| --- | --- | --- | --- | --- | --- | --- |
| SC-061 | Positive | REQ-024 | TCOND-042 | Open the menu | All Items, About, Logout and Reset App State appear, plus a close (X) button | PS-25 |
| SC-062 | Positive | REQ-024 | TCOND-043 | Click All Items from the Cart page | The user returns to the Products page | PS-26 |
| SC-063 | Positive | REQ-024 | TCOND-044 | Click About | The Sauce Labs website opens | PS-27 |
| SC-064 | Positive | REQ-025 | TCOND-045 | Click Logout | The user is redirected to the Login page | PS-28 |
| SC-065 | Positive | REQ-026 | TCOND-046 | Add 3 products, then click Reset App State | The badge disappears and the cart is emptied | PS-29 |
| SC-066 | Functional | REQ-026 | TCOND-046 | After Reset App State, look at the product buttons | All product buttons return to Add to cart. | NS-29 |
| SC-067 | Negative | REQ-025 | TCOND-045 | After Logout, press the browser Back button | The user must not return to the Products page | NS-30 |
| SC-068 | Negative | REQ-027 | TCOND-047 | Open `/inventory.html` without logging in | Redirect to Login with an appropriate error message. | NS-31 |
| SC-069 | Negative | REQ-027 | TCOND-047 | Open `/cart.html` or `/checkout-step-one.html` without logging in | Redirect to Login with an appropriate error message. | NS-32 |
| SC-070 | Positive | REQ-024 | TCOND-042 | Click the X button after opening the menu | Menu closes. | New |
| SC-071 | Negative | REQ-027 | TCOND-047 | While logged out, open Product Details, Checkout Overview and Checkout Complete separately | Each protected page redirects to Login with an appropriate error. | New |

## 5. Coverage Summary

- Requirements referenced: 38 / 38 (100% scenario-level traceability).
- Test conditions: 47.
- Test scenarios: 71.
- Execution status: Not Run. This does not establish test case coverage, pass rate or application compliance.

## 6. Revision History

| Version | Description |
| --- | --- |
| 1.2 | Consolidated Login and remaining module conditions and scenarios; aligned with Requirements.md v1.1, added missing scenarios, corrected expected results and standardized IDs. |
