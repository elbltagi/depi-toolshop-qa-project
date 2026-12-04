# Toolshop Automation — 4-Day Sprint Plan

**Project:** Toolshop · **Stack:** Java 17 · Maven · Selenium 4 · TestNG 7 · POM
**Duration:** 4 working days · **Team:** 6 · **Lead:** Youssef Elbeltagi
**Plan date:** 2026-11-21

> Supersedes `AUTOMATION-TASK-ASSIGNMENTS.md` for this round. That document stays as the backlog for round 2 — see §6.

---

## 1. What 4 days actually buys

**Target: ~48 automated scenarios + 1 E2E journey, Chrome only, green in CI.**

Not 165. Not cross-browser. Not full regression. The goal is a **working, trusted smoke-and-critical-path suite** that runs on every PR — something real to build on, not a half-finished framework with 140 red tests.

The binding constraint is not people, it is **day 1**. Nothing can be written until the framework exists, and five people idle while one person builds it would burn 25% of the sprint. §3 is built around removing that.

### Honest expectations

| | 5-week plan | 4-day sprint |
|---|---|---|
| Scenarios | ~165 | **~48** |
| E2E journeys | 5 | **1** |
| Browsers | Chrome, Firefox, Edge | **Chrome only** |
| CI | PR smoke + nightly regression | **PR smoke only** |
| Framework | Full, polished | **Minimal but correct** |
| Ramp support | Pairing, 2-stage review, checkpoints | **Pairing only — no time for the rest** |

---

## 2. Environment

**`baseUrl=https://practicesoftwaretesting.com`** in `config.properties`. No local setup — everyone points at the public site.

Nothing to install means nobody loses a morning to environment problems, which is the right trade on a 4-day sprint. The cost is that the database is shared with every other user of the site and is reset periodically, so three rules are not optional:

- **Every test creates the data it needs.** Never assume a product, account or order already exists, and never reference one by a fixed ID.
- **Unique emails on every run.** Registration and login fixtures must not collide with accounts left by anyone else.
- **Assert on what your own test created**, not on list counts or "the first row in the table".

Tests written that way pass against a shared instance. Tests that assume a clean database will fail intermittently and burn time nobody has.

If the suite starts hitting rate limits once six people run it in parallel, reduce thread count before doing anything else.

---

## 3. Day-by-day

### Day 1 — Framework + page objects (parallel, not serial)

The whole sprint hinges on this day. Youssef is on the critical path; nobody waits idle.

**Youssef — morning, hard deadline 13:00:**
- [ ] `pom.xml`, package structure, `ConfigReader`, `DriverFactory`, `BasePage`, `BaseTest`
- [ ] **Push the skeleton by 11:00** even if incomplete — `BasePage` with `click`, `type`, `getText`, `isDisplayed`, `waitFor` signatures. The team codes against that contract.
- [ ] Announce the contract in the channel the moment it lands.

**Youssef — afternoon:**
- [ ] `LoginPage` + `SessionHelper` (cookie/token login, UI fallback)
- [ ] ExtentReports listener + screenshot on failure
- [ ] `smoke.xml`, `regression.xml`
- [ ] **One fully commented reference test** — the template everyone copies

**Everyone else — all day: page objects only, no tests yet.**
- [ ] Open the local site, inventory your `data-test` locators (they are already there — verified)
- [ ] Write your page object classes against the 11:00 `BasePage` contract
- [ ] Pick your scenarios from §4 — do not redesign the list, it is already cut to the bone

**End of day 1:** framework merged, every page object compiles, nobody has written a test. That is correct.

### Day 2 — Happy paths

- [ ] Everyone: happy-path scenarios for their area, merged and green
- [ ] Youssef: review within 2 hours, not 24 — a blocked PR costs a quarter of someone's sprint
- [ ] **Pairing: Youssef + Mos3ad 09:30, Youssef + Mohammed 11:00**, 30 minutes each, on their first test
- [ ] End of day: GitHub Actions running `smoke.xml` on PRs

### Day 3 — Negative and data-driven

- [ ] Everyone: validation and negative scenarios, mostly `@DataProvider`
- [ ] Abdulrahman: the one E2E journey (browse → cart → login → checkout → confirmation)
- [ ] **16:00 scope checkpoint** — anything not started by now is cut to §6, not worked late

### Day 4 — Stabilise and ship

- [ ] **Code freeze 13:00.** No new scenarios after that, no exceptions
- [ ] Morning: fix flakes, 3 consecutive full-suite runs
- [ ] Afternoon: README, Extent report, suite inventory, 30-minute team demo
- [ ] Any test still flaky at 13:00 gets `@Test(enabled=false)` with a comment and a backlog line — a red suite nobody trusts is worse than a smaller green one

---

## 4. Per-person scope — fixed, not a starting point

> **Individual task files:** `tasks/00-youssef-lead.md` … `tasks/05-mohammed.md`. Each person works from their own file; this section is the summary.

### Youssef — Framework + Purchase (~7 scenarios)
Framework (day 1) · add to cart → cart contents · update quantity · remove item · **cart totals arithmetic** · checkout happy path (signed in) · payment happy path · order confirmation

*Cut: guest checkout, payment method matrix, billing prefill, cart persistence, and the E2E journey — he is already the critical path on day 1 and the review bottleneck on days 2–4.*

### Abdulrahman — Catalog + E2E (~9 + 1)
Search valid term · search partial match · search no results · sort name A→Z · sort name Z→A · sort price ascending · sort price descending · filter by category · filter by brand · **the E2E journey** (day 3)

Strongest after the lead, so he takes the hardest test in the suite — it crosses four areas and depends on everyone else's page objects. Also the fallback if Youssef's Purchase suite slips at the day-3 checkpoint.

*Cut: price slider, pagination, combined filter permutations, language, product card click-through.*
*Also: second reviewer for Mohammed.*

### Hend — Product details (~8)
Product info renders correctly · data matches the catalog card · quantity increment · quantity decrement · quantity floor at 1 · add to cart single · add to cart quantity > 1 · cart badge updates

*Cut: favorites entirely, related products, specifications, cross-browser matrix.*
*Note: her add-to-cart page object is what Youssef's cart suite and Abdo's E2E import — it must merge first.*

### Mostafa — Registration (~10)
Happy path registration · required-field matrix (data-driven) · email format validation (data-driven) · password rules (data-driven) · duplicate email rejected · password confirmation mismatch

Six methods, ~10 effective scenarios through `@DataProvider`. He also owns `ValidationMessages`.

*Cut: per-field validation for DOB, phone, postal code, address fields; input-safety set.*

### Mos3ad — Authentication (~6)
Login valid credentials · wrong password · unknown email · empty submit · logout clears session · protected page redirects when signed out

Narrow on purpose. Six solid green tests beat twelve shaky ones, and this is the area where a flaky test blocks everyone else's fixtures.

*Cut: account management entirely, Google sign-in, change password.*
*Pairing with Youssef day 2, 09:30.*

### Mohammed — Navigation + Contact (~6)
Nav links resolve (data-driven across the menu) · logo returns home · cart icon opens cart · contact form happy path · contact required fields · contact success message

Simplest locators on the site, no state setup, nothing depends on you.

*Cut: order history entirely, order details, footer links, language selector.*
*Pairing with Youssef day 2, 11:00.*

---

## 5. Rules for a 4-day sprint

- **The scenario list in §4 is fixed.** No additions. If you finish early, help someone who hasn't, or stabilise.
- **PRs reviewed within 2 hours** during working hours. Youssef protects this above his own coding.
- **One PR per area per day.** Not per scenario — the review overhead would eat the sprint.
- **`data-test` locators only.** They exist on this site; there is no reason to use anything else.
- **No `Thread.sleep`.** The flakiness it creates costs more than the four days you have.
- **Ask after 15 minutes stuck** (not 30 — the sprint is shorter).
- **Nothing in the suite is allowed to be red at the end of a day.** Disable and log rather than leave broken.

---

## 6. Explicitly deferred to round 2

Written down so it is a decision, not a gap: favorites · order history and details · account management · change password · price slider · pagination · combined filter permutations · payment method matrix · guest checkout · cart persistence across login · 4 of 5 E2E journeys · cross-browser matrix (Firefox, Edge) · nightly regression · input-safety set · full per-field registration validation · mobile (Appium) · API tests.

`AUTOMATION-TASK-ASSIGNMENTS.md` holds the full design for all of it.

---

## 7. What will go wrong, and the plan for it

| Risk | Why it matters here | Mitigation |
|---|---|---|
| **Framework late on day 1** | Five people idle; sprint drops to 3 days | 11:00 skeleton deadline; team writes page objects against the contract, not the implementation |
| **Shared public test data** | Intermittent failures unrelated to our code | Every test creates its own data, unique emails, no fixed IDs, no assertions on list counts |
| Rate limiting with 6 people running in parallel | Spurious failures late in the sprint | Reduce thread count; keep `smoke.xml` small |
| Ramping members stall | Two areas deliver nothing | Scoped to the simplest work on the site; scheduled pairing day 2; ask after 15 minutes |
| Review bottleneck on Youssef | He is also coding Purchase | 2-hour SLA, one PR per area per day, Abdulrahman and Mostafa do first-pass review |
| Flaky tests on day 4 | Suite nobody trusts | Freeze at 13:00, disable rather than debug, 3 clean runs required |
| Scope creep | Guarantees nothing finishes | §4 is fixed; §6 absorbs everything else |

---

## 8. Still undecided

1. Repo: standalone `toolshop-automation`, or a folder here? **Needs answering before day 1.**
2. Confirm nobody is blocked from reaching the public site from their network.
3. Are all 6 people full-time on this for the 4 days, or splitting with manual testing?
