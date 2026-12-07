# Swag Labs – Manual Testing Test Plan

| Document Information | Details |
| --- | --- |
| Version | 1.0 |
| Date | 2026-12-06 |
| Prepared by | Raghad Almehmadi |
| Status | Reviewed with revisions; remaining requirements pending |
| Project type | Independent QA portfolio / training project |

## 1. Project Name

**Swag Labs** is a demo e-commerce web application (https://www.saucedemo.com). Users log in, browse products, add items to a cart and complete checkout.

## 2. Test Objective

The goal is to verify that the core user journey (login, product browsing, cart and checkout) works as specified and handles invalid input correctly.

- Confirm that all approved functional requirements are met, including login requirements (REQ-001 to REQ-011) and shopping flow requirements once approved.
- Identify and report defects with clear reproduction steps and evidence.
- Check how the system responds to invalid data, empty fields and restricted users such as `locked_out_user`.
- Provide a simulated go/no-go recommendation based on test results and residual risks.

## 3. In Scope

| Module | Features Covered |
| --- | --- |
| Login | Valid and invalid credentials, mandatory fields, error messages, locked users, case sensitivity, whitespace handling, validation precedence and redirect to Products page |
| Products (Inventory) | Product list display (name, image, description, price); sorting: A–Z, Z–A, price low–high, price high–low |
| Product Details | Opening a product, details matching the list, Back to products |
| Cart | Add and remove items, cart badge count, cart contents, Continue Shopping |
| Checkout | Information form (First Name, Last Name, Postal Code) with mandatory-field validation; Overview (items, item total, tax, total); Finish; confirmation page |
| Menu & Session | All Items, About link, Logout, Reset App State; direct URL access without login |

The scope is provisional for modules other than Login until their training requirements are defined and reviewed.

## 4. Out of Scope

- Real payment processing (no real payment gateway).
- User registration, password reset and account management (not provided by the demo application).
- Backend, API and database testing.
- Load, stress and performance testing.
- Security testing, vulnerability assessments and penetration testing.
- Cross-browser and cross-platform testing outside the specified environment.
- Mobile devices and responsive testing.
- Third-party page functionality (X, Facebook, LinkedIn and Sauce Labs About page); only link navigation is checked.
- Automated test execution; automation will be covered in a separate portfolio project.

## 5. Test Types and Techniques

| Test Type | Purpose |
| --- | --- |
| Functional Testing | Verify each feature against approved requirements |
| Positive & Negative Testing | Verify valid inputs succeed and invalid, empty or restricted inputs are rejected appropriately |
| UI / Visual Testing | Check layouts, images, labels and buttons, including the `visual_user` account |
| Smoke Testing | Quickly check the critical path (login → add to cart → checkout) before detailed execution and after identifiable changes |
| Regression Testing | Re-run relevant existing cases following changes or fixes, when available |
| Exploratory Testing | Conduct focused exploratory sessions to discover additional defects (e.g., using `problem_user` and `error_user`) |
| Basic Usability Testing | Check navigation clarity and understandable error messages |

**Test design techniques:** Equivalence Partitioning, Boundary Value Analysis (where defined boundaries exist), Decision Table Testing and Error Guessing.


## 6. Test Environment

| Item | Details |
| --- | --- |
| Application URL | [https://www.saucedemo.com](https://www.saucedemo.com) |
| Device | MacBook Pro 13-inch |
| Operating System | macOS Sonoma |
| OS Version | 14.8.9 (Build 23J631) |
| Browser | Google Chrome |
| Browser Version | 158.0.8127.38 (Official Build) (arm64) |
| Application Build | Not provided – public demo environment |
| Network | Stable internet connection |
| Execution Date | 06-Dec-2026 |
| Test Accounts | `standard_user`, `locked_out_user`, `problem_user`, `performance_glitch_user`, `error_user`, `visual_user` |
| Demo Password | `secret_sauce` |

Use `standard_user` for baseline functional tests and other accounts for relevant targeted scenarios. Intentional demo-account anomalies should be clearly identified in reports. Performance measurement remains out of scope.


## 7. Test Tools

| Tool | Used For |
| --- | --- |
| Jira | Defect tracking and reporting |
| Excel / Google Sheets | Test cases, Requirements Traceability Matrix (RTM), execution tracking |
| Chrome DevTools | Inspecting elements and checking console errors |
| macOS Screenshot (Cmd + Shift + 4) | Screenshots as defect evidence |
| GitHub | Version control and publication of sanitized portfolio deliverables |

## 8. Entry Criteria

Detailed test execution starts when:

- Requirements for the module under test are reviewed, approved and available.
- The test plan is reviewed and accepted.
- Relevant test cases are written, reviewed and ready.
- The environment is ready and the application URL is reachable.
- Test accounts and test data are available.
- An initial smoke check confirms the login page loads and `standard_user` can log in.

## 9. Exit Criteria

- All planned test cases are executed, or exceptions and reasons for blocked/not-run cases are documented and accepted.
- At least 95% of all planned test cases pass, as a project-specific training target.
- All critical business flow test cases pass; no critical cases are blocked or unexecuted.
- No Critical or High severity defects remain open for a go recommendation.
- Open Medium or Low severity defects are documented and accepted in the simulated stakeholder review.
- Every approved requirement is covered by at least one test case (RTM complete).
- The Test Summary Report is prepared and reviewed.

**Pass rate:** (Passed test cases / Total planned test cases) × 100. Blocked and not-run cases remain in the denominator and are not counted as passes. Report execution status separately.

If the criteria are not met, document the unmet criteria, residual risks and a no-go recommendation rather than claiming successful completion. Actual fixes, release decisions and stakeholder sign-off are not controlled by this independent training project.

## 10. Risks

Risk ratings are qualitative planning estimates (Low, Medium, High), not measured probabilities. Project risks and product coverage risks are identified below.

| Risk | Category | Likelihood | Impact | Risk Level | Mitigation |
| --- | --- | --- | --- | --- | --- |
| Unclear or incomplete requirements | Project | High | High | High | Review requirements early and clarify expected behavior with the simulated BA |
| Environment unavailable or unstable | Project | Low | High | Medium | Record downtime, report blockers and resume when available |
| Unexpected application changes or unavailable build details | Project | Medium | High | High | Record execution dates, prioritize critical flows and repeat smoke checks following observable changes |
| Limited time or resources | Project | Medium | High | High | Prioritize test cases by risk |
| Single device and browser coverage | Product | High | Medium | High | Disclose coverage limitations in the Test Summary Report |
| Shared account or residual cart state | Project | Medium | Medium | Medium | Reset application state, log out and verify relevant preconditions between cases |

## 11. Test Deliverables

| Deliverable | When |
| --- | --- |
| Requirements document | Before module test design; updated as requirements are approved |
| Test Plan | Before detailed execution |
| Test Scenarios & Test Conditions | Before execution |
| Test Cases (steps, test data, expected results) | Before execution |
| Requirements Traceability Matrix (RTM) | Before and during testing |
| Test Execution Report (Pass / Fail / Blocked / Not Run) | During testing |
| Defect / Bug Reports with screenshots | During testing |
| Test Summary Report | After testing |
| GitHub README and portfolio documentation | After testing |

## 12. Test Schedule

| Activity | Estimated Duration |
| --- | --- |
| Requirement Analysis | 1 day |
| Test Planning | 1 day |
| Test Design | 2 days |
| Test Execution | 2 days |
| Defect Reporting | During execution |
| Test Summary Report | 1 day |
| GitHub Documentation | 1 day |
| **Total** | **8 working days (estimated)** |

The schedule is a planning estimate and may be revised based on requirement complexity, findings and environment availability.

## 13. Project Limitations

This is an independent manual testing portfolio project using a public demo application. Requirements and acceptance criteria are defined for training purposes and are not official Sauce Labs specifications. Only login requirements have been defined so far; the remaining functional requirements will be added before their respective test design and execution. This plan does not represent completed testing or an actual release approval.

## 14. Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 2026-12-06 | Initial test plan incorporating review feedback, scope clarification, risk ratings and estimated schedule |
