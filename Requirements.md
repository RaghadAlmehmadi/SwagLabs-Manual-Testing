# Swag Labs — Software Requirements

## 1. Project Overview

- **Project:** Swag Labs Manual Testing
- **Application:** https://www.saucedemo.com/
- **Scope:** Login, Products, Product Details, Cart, Checkout, Menu and Session
- **Version:** 1.1
- **Status:** Approved for training
- **Total requirements:** 38

This document defines simulated business requirements for a QA portfolio project. It is not an official Sauce Labs specification. The requirements define expected behavior, not observed behavior or verified test results. Differences identified during execution must be recorded and reviewed against this training baseline.

## 2. Functional Requirements

### Login

| Requirement ID | Requirement |
| --- | --- |
| REQ-001 | The user must be able to log in using valid credentials, provided the account is not locked. |
| REQ-002 | The system must reject invalid credentials. |
| REQ-003 | Username is a mandatory field. |
| REQ-004 | Password is a mandatory field. |
| REQ-005 | The system must display an appropriate error message when login fails. |
| REQ-006 | The user must be redirected to the Products page after successful login. |
| REQ-007 | Locked users must not be allowed to log in, even with valid credentials. |
| REQ-008 | Username must be case-sensitive. |
| REQ-009 | Password must be case-sensitive. |
| REQ-010 | The system must reject usernames containing leading or trailing spaces. |
| REQ-011 | If both fields are empty, username validation must take precedence. |

### Products (Inventory)

| Requirement ID | Requirement |
| --- | --- |
| REQ-012 | The Products page must display all six products with the correct name, image, description and price. Each product must show an "Add to cart" button when not in the cart and a "Remove" button when in the cart. |
| REQ-013 | The user must be able to sort products by Name (A–Z, Z–A) and Price (low–high, high–low). |
| REQ-014 | Clicking a product's name or image must open its Product Details page. |

### Product Details

| Requirement ID | Requirement |
| --- | --- |
| REQ-015 | The Product Details page must show the same name, description, price and image as the list, with Add/Remove and "Back to products" buttons. |

### Cart

| Requirement ID | Requirement |
| --- | --- |
| REQ-016 | The user must be able to add a product to the cart from the Products page or the Details page; the button must change to "Remove". |
| REQ-017 | The cart badge must show the correct number of items and disappear when the cart is empty. |
| REQ-018 | The user must be able to remove a product from the Products page, Details page or Cart page. |
| REQ-019 | The Cart page must list added items (quantity, name, description, price), with "Continue Shopping" and "Checkout" buttons. Continue Shopping must return the user to Products while retaining cart contents; Checkout must open the Checkout Information page for a non-empty cart. |

### Checkout

| Requirement ID | Requirement |
| --- | --- |
| REQ-020 | First Name, Last Name and Postal Code are mandatory on the Checkout Information page. Valid completed fields must allow the user to continue to Checkout Overview. |
| REQ-021 | The system must display an error message when a mandatory checkout field is empty. |
| REQ-022 | The Checkout Overview must show the items, Item total, Tax and Total, where Total = Item total + Tax. |
| REQ-023 | Clicking "Finish" must show the order confirmation page and empty the cart. |

### Menu & Session

| Requirement ID | Requirement |
| --- | --- |
| REQ-024 | The menu must contain All Items, About, Logout and Reset App State. All Items must return to Products, About must open the Sauce Labs website, and the X button must close the menu. |
| REQ-025 | Logout must return the user to the Login page and end the session. |
| REQ-026 | Reset App State must clear the cart and reset the product buttons. |
| REQ-027 | Protected pages (Products, Product Details, Cart, Checkout Information, Checkout Overview and Checkout Complete) must not be accessible without login. Unauthenticated access must redirect to Login with an appropriate error message. |

### Additional Business Rules

| Requirement ID | Requirement |
| --- | --- |
| REQ-028 | Product sorting must reset to A–Z after refreshing the page. |
| REQ-029 | An invalid product ID must display a product-not-found message. |
| REQ-030 | Cart contents must be retained when the same user logs out and logs in again. |
| REQ-031 | Cancel on the Checkout Information page must return the user to the Cart page. |
| REQ-032 | Cancel on the Checkout Overview page must return the user to the Products page without completing the order. |
| REQ-033 | Checkout fields containing only whitespace must be rejected. |
| REQ-034 | Postal Code must accept alphanumeric characters and reject unsupported special characters. |
| REQ-035 | Checkout must not proceed when the cart is empty. |
| REQ-036 | Checkout validation must check First Name, Last Name and Postal Code in that order. |
| REQ-037 | Tax must be calculated at 8% of the item total, rounded to two decimal places. |
| REQ-038 | Back Home must return the user to the Products page after order completion. |

## 3. Error Message Requirements

The following expected message text is approved for this training project under REQ-005. These are expected results, not observed results.

| Condition | Expected error message | Related requirements |
| --- | --- | --- |
| Invalid credentials | Username and password do not match any user in this service | REQ-002, REQ-005 |
| Empty username | Username is required | REQ-003, REQ-005 |
| Empty password with a non-empty username | Password is required | REQ-004, REQ-005 |
| Both fields empty | Username is required | REQ-003, REQ-004, REQ-005, REQ-011 |
| Locked user with correct credentials | Sorry, this user has been locked out. | REQ-005, REQ-007 |

The exact presentation of error messages, including any UI prefix, is not specified. The expected message for case mismatches or whitespace is not separately specified beyond the requirement to reject login and display an appropriate error.

### Checkout validation

| Condition | Expected error message | Related requirements |
| --- | --- | --- |
| First Name empty | Error: First Name is required | REQ-020, REQ-021 |
| Last Name empty, First Name valid | Error: Last Name is required | REQ-020, REQ-021 |
| Postal Code empty, preceding fields valid | Error: Postal Code is required | REQ-020, REQ-021 |
| All fields empty | Error: First Name is required | REQ-020, REQ-021, REQ-036 |

Exact messages for whitespace-only inputs, unsupported postal-code characters, empty-cart checkout and invalid product IDs are not specified; the required rejection or error behavior still applies. The precise set of unsupported special characters is not defined.

## 4. Test Data Reference

Public demonstration accounts (expected functional behavior applies regardless of account unless explicitly restricted):

| Username | Password |
| --- | --- |
| `standard_user` | `secret_sauce` |
| `locked_out_user` | `secret_sauce` |
| `problem_user` | `secret_sauce` |
| `performance_glitch_user` | `secret_sauce` |
| `error_user` | `secret_sauce` |
| `visual_user` | `secret_sauce` |

## 5. Revision History

| Version | Description |
| --- | --- |
| 1.0 | Initial login requirements (REQ-001–REQ-011) and login error messages. |
| 1.1 | Preserved login IDs; renumbered remaining modules to REQ-012–REQ-027; added REQ-028–REQ-038; clarified navigation, product button state, protected pages and checkout validation based on the reviewed scenarios. |
