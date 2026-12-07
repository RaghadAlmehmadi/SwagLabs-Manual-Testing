# Swag Labs — Manual Software Testing

![Testing](https://img.shields.io/badge/Testing-Manual-blue) ![Execution](https://img.shields.io/badge/Execution-49%2F49-blue) ![Pass rate](https://img.shields.io/badge/Pass%20rate-79.59%25-orange)

**Author:** Raghad Almehmadi  
**Application under test:** [Swag Labs](https://www.saucedemo.com/)  
**Project type:** Independent QA portfolio project  
**Execution:** December 2026

## Project Overview

This project demonstrates an end-to-end manual software testing workflow for Swag Labs, a public demo e-commerce web application. It covers requirement analysis, test planning, test design, manual execution, defect reporting, traceability and test completion reporting.

The objective is to evaluate the core shopping journey against a defined training requirements baseline, identify functional defects, document reproducible evidence and assess release readiness against measurable exit criteria.

> The requirements are simulated for training and are not official Sauce Labs specifications. Some demo accounts intentionally exhibit anomalous behavior. This project is not an official audit or production release assessment.

## Test Scope

| Module | Coverage |
| --- | --- |
| Login | Valid and invalid credentials, mandatory fields, locked accounts, case sensitivity and validation |
| Products | Product information, images, sorting and navigation |
| Product Details | Product information consistency, invalid product IDs and cart actions |
| Cart | Add/remove items, cart badge, item details and cart persistence |
| Checkout | Required fields, input validation, order totals, tax, cancellation and confirmation |
| Menu & Session | Navigation, logout, reset state and protected-page access |

API, database, performance, security, automation, mobile and cross-browser testing were outside the scope of this project. External links were tested for navigation only.

## Testing Approach

- Requirement-based functional testing with positive and negative scenarios.
- Equivalence partitioning, boundary value analysis, decision tables and error guessing as planned design techniques.
- Risk-based prioritization of core shopping functionality.
- Selected UI, usability and exploratory checks using public demo accounts.
- Consolidated test cases with multiple data variants where appropriate.
- Defect documentation with expected and actual results, reproduction steps, severity, priority and screenshot evidence.


## Tools and Environment

| Tool / Environment | Purpose |
| --- | --- |
| Google Chrome 158.0.8127.38 (Official Build) (arm64) | Manual web application testing |
| macOS Sonoma 14.8.9 (Build 23J631) | Operating system |
| MacBook Pro 13-inch | Test device |
| Microsoft Excel | Test case design, execution tracking, summary, and traceability |
| Chrome DevTools | Browser inspection (planned support tool) |
| Screenshots | Visual defect evidence |
| Markdown and GitHub | Project documentation and portfolio presentation |

Application build information was not supplied by the public demo.


## Test Execution Results

| Metric | Result |
| --- | ---: |
| Planned test cases | 49 |
| Executed | 49 |
| Passed | 39 |
| Failed | 10 |
| Blocked / Not Run | 0 |
| Execution rate | 100% |
| Pass rate | 79.59% |
| Failure rate | 20.41% |

### Results by Module

| Module | Total | Passed | Failed |
| --- | ---: | ---: | ---: |
| Login | 6 | 6 | 0 |
| Products Page | 7 | 5 | 2 |
| Product Details | 5 | 4 | 1 |
| Cart | 10 | 9 | 1 |
| Checkout | 15 | 11 | 4 |
| Menu & Session | 6 | 4 | 2 |
| **Total** | **49** | **39** | **10** |

### Traceability

| Artifact | Mapped | Mapping coverage |
| --- | ---: | ---: |
| Requirements | 38/38 | 100% |
| Test conditions | 47/47 | 100% |
| Test scenarios | 71/71 | 100% |

Coverage indicates documented traceability, not that every requirement passed. Metrics are based on consolidated test cases rather than individual data variants.

## Defect Highlights

Nine application defects were reported against the training baseline (3 High, 5 Medium and 1 Low severity). One external dependency issue and one additional observation require further review.

| Defect | Finding | Severity |
| --- | --- | --- |
| BUG-003 | Selecting a product opens details for a different product | High |
| BUG-004 | Three of six products cannot be added to the cart for targeted accounts | High |
| BUG-008 | Typing in Last Name updates First Name instead | High |

For reproduction steps, test references and annotated screenshots, see the [Defect Report](Defect-Report.md).

## Release Recommendation

**NO-GO — simulated release assessment.**

The recorded pass rate of 79.59% is below the planned 95% threshold, and three High severity defects remain open. This recommendation applies only to the training baseline. No corrected build was provided, so confirmation testing and post-fix regression testing were not performed. One external link failure remains pending disposition; an additional invalid-product-page observation remains pending BA review.

See the [Test Summary Report](Test-Summary-Report.md) for the detailed exit criteria assessment and residual risks.

## Project Deliverables

| Document | Description |
| --- | --- |
| [Requirements](Requirements.md) | 38 simulated functional requirements and business rules (v1.1) |
| [Test Plan](Test-Plan.md) | Scope, strategy, risks, environment and entry/exit criteria |
| [Test Conditions and Scenarios](Test-Conditions-and-Scenarios.md) | 47 test conditions and 71 scenarios linked to requirements |
| [Test Cases and Execution Results](Swag_Labs_Test_Cases_Final.xlsx) | 49 consolidated cases, actual results, status, defect references and execution summary |
| [Defect Report](Defect-Report.md) | Reported defects, pending observations and screenshot evidence |
| [Test Summary Report](Test-Summary-Report.md) | Final execution metrics, coverage, limitations and release recommendation |
| [Screenshot Evidence](screenshots/) | Original annotated screenshots associated with defect reports |

## Repository Structure

```text
SwagLabs-Manual-Testing/
├── README.md
├── Requirements.md
├── Test-Plan.md
├── Test-Conditions-and-Scenarios.md
├── Swag_Labs_Test_Cases_Final.xlsx
├── Defect-Report.md
├── Test-Summary-Report.md
└── screenshots/
```

## How to Review or Reproduce

1. Review the requirements and test plan.
2. Open the test conditions and scenarios, then download the Excel workbook to inspect individual test steps and recorded outcomes.
3. Visit the public demo application and use the test accounts documented in the requirements file.
4. Follow the relevant preconditions, test steps and test data; compare the observed behavior with the expected results.
5. Review the defect evidence and test summary. Current demo behavior may differ from the recorded execution.

## Skills Demonstrated

Manual functional testing · Requirement analysis · Test planning · Test case design · Risk-based testing · Test execution · Defect reporting · Severity and priority assessment · Requirements traceability · Test completion reporting

---

Independent learning and portfolio project. All reported outcomes relate to the documented training execution; no official stakeholder approval or production release decision is claimed.
