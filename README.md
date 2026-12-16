# Toolshop QA Project

Software testing project on **[Practice Software Testing / Toolshop](https://practicesoftwaretesting.com)**,
carried out by the Bug Hunters QA team under the Digital Egypt Pioneers Initiative (DEPI),
Software Testing track. Reported 11 November 2026.

This repository holds the whole project: the testing documents and the UI automation
suite. The automation is also developed in its own repository,
[depi-automation-test-store](https://github.com/elbltagi/depi-automation-test-store),
where its commit history lives.

## The team

**Bug Hunters**, DEPI Software Testing track:

- Youssef El Beltagi, team leader
- Abdulrahman El Moghazy
- Hend Amr
- Mostafa El Gohary
- Mosad Essam
- Mohammed Maher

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
| [`us-008-us-009-re-execution-notes.md`](manual-testing/us-008-us-009-re-execution-notes.md) | The failed US-008 and US-009 cases run again on 7 December 2026 against a later build, case by case: what now passes, what still fails, and what stayed blocked. |

## [static-testing/](static-testing)

Ten static review reports as PDF, with the Word sources in
[`editable-docx/`](static-testing/editable-docx) and the 42 captures they refer to
in [`evidence/`](static-testing/evidence).

46 review comments raised against the user stories before execution started, each
one with the part of the story it refers to. The number of comments per story is
not the same, because the stories are not the same size: registration has six and
favorites has three.

## [automation/](automation)

Java 17 · Maven · Selenium 4 · TestNG 7 · ExtentReports 5

Twelve test classes across seven suites: authentication, catalog, product, checkout,
end to end, contact and integration.

```bash
cd automation
mvn test                       # the whole suite, as declared in testng.xml
mvn test -Dtest=CartTests      # one class
```

In PowerShell, quote the long form or it splits at the dot:
`mvn test "-Dsurefire.suiteXmlFiles=testng.xml"`

You need JDK 17 or newer, Maven 3.8+, and Chrome. Selenium 4 resolves the driver
itself, so there is no ChromeDriver to install.

| | |
|---|---|
| `src/test/java/Toolshop/Auth/` | login and registration, with the expected validation messages kept in `constants/` and the test data in `utils/TestDataBuilder` |
| `src/test/java/Toolshop/catalog/` | the filters on the product list |
| `src/test/java/Toolshop/product/` | product details and the quantity selector |
| `src/test/java/Toolshop/Checkout/` | cart, sign in step, billing address and payment, with the test data in `Data/` |
| `src/test/java/Toolshop/end/` | the end to end purchase journey |
| `src/test/java/Toolshop/contactForm/` | the contact form |
| `src/test/java/Toolshop/Integration/` | registration through to the profile page |
| `src/test/java/Toolshop/bugreport/` | the HTML bug report written after a run, and the TestNG listener that drives it |

The report listener is registered through
`src/test/resources/META-INF/services/org.testng.ITestNGListener` rather than in
`testng.xml`, so a run started from the IDE produces the report too.

Surefire is pointed at `testng.xml` in the POM on purpose. Its default name
patterns only match three of the twelve test classes, so without that line most of
the suite is skipped without saying so.

## [mobile-testing/](mobile-testing)

Testing of the Swag Labs Mobile App on an Android emulator, in four modules: login,
home page, product page, and cart and checkout. Four test case workbooks holding 159
cases, four bug reports, and four summary reports. The target application is not
Toolshop, which is why its numbers are reported separately above.

## [project-documents/](project-documents)

The project reported as a whole: the project documentation in Word and PDF, the
final presentation, and the one-page project infographic in PNG and PDF. Every figure
on the infographic is taken from the execution workbooks and the dashboard data, not
retyped.

---

## Known gaps

Stated here rather than left to be discovered:

1. **US-008 and US-009** were executed and produced 29 failures that were never
   written up as individual defect reports. They exist only as a Failed verdict in
   the workbooks. The failed cases were later run again against a later build and
   written up in
   [`manual-testing/us-008-us-009-re-execution-notes.md`](manual-testing/us-008-us-009-re-execution-notes.md),
   which also records 14 cases that a required field blocker on the shared demo
   account leaves unexecutable until a dedicated account exists.
2. **Mobile testing** covers the Swag Labs Mobile App, not Toolshop. Toolshop itself
   was not tested on a mobile device or emulator, and there is no mobile automation.
