# Automation Tasks — Mostafa

**Project:** Toolshop Test Automation
**Area:** Registration form + shared validation messages
**Stack:** Java 17 · Maven · Selenium 4 · TestNG · Page Object Model
**Environment:** `https://practicesoftwaretesting.com`
**Reviewer:** Youssef · **You review:** Mos3ad's pull requests

---

## Setup

Open https://practicesoftwaretesting.com and confirm it loads. Walk the registration form manually first and record the **exact** error text for each failure case — that text becomes `ValidationMessages`.

---

## Approach

This area is data-driven. Write **one parameterised method per concern**, not one method per input value. Six `@Test` methods backed by `@DataProvider` cover roughly ten effective scenarios.

---

## Task 1 — Registration page object

**Deliverable:** `RegistrationPage`, built against the `BasePage` contract published by Youssef.

**Acceptance criteria:** compiles, extends `BasePage`, exposes a small public API for filling and submitting the form. No locators outside the page object.

---

## Task 2 — `ValidationMessages` (shared component)

**Deliverable:** a constants class holding every expected validation error string on the site.

This is imported by Mos3ad and Mohammed as well as your own tests. It is the single source of expected error copy — no test anywhere hardcodes an error string. Notify both of them before changing it.

**Acceptance criteria:** covers all registration and contact-form error text; referenced by at least your own suite.

---

## Task 3 — Registration test data

**Deliverable:** `src/test/resources/testdata/registration.json` holding the invalid-input sets for Tasks 6 and 7, plus unique-email handling so repeated runs do not collide with an existing account.

Check whether `TestDataBuilder` already provides a unique-email generator before writing your own.

**Acceptance criteria:** the suite can run twice in a row without a duplicate-account failure.

---

## Task 4 — `TS-REG-01` Valid registration

Register a new account with valid data end to end.

**Acceptance criteria:** registration succeeds, and the new account can immediately log in. Tagged `smoke`. Uses the unique-email helper so it passes on every rerun.

---

## Task 5 — `TS-REG-02` Required-field matrix

One data-driven method: submit the form with each mandatory field missing in turn.

**Acceptance criteria:** each case shows the correct error from `ValidationMessages` and the form is not submitted.

---

## Task 6 — `TS-REG-03` Email format validation

Data-driven: missing `@`, missing domain, leading/trailing spaces, empty value.

**Acceptance criteria:** every invalid format is rejected with the correct message.

---

## Task 7 — `TS-REG-04` Password rules

Data-driven: too short, no number, no uppercase, empty.

**Acceptance criteria:** every non-conforming password is rejected with the correct message.

---

## Task 8 — `TS-REG-05` Duplicate email rejected

Attempt to register with an email that already exists.

**Acceptance criteria:** registration is refused with the correct message; no second account is created.

---

## Task 9 — `TS-REG-06` Password confirmation mismatch

**Acceptance criteria:** mismatched confirmation is rejected with the correct message.

---

## Task 10 — Suite README

Document what you automated, what you deliberately left manual, and why.

---

## Out of scope this round

Per-field validation for date of birth, phone, postal code, house number, street, city and state · the input-safety set (script-like and SQL-like strings).

---

## Working rules

- `data-test` locators first. Absolute XPath is rejected in review.
- Explicit waits only — no `Thread.sleep`.
- Every test builds its own state and passes alone, in any order.
- Test data comes from `TestDataBuilder` or a JSON fixture, never a literal in the test body.
- One pull request per group of related tests, each referencing its task ID.
- **Definition of done:** merged · scenario ID in the `@Test` description · passes headless in CI · 3 consecutive clean runs.

---

## Note

`TS-REG-01` should leave behind a usable account — Mos3ad's login tests and Abdulrahman's end-to-end journey both benefit from one. Use the unique-email helper so it works on every rerun.
