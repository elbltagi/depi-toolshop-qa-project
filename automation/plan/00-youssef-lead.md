# Automation Tasks — Youssef Elbeltagi (Lead)

**Project:** Toolshop Test Automation
**Area:** Core framework, CI, cart and checkout, code review
**Stack:** Java 17 · Maven · Selenium 4 · TestNG · Page Object Model
**Environment:** `https://practicesoftwaretesting.com`

---

## Setup

- Decide the repository: standalone `toolshop-automation`, or a folder under this project
- Create the repository, push an empty `main`, add all members

---

## Task 1 — Project skeleton

**Deliverable:** `pom.xml` with Java 17, Selenium 4.27+, TestNG 7.10, ExtentReports 5.1, AssertJ 3.26, Jackson. Package structure: `core`, `pages`, `components`, `data`, `utils`, `listeners`.

**Acceptance criteria:** `mvn clean compile` succeeds on a fresh clone.

---

## Task 2 — Configuration

**Deliverable:** `ConfigReader` resolving `baseUrl`, `browser`, `headless` and `timeout` from `config.properties`, overridable with `-D` flags.

**Acceptance criteria:** the suite can be pointed at a different host without a code change.

---

## Task 3 — Driver management

**Deliverable:** `DriverFactory` and `DriverManager` using a `ThreadLocal<WebDriver>`. Chrome only this round; Selenium Manager resolves the driver binary.

**Acceptance criteria:** parallel execution does not leak a driver between threads; every session is closed after each test.

---

## Task 4 — `BasePage` contract (blocks the whole team)

**Deliverable:** `BasePage` exposing the shared interaction methods. **Publish this to the team as soon as it compiles** — five people write their page objects against it.

```java
protected void click(By locator);
protected void type(By locator, String text);
protected String getText(By locator);
protected boolean isDisplayed(By locator);
protected List<WebElement> findAll(By locator);
protected WebElement waitForVisible(By locator);
protected void navigateTo(String path);
```

**Acceptance criteria:** explicit waits only, no implicit waits anywhere in the framework, no `Thread.sleep`.

---

## Task 5 — `BaseTest`

**Deliverable:** driver lifecycle in `@BeforeMethod` / `@AfterMethod`, available to every test class.

**Acceptance criteria:** a test class extending `BaseTest` needs no setup code of its own.

---

## Task 6 — Login and session helper

**Deliverable:** `LoginPage` plus `SessionHelper` providing fast authentication via cookie or token injection, with UI login as a fallback.

Consumed by Mos3ad's auth suite, Abdulrahman's end-to-end journey and your own checkout tests.

**Acceptance criteria:** a signed-in state can be established in one call without walking the login UI.

---

## Task 7 — Test data layer

**Deliverable:** `User`, `Address` and `PaymentDetails` models, `TestDataBuilder` fluent builders, JSON fixtures under `src/test/resources/testdata/`, and a unique-email generator.

**Acceptance criteria:** no test contains a hardcoded data literal; the suite can run twice consecutively without duplicate-data failures.

---

## Task 8 — Reporting

**Deliverable:** `ExtentReportListener` writing to `target/reports/`, with a screenshot captured on every failure.

**Acceptance criteria:** a failed run produces a readable report containing the failing step and its screenshot.

---

## Task 9 — Suite definitions

**Deliverable:** `smoke.xml` (15 scenarios maximum, under 5 minutes) and `regression.xml`. Groups: `smoke`, `regression`, `critical`, plus one per area.

**Acceptance criteria:** both suites run from the command line with a single Maven command.

---

## Task 10 — Continuous integration

**Deliverable:** GitHub Actions workflow running compile and `smoke.xml` on every pull request, headless Chrome, report uploaded as an artifact.

**Acceptance criteria:** a pull request shows a pass or fail status before review.

---

## Task 11 — Reference test

**Deliverable:** one fully commented example test demonstrating the arrange/act/assert structure, and one demonstrating `@DataProvider`.

Used as the template by Mos3ad and Mohammed.

**Acceptance criteria:** both are in the repository and linked from the README before the team begins writing tests.

---

## Task 12 — Repository README

**Deliverable:** how to run the suite, how to add a scenario, naming conventions, pull request checklist, and the list of what is deliberately not automated.

---

## Task 13 — Cart and checkout page objects

**Deliverable:** `CartPage`, `CartItemComponent`, `CheckoutPage`, `BillingAddressStep`, `PaymentStep`, `OrderConfirmationPage`.

Depends on `addToCart()` from Hend's `ProductDetailsPage`.

---

## Task 14 — `TS-PUR-01` Add to cart shows correct contents

**Acceptance criteria:** the cart displays the correct item, unit price and quantity after adding a product.

---

## Task 15 — `TS-PUR-02` Update quantity in cart

**Acceptance criteria:** changing the quantity recalculates the line total correctly.

---

## Task 16 — `TS-PUR-03` Remove item from cart

**Acceptance criteria:** the removed item disappears and the cart total updates.

---

## Task 17 — `TS-PUR-04` Cart totals arithmetic

The highest-value assertion in the suite.

**Acceptance criteria:** the subtotal equals the sum of all line totals, with correct rounding. Assert the computed figure — verifying that a number is displayed is not sufficient.

---

## Task 18 — `TS-PUR-05` Checkout happy path

**Acceptance criteria:** a signed-in user progresses through every checkout step with cart contents carried through intact.

---

## Task 19 — `TS-PUR-06` Payment happy path

**Acceptance criteria:** payment with valid demo test data completes and the order confirmation page is reached.

---

## Task 20 — `TS-PUR-07` Confirmation total

**Acceptance criteria:** the confirmation page displays the correct order total.

---

## Ongoing responsibilities

- Review every pull request ahead of your own coding
- Pair 30 minutes with Mos3ad on his first test
- Pair 30 minutes with Mohammed on his first test
- Flaky-test triage
- Final: three consecutive clean full-suite runs, Extent report, suite inventory

---

## Out of scope this round

Guest checkout · payment method matrix · billing prefill · cart persistence across login · four of the five end-to-end journeys (the remaining one belongs to Abdulrahman).

---

## Working rules

- `data-test` locators first. Absolute XPath is rejected in review.
- Explicit waits only — no `Thread.sleep`.
- Every test builds its own state and passes alone, in any order.
- Anything still unstable at the end is disabled with a comment and a backlog entry rather than left failing.
- **Definition of done:** merged · scenario ID in the `@Test` description · passes headless in CI · 3 consecutive clean runs.
