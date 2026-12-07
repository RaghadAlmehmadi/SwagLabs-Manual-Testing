# Swag Labs — Test Summary Report

| Document Information | Details |
| --- | --- |
| Project | Swag Labs Manual Testing |
| Prepared by | Raghad Almehmadi |
| Version | 1.0 |
| Date | 2026-12-06 |
| Requirements baseline | v1.1 |
| Status | Completed execution; review pending |
| Release recommendation | NO-GO (simulated) |

## 1. Project Overview

Swag Labs is a public demonstration e-commerce application (https://www.saucedemo.com). This independent QA portfolio project evaluates its functional behavior against 38 simulated business requirements. These requirements are not official Sauce Labs specifications, and some demo accounts intentionally exhibit anomalous behavior.

## 2. Document Objective

Summarize manual test execution, requirement coverage, reported defects, deviations from the test plan, residual risks and the release recommendation. This report reflects recorded execution results, not an independent retest or actual production release approval.


## 3. Test Scope and Environment

Testing covered Login, Products, Product Details, Cart, Checkout, and Menu & Session, including valid and invalid inputs, navigation, session behavior, and selected UI checks.

API, database, performance, security, automation, mobile, cross-browser, and third-party page functionality were outside scope. Only external link navigation was in scope.

| Item | Details |
| --- | --- |
| Device | MacBook Pro 13-inch |
| Operating System | macOS Sonoma 14.8.9 (Build 23J631) |
| Browser | Google Chrome |
| Browser Version | 158.0.8127.38 (Official Build) (arm64) |
| Application Build | Not provided (public demo) |
| Recorded Execution Date | 06-Dec-2026; TC-012 date remains unconfirmed |
| Execution Method | Manual Testing |


## 4. Test Execution Summary

| Metric | Result |
| --- | ---: |
| Planned consolidated test cases | 49 |
| Executed | 49 |
| Passed | 39 |
| Failed | 10 |
| Blocked | 0 |
| Not Run | 0 |
| Execution rate | 100% |
| Pass rate | 79.59% |
| Failure rate | 20.41% |

Pass rate = 39 / 49 × 100. Execution rate = (39 + 10) / 49 × 100. These metrics use consolidated test cases, not individual data variants. A grouped case fails when any variant fails.

### Results by Module

| Module | Total | Passed | Failed | Pass Rate |
| --- | ---: | ---: | ---: | ---: |
| Login | 6 | 6 | 0 | 100% |
| Products Page | 7 | 5 | 2 | 71.43% |
| Product Details | 5 | 4 | 1 | 80% |
| Cart | 10 | 9 | 1 | 90% |
| Checkout | 15 | 11 | 4 | 73.33% |
| Menu & Session | 6 | 4 | 2 | 66.67% |
| **Total** | **49** | **39** | **10** | **79.59%** |

Checkout recorded the most failures (4); Menu & Session recorded the lowest pass rate. Login passed all recorded cases.

## 5. Traceability and Coverage

| Artifact | Mapped | Total | Mapping Coverage |
| --- | ---: | ---: | ---: |
| Requirements | 38 | 38 | 100% |
| Test Conditions | 47 | 47 | 100% |
| Test Scenarios | 71 | 71 | 100% |

The workbook contains requirement, condition and scenario references. These figures measure mapping completeness, not proof that every requirement passed or that every possible behavior was tested. TC-019 was retired as a duplicate; SC-031 was mapped to TC-014 based on recorded evidence. A separate RTM workbook was not produced; traceability is maintained in the Test Cases sheet.

## 6. Defect Summary

Nine application defects were reported against the training baseline, one external dependency issue requires investigation, and one additional observation requires simulated BA review.

| Classification | Critical | High | Medium | Low | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Reported application defects | 0 | 3 | 5 | 1 | 9 |
| External dependency issue (pending) | 0 | 0 | 0 | 1 | 1 |
| Additional observation (proposed) | 0 | 0 | 1 | 0 | 1 |

| Bug ID | Test Case | Finding | Severity | Disposition |
| --- | --- | --- | --- | --- |
| BUG-001 | TC-010 | Incorrect product images | Medium | New |
| BUG-002 | TC-011 | Sorting does not work | Medium | New |
| BUG-003 | TC-016 | Incorrect product details open | High | New |
| BUG-004 | TC-027 | Three products cannot be added to cart | High | New |
| BUG-005 | TC-038 | Whitespace-only checkout fields accepted | Medium | New |
| BUG-006 | TC-039 | Unsupported postal-code characters accepted | Low | New (training assumption) |
| BUG-007 | TC-040 | Empty cart reaches checkout overview | Medium | New |
| BUG-008 | TC-041 | Last Name input updates First Name | High | New |
| BUG-009 | TC-047 | External About page returns HTTP 403 | Low | Investigation pending |
| BUG-010 | TC-049 | Reset App State leaves stale product buttons | Medium | New |
| BUG-011 | TC-017 | Invalid product page displays invalid price and active Add to cart | Medium (proposed) | BA review pending |

BUG-009 retains its original Fail result pending scope/disposition review, although navigation succeeded. BUG-011 is not a confirmed defect or additional failed test: TC-017 passed the current product-not-found requirement. BUG-006 uses the documented training assumption that `@` and `#` are unsupported. BUG-007 demonstrates reaching Overview with an empty cart; completed order placement was not verified.

## 7. Exit Criteria Assessment

| Test Plan Criterion | Assessment |
| --- | --- |
| All planned cases executed or exceptions accepted | Met — 49/49 executed |
| At least 95% planned-case pass rate | Not met — 79.59% |
| All critical business flow cases pass; none blocked or unexecuted | Not met — reported failures affect product selection, cart and checkout for targeted accounts |
| No open Critical or High severity defects | Not met — 3 High defects remain open |
| Open Medium/Low defects documented and accepted | Partially met — documented; acceptance not recorded |
| Every approved requirement mapped to at least one case | Met — 38/38 mapped in workbook |
| Test Summary Report prepared and reviewed | Prepared; review pending |

## 8. Deviations, Limitations and Residual Risks

- The original cases were consolidated to reduce duplicate documentation; one duplicate was retired, leaving 49 cases. Results are reported using this final baseline.
- The test plan v1.0 contains provisional wording about requirements outside Login; the later Requirements v1.1 baseline defines the full functional scope used for execution.
- Exact browser/OS versions and one execution date were not recorded; build information was unavailable.
- Testing was limited to one desktop environment; other browsers and devices remain unverified.
- Targeted demo accounts exhibit anomalies; these findings must not be generalized to a production application.
- Wrong product details, unavailable cart actions and incorrect checkout field behavior are the principal outstanding functional risks.
- External link availability and the invalid-product-page observation require further review.
- No corrected build was provided. Confirmation testing and post-fix regression testing were not performed, and no stakeholder acceptance is claimed.

## 9. Conclusion and Release Recommendation

**NO-GO against the simulated training exit criteria.**

Execution is complete, but the application does not meet the 95% pass-rate target and three High severity defects remain open. The recommendation concerns the training baseline only; it is not an official release decision for Sauce Labs.

Recommended next actions are to prioritize BUG-003, BUG-004 and BUG-008, review the remaining defects and pending observations, confirm the environment details, and perform confirmation and risk-based regression testing if a corrected build becomes available.

## 10. Reference Documents and Deliverables

| Document | Status |
| --- | --- |
| [Requirements.md](Requirements.md) | v1.1 baseline |
| [Test-Plan.md](Test-Plan.md) | v1.0 |
| [Test-Conditions-and-Scenarios.md](Test-Conditions-and-Scenarios.md) | v1.2 |
| [Swag_Labs_Test_Cases_Final.xlsx](Swag_Labs_Test_Cases_Final.xlsx) | v1.4; execution results and traceability |
| [Defect-Report.md](Defect-Report.md) | v1.1; includes linked screenshot evidence |
| Test-Summary-Report.md | v1.0; prepared for review |

Relative links assume these files are placed at the repository root and the defect screenshots remain in the `screenshots/` directory.

## 11. Revision History

| Version | Date | Description |
| --- | --- | --- |
| 1.0 | 2026-12-06 | Initial summary based on final execution workbook, defect report, requirements baseline and test plan. |
