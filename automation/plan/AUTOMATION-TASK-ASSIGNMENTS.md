# Toolshop — Test Automation: Task Assignments

**Project:** Toolshop (https://practicesoftwaretesting.com)
**Stack:** Java 17 · Maven · Selenium 4 · TestNG 7 · Page Object Model
**Plan date:** 2026-11-21
**Lead / owner:** Youssef Elbeltagi

---

## 1. Scope of this round

This is a **purpose-built automation suite**, not a port of the manual test cases.

The manual work in `02 Test Cases/` stays where it is and stays manual. We are **not** re-implementing those ~673 rows, not reading the Excel workbooks from code, and not tracking a row-by-row coverage mapping. The workbooks are a reference for understanding each feature's behaviour — nothing more.

What we build instead: a lean, stable regression suite designed around **automation value** — the flows that must never break, the validations that are cheap to data-drive, and the paths a human shouldn't have to re-walk every release. Roughly **160–180 automated scenarios** plus 5 end-to-end journeys, all newly designed by the owner of each area.

**In scope** — Web UI automation of the Toolshop storefront: catalog, product, cart, checkout, registration, auth, account, orders, contact, and the end-to-end purchase journeys.

**Out of scope (next round)** — Mobile automation (`08 Mobile Testing/`, Appium) and standalone API/service-level tests.

### What makes a scenario worth automating

Each owner designs their own set against these filters, in order:

1. **Revenue or access path** — if it breaks, users can't buy or can't get in. Always automate.
2. **Regression-prone** — touched often, or has broken before (check `04 Bug Reports/`).
3. **Cheap to data-drive** — field validation where one parameterised method covers 15 inputs.
4. **Deterministic** — stable locators, no timing roulette, no third-party dependency.

Deliberately **not** automated: pixel/layout checks, one-off exploratory paths, anything needing human judgement, third-party sign-in, and validations whose expected copy changes weekly. Say so explicitly in your suite's README rather than leaving a silent gap.

---

## 2. Team and workstream assignment

Assignments are weighted by Selenium/Java experience, not split evenly by scenario count. Two principles drive the layout:

- **Shared and blocking components sit with the most experienced hands.** Anything the rest of the team imports — driver, waits, session, page-object base classes, the login flow — is built once, by Youssef, in Sprint 0.
- **Members still ramping up own self-contained areas that nothing else depends on.** Their work can slip a week without stalling anyone, and their page objects are theirs alone.

| # | Owner | Area | Scenarios | Depends on |
|---|---|---|---|---|
| 0 | **Youssef Elbeltagi** | Sprint 0 framework + `LoginPage`/`SessionHelper`, **Cart + Checkout + Payment** | ~38 | — |
| 1 | **Abdulrahman** | Catalog — search, sort, price filter, category/brand, pagination, cards | ~33 | Framework |
| 2 | **Mostafa** | Product details + Favorites + cross-browser matrix | ~28 | Framework |
| 3 | **Hend** | Registration + shared `ValidationMessages` | ~30 | Framework |
| 4 | **Mos3ad** | Authentication tests + Account management | ~32 | Framework, `LoginPage` |
| 5 | **Mohammed** | Order history + Contact form + header/navigation | ~30 | Framework, `SessionHelper` |

**What moved and why**

- **Cart + checkout + payment → Youssef.** It is the highest-risk area in the product and the one place where a wrong assertion ships a real bug. It also carries the trickiest state setup. The lead takes it, and it doubles as the feature area you asked for.
- **`LoginPage` + `SessionHelper` → Youssef (Sprint 0).** Previously Mos3ad owned login while five other suites waited on it. A week-one dependency on any single member is a planning error regardless of who it is; now it ships with the framework and nobody is blocked.
- **Mos3ad → auth + account tests, consuming that login page object.** Real, meaningful scope — form validation, session behaviour, profile editing — but he builds no shared component and nothing downstream waits on him.
- **Mohammed → orders, contact, header/navigation.** Self-contained, mostly read-and-assert, with clean locators and no complex state. The right place to build Selenium confidence before touching payment logic.

---

## 3. Per-person task breakdown

### 0 — Youssef Elbeltagi (Lead) — Sprint 0, then Purchase

Sprint 0 is a hard gate: **no feature suite starts before the framework is merged to `main`.** Target: 5 working days.

**Sprint 0 — framework**

- [ ] `AUT-000` Maven project, versions pinned in `pom.xml` (Selenium 4.27+, TestNG 7.10, ExtentReports 5.1, AssertJ 3.26, Jackson). Java 17 toolchain. **No Apache POI — we don't read Excel.**
- [ ] `AUT-001` `DriverFactory` + `DriverManager` (ThreadLocal) for `chrome`, `firefox`, `edge`, headless flag. Selenium Manager handles drivers.
- [ ] `AUT-002` `ConfigReader` from `config.properties` + `-D` overrides: `baseUrl`, `browser`, `headless`, `timeout`, `env`.
- [ ] `AUT-003` `BasePage` (explicit waits only — **no `Thread.sleep`**, no implicit waits) and `BaseTest` (driver lifecycle).
- [ ] `AUT-004` Test data layer — POJOs (`User`, `Address`, `PaymentDetails`) + `TestDataBuilder`, backed by JSON fixtures in `src/test/resources/testdata/`.
- [ ] `AUT-005` Data hygiene — unique-email generator, per-environment user pool, cleanup policy for accounts and orders the suite creates.
- [ ] `AUT-006` **`LoginPage` + `SessionHelper`** — fast login (API token or cookie injection, UI login as fallback) that every other suite consumes. Ships in Sprint 0, not week 3.
- [ ] `AUT-007` ExtentReports listener: screenshot on failure, per-test logs, report to `target/reports/`.
- [ ] `AUT-008` TestNG suite XMLs: `smoke.xml` (≤ 15 scenarios, under 5 minutes), `regression.xml`, one per area, `e2e.xml`. Groups: `smoke`, `regression`, `critical`, `<area>`.
- [ ] `AUT-009` GitHub Actions: PR → compile + smoke (headless Chrome); nightly → full regression on Chrome + Firefox, report artifact.
- [ ] `AUT-010` Repo `README.md`: how to run, how to add a scenario, naming rules, PR checklist, the "what we don't automate" list.
- [ ] `AUT-011` **Two reference tests** — one simple assertion test, one data-driven test — fully commented, as the template Mohammed and Mos3ad copy from. This is the highest-leverage hour in Sprint 0.

**Weeks 2–4 — Purchase area (your feature scope)**

- [ ] `AUT-020` Page objects: `CartPage`, `CartItemComponent`, `CheckoutPage`, `BillingAddressStep`, `PaymentStep`, `OrderConfirmationPage`.
- [ ] `AUT-021` Cart contents — single and multiple items, line totals, details match the product page.
- [ ] `AUT-022` Quantity changes — increase, decrease, invalid value, totals recalculating.
- [ ] `AUT-023` Removal and empty state — remove one, remove the last item, empty-cart message.
- [ ] `AUT-024` Cart persistence — across reload, and across logging in with items already in the cart.
- [ ] `AUT-025` **Totals arithmetic** — subtotal, discount, tax/shipping, rounding. Assert the computed figure, not that a number exists. Single most valuable check in the suite.
- [ ] `AUT-026` Checkout progression — step order, back navigation without data loss, guest vs signed-in entry.
- [ ] `AUT-027` Billing address — required fields, prefill from account, edit and re-submit.
- [ ] `AUT-028` Payment — each method's happy path, required-field validation, invalid details rejected, confirmation assertions. **Demo-site test data only.**
- [ ] `AUT-029` **5 E2E journeys** (week 4, once feature page objects exist):
  - Guest browse → product → cart → register at checkout → pay → confirmation
  - Returning user → search → add 2 items → update quantity → checkout → order in history
  - Favorites → cart → checkout → confirmation
  - Add to cart logged out → log in → cart survives → checkout
  - Failed payment → correct details → successful retry

**Ongoing:** review every PR within 24h, own flaky-test triage, run the week-1 design sign-off, maintain the suite inventory in §6.

### 1 — Abdulrahman — Catalog

- [ ] `AUT-101` Page objects: `HomePage`, `ProductGridComponent`, `ProductCardComponent`, `FilterSidebarComponent`, `PaginationComponent`.
- [ ] `AUT-102` Search — valid term, partial match, no-results state, case-insensitivity, clear/reset. Assert the **result set**, not that the page reloaded.
- [ ] `AUT-103` Sorting — name A→Z / Z→A, price ascending / descending. Read the rendered list and assert it is genuinely ordered.
- [ ] `AUT-104` Price filter — boundaries at min and max, a mid-range band; assert every returned product falls inside the range.
- [ ] `AUT-105` Category + brand filters — single, multiple, combined with search, combined with sort, clear-all. Data-drive the combinations.
- [ ] `AUT-106` Product card — name, price and image render; click-through lands on the correct product.
- [ ] `AUT-107` Pagination — next/prev, last page, filter state surviving a page change.
- [ ] `AUT-108` Suite README: what you automated, what you left manual, why.
- [ ] Deliverable: 4 scenarios tagged `smoke`. Also act as second reviewer on Mohammed's PRs from week 2.

### 2 — Mostafa — Product details, favorites, cross-browser

- [ ] `AUT-201` Page objects: `ProductDetailsPage`, `QuantitySelectorComponent`, `RelatedProductsComponent`, `FavoritesPage`.
- [ ] `AUT-202` Product information — name, price, description, stock status, image; data matches the catalog card it was opened from.
- [ ] `AUT-203` Quantity selector — increment, decrement, floor at 1, manual entry, invalid input rejected.
- [ ] `AUT-204` **Add to cart** — single item, quantity > 1, repeat add, cart badge count, confirmation feedback. Youssef's cart suite consumes this; keep the API stable and tell him before changing it.
- [ ] `AUT-205` Related products + specifications — render and navigate correctly.
- [ ] `AUT-206` Favorites — add, remove, duplicate add, behaviour while logged out, persistence across a new session.
- [ ] `AUT-207` **Cross-browser matrix** — parameterise `regression.xml` for Chrome / Firefox / Edge; report which failures are engine-specific and which are our own flakiness.
- [ ] `AUT-208` Suite README.
- [ ] Also act as second reviewer on Mos3ad's PRs from week 2.

### 3 — Hend — Registration and shared validation

Smallest code volume, highest leverage. **One parameterised method per field**, not one method per input.

- [ ] `AUT-301` Page objects: `RegistrationPage`, `RegistrationFormComponent`, and `ValidationMessages` — the single source of expected error copy **for the whole team**, so coordinate with Mos3ad before changing it.
- [ ] `AUT-302` Happy path — valid registration completes and the account can immediately log in.
- [ ] `AUT-303` Required-field matrix — submit empty, and each mandatory field missing in turn. One data-driven method.
- [ ] `AUT-304` Field-level validation from JSON fixtures: email format, password rules, date of birth, phone, postal code, name/address text fields. Min/max length, whitespace-only, wrong-type input.
- [ ] `AUT-305` Cross-field rules — password confirmation mismatch, duplicate email rejected.
- [ ] `AUT-306` Input-safety set — script-like and SQL-like strings asserting input is **rejected or escaped** and the page still behaves. Input handling, not a security assessment.
- [ ] `AUT-307` Suite README.

### 4 — Mos3ad — Authentication + Account management

You **consume** `LoginPage` and `SessionHelper` from the framework — do not build your own login flow or driver handling. If something you need is missing from the framework, raise it with Youssef rather than working around it locally.

- [ ] `AUT-401` Page objects: `AccountPage`, `ProfileComponent`. (`LoginPage` comes from Sprint 0.)
- [ ] `AUT-402` Login — valid credentials, wrong password, unknown email, malformed email, empty submit, and the error copy for each. **Start here**, in week 2, as your ramp task — it is the closest match to Youssef's reference test.
- [ ] `AUT-403` Logout and session — logout clears the session, protected pages redirect when signed out, back button after logout does not restore a signed-in view.
- [ ] `AUT-404` Third-party sign-in — assert the Google button and its link target render. **Do not automate a real Google sign-in.**
- [ ] `AUT-405` Account profile — view, edit and save each editable field, cancel discards changes.
- [ ] `AUT-406` Account validation — bad input on each editable field, reusing Hend's `ValidationMessages`.
- [ ] `AUT-407` Change password — happy path, wrong current password, weak new password, and session behaviour afterwards.
- [ ] `AUT-408` Suite README.
- [ ] Reviewer: Mostafa first pass, Youssef final. Keep PRs to one task ID each.

### 5 — Mohammed — Order history, Contact, Header/navigation

Self-contained, no shared components, nothing downstream depends on it. Build confidence here before taking on state-heavy areas next round.

- [ ] `AUT-501` Page objects: `OrderHistoryPage`, `OrderDetailsPage`, `ContactPage`, `HeaderComponent`, `FooterComponent`.
- [ ] `AUT-502` Header and navigation — every nav link lands on the right page, logo returns home, cart icon opens the cart, language selector switches. **Start here**, in week 2 — simple locators, simple assertions, the fastest way into the framework.
- [ ] `AUT-503` Order history list — empty state for a new account; after a purchase the order appears with correct date, total and status.
- [ ] `AUT-504` Order details — opening an order shows the right items, quantities and total; navigation back to the list works.
- [ ] `AUT-505` Contact form happy path — complete and submit, success confirmation shown.
- [ ] `AUT-506` Contact form validation — required fields, subject selection, message length limits. Data-driven, reusing Hend's `ValidationMessages`.
- [ ] `AUT-507` Footer links — targets resolve, no broken navigation.
- [ ] `AUT-508` Suite README.
- [ ] Reviewer: Abdulrahman first pass, Youssef final. Keep PRs to one task ID each.

---

## 4. Sequencing

| Week | Youssef | Abdulrahman | Mostafa | Hend | Mos3ad | Mohammed |
|---|---|---|---|---|---|---|
| **W1 — Sprint 0** | `AUT-000`…`AUT-011` incl. login + reference tests | Design + locator inventory | Design + locators | Design + JSON fixtures | Walk the framework, design auth scenarios | Walk the framework, design nav/orders scenarios |
| **W2** | `AUT-020`…`AUT-022` | `AUT-102`, `AUT-103` | `AUT-201`…`AUT-204` | `AUT-301`…`AUT-303` | `AUT-402` (ramp task) | `AUT-502` (ramp task) |
| **W3** | `AUT-023`…`AUT-025` | `AUT-104`, `AUT-105` | `AUT-205`, `AUT-206` | `AUT-304`, `AUT-305` | `AUT-403`, `AUT-405` | `AUT-503`, `AUT-504` |
| **W4** | `AUT-026`…`AUT-028` | `AUT-106`…`AUT-108` | `AUT-207`, `AUT-208` | `AUT-306`, `AUT-307` | `AUT-406`, `AUT-407` | `AUT-505`…`AUT-507` |
| **W5** | `AUT-029` E2E + regression report | Stabilise, review | Cross-browser report | Stabilise | Stabilise, `AUT-408` | Stabilise, `AUT-508` |

Week 1 for everyone except Youssef is **design, not code** — scenario list against the four filters in §1, plus a locator inventory. Youssef signs each list off before week 2.

For Mos3ad and Mohammed, week 1 is also framework orientation: clone the repo once Sprint 0 merges, run the smoke suite locally, read the two reference tests line by line, and come to the week-2 kickoff with questions.

---

## 5. Ramp plan for Mos3ad and Mohammed

Not a probation — a deliberate scaffold so two people new to this stack ship real work instead of getting stuck quietly.

- **A worked example beats documentation.** Youssef's two reference tests (`AUT-011`) are the template. Copy the structure, don't invent one.
- **The ramp task comes first.** `AUT-402` and `AUT-502` are deliberately the simplest scenarios in each area. One complete, merged, green test teaches more than three half-finished ones.
- **Small PRs.** One task ID per PR. A 400-line first PR gets reviewed badly and helps nobody.
- **Two-stage review.** A peer first (Abdulrahman for Mohammed, Mostafa for Mos3ad), then Youssef. The peer catches mechanics, the lead catches design.
- **Pair for the first test.** 45 minutes with the reviewer on the very first scenario, screen shared. Cheapest investment on this plan.
- **Ask after 30 minutes stuck.** Being blocked silently for a day is the only real failure mode here. Post in the team channel; no one has to solve it alone.
- **Clear line around shared code.** They build page objects for their own areas only. Driver, waits, session, config, `ValidationMessages` — consume, never fork. Something missing gets raised, not worked around.
- **Checkpoint at end of week 3.** If either area is behind, the fix is scope — drop `AUT-407` or `AUT-507` — not overtime. Say so early.

---

## 6. Conventions — non-negotiable

**Repo layout**

```
toolshop-automation/
  pom.xml
  testng/            smoke.xml, regression.xml, catalog.xml, ... e2e.xml
  src/main/java/com/toolshop/
    core/            DriverFactory, DriverManager, ConfigReader, BasePage
    pages/           one package per area
    components/      HeaderComponent, ProductCardComponent, ...
    data/            TestDataBuilder, models/, ValidationMessages
    utils/           WaitUtils, ScreenshotUtils, SessionHelper
    listeners/       ExtentReportListener, RetryAnalyzer
  src/test/java/com/toolshop/tests/{catalog,product,registration,purchase,identity,orders}/
  src/test/resources/   config.properties, testdata/*.json
```

- **Scenario IDs are ours.** `TS-CAT-SRCH-01`, `TS-PUR-PAY-03` — defined in the automation repo, with no reference to the manual workbooks. Put the ID in the `@Test` description.
- **Test naming:** `search_withValidTerm_returnsMatchingProducts`.
- **Branches:** `feature/catalog-search`, one PR per task ID. No direct commits to `main`.
- **Commits:** `catalog: add search scenarios (AUT-102)`.
- **Locators:** `data-test` attributes first, then `id`, then CSS. **Absolute XPath is rejected in review.**
- **Waits:** `WebDriverWait` / `ExpectedConditions` only. A `Thread.sleep` in a PR is an automatic request-for-changes.
- **Assertions:** AssertJ; soft assertions where one scenario has several checks. One logical scenario per `@Test`.
- **Independence:** every test builds its own state and passes alone, in any order, in parallel. No `dependsOnMethods` across areas.
- **Test data** comes from `TestDataBuilder` or a JSON fixture — never a literal in a test body.
- **No credentials in the repo** beyond public demo-site accounts. Anything else goes in CI secrets.

**Definition of done per task:** merged · scenario IDs assigned · passes locally and in CI headless · 3 consecutive green runs · suite README updated.

---

## 7. Suite inventory

Owners keep their row current; Youssef reviews weekly.

| Area | Owner | Target | Automated | `smoke` | Left manual | Status |
|---|---|---|---|---|---|---|
| Purchase (cart/checkout) | Youssef | ~38 | 0 | 0 | — | Not started |
| Catalog | Abdulrahman | ~33 | 0 | 0 | — | Not started |
| Product + favorites | Mostafa | ~28 | 0 | 0 | — | Not started |
| Registration | Hend | ~30 | 0 | 0 | — | Not started |
| Auth + account | Mos3ad | ~32 | 0 | 0 | — | Not started |
| Orders + contact + nav | Mohammed | ~30 | 0 | 0 | — | Not started |
| E2E journeys | Youssef | 5 | 0 | 0 | — | Not started |

---

## 8. Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Sprint 0 slips | Whole team blocked | Week 1 is design for everyone, so a 2–3 day slip costs nothing |
| Lead overloaded — framework **and** the highest-risk area | Purchase suite rushed, reviews delayed | Purchase starts week 2, after Sprint 0 ships; E2E journeys deliberately sit in week 5 with nothing after them |
| Ramping members stall silently | Two areas deliver nothing in week 5 | Ramp task first, pairing on test one, peer + lead review, week-3 checkpoint that cuts scope rather than adding hours |
| Scenario design drifts into retyping the manual cases | We rebuild 673 cases by accident | Youssef signs off every scenario list before week 2; the four filters in §1 are the test |
| Demo site resets or changes data | Failures unrelated to our code | Tests create their own data; never depend on pre-existing products or orders by ID |
| Flaky waits | Team stops trusting the suite | `RetryAnalyzer` at 1 retry **for reporting only**; anything needing a retry to pass is a bug ticket |
| Google sign-in | Unautomatable third party | Out of scope — button and link verification only |

---

## 9. Open questions

1. Repository: a new standalone repo for `toolshop-automation`, or a folder under this project?
2. Mobile (Appium) and API tests — this round or next?
3. CI host: GitHub Actions, or something already in use internally?
4. Is there a non-production Toolshop instance, or do we run against the public demo site?
