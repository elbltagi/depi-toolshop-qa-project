# Toolshop QA Project

Software testing project on **[Practice Software Testing / Toolshop](https://practicesoftwaretesting.com)**,
carried out by the Bug Hunters QA team under the Digital Egypt Pioneers Initiative (DEPI),
Software Testing track. Reported 11 November 2026.

This repository holds the testing documents. The UI automation suite lives in its own
repository: **[depi-automation-test-store](https://github.com/elbltagi/depi-automation-test-store)**.

## The web run in numbers

Toolshop, the web application.

| | |
|---|---|
| User stories (one per module) | 10 |
| Test cases written | 603 |
| Executed | 602 (99.8%) |
| Passed | 470 |
| Failed | 130 |
| Blocked | 2 |
| Pass rate of executed cases | 78.1% |
| Defects logged | 59 |
| Static review comments | 46 |

## The mobile run in numbers

A different application: the Swag Labs Mobile App v2.7.1 on an Android emulator
(Pixel 7 AVD, Android 13).

| | |
|---|---|
| Modules | 4 |
| Test cases written | 159 |
| Executed | 137 (86.2%) |
| Passed | 113 |
| Failed | 24 |
| Blocked | 22 |
| Pass rate of executed cases | 82.5% |
| Defects logged | 35 |

---

## [user-stories/](user-stories)

Ten user stories as PDF, one per module: home page, product details, favorites,
cart, checkout, registration, authentication, account management, order history
and contact. The combined Sprint 1 document is here too, and
[`verify-against-the-app.md`](user-stories/verify-against-the-app.md), the checklist
used to confirm the message strings and field limits against the running application.

## [manual-testing/](manual-testing)

The execution phase and everything it produced.

| | |
|---|---|
| [`test-cases/`](manual-testing/test-cases) | Ten Excel workbooks, 603 cases in total, each with steps, expected result, actual result and verdict. |
| [`cross-module-test-cases/`](manual-testing/cross-module-test-cases) | The end to end purchase journey, the integration cases and the component cases that run across more than one module. |
| [`bug-reports/`](manual-testing/bug-reports) | Eight module bug reports plus the end to end purchase journey report. 59 defects with steps to reproduce, severity, priority and evidence. Word sources in `editable-docx/`. |
| [`summary-reports/`](manual-testing/summary-reports) | Ten per module summary reports, with the matching figures as PDF including a cross module roll up. |
| [`evidence/`](manual-testing/evidence) | The screenshots behind the defects and the end to end journey. |

## [static-testing/](static-testing)

Ten static review reports as PDF, with the Word sources in
[`editable-docx/`](static-testing/editable-docx) and the 42 captures they refer to
in [`evidence/`](static-testing/evidence).

46 review comments raised against the user stories before execution started, each
one with the part of the story it refers to. The number of comments per story is
not the same, because the stories are not the same size: registration has six and
favorites has three.

## [mobile-testing/](mobile-testing)

Testing of the Swag Labs Mobile App on an Android emulator, in four modules: login,
home page, product page, and cart and checkout. Four test case workbooks holding 159
cases, four bug reports, and four summary reports. The target application is not
Toolshop, which is why its numbers are reported separately above.

---

## Known gaps

Stated here rather than left to be discovered:

1. **US-008 and US-009** were executed and produced 29 failures that were never
   written up as individual defect reports. They exist only as a Failed verdict in
   the workbooks.
2. **Mobile testing** covers the Swag Labs Mobile App, not Toolshop. Toolshop itself
   was not tested on a mobile device or emulator.
3. The user stories were written from the application's documented behaviour.
   [`user-stories/verify-against-the-app.md`](user-stories/verify-against-the-app.md)
   is the checklist used to confirm the message strings and field limits against the
   running application.

## Team

Bug Hunters QA team, DEPI Software Testing track:
Youssef Elbeltagi, Abdulrahman, Hend, Mostafa, Mos3ad, Mohammed.
