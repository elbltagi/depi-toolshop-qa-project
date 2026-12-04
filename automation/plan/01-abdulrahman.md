# Automation Tasks — Abdulrahman

**Project:** Toolshop Test Automation
**Area:** Catalog (search, sort, filter) + End-to-End journey
**Stack:** Java 17 · Maven · Selenium 4 · TestNG · Page Object Model
**Environment:** `https://practicesoftwaretesting.com`
**Reviewer:** Youssef · **You review:** Mohammed's pull requests

---

## Setup

Open https://practicesoftwaretesting.com and confirm it loads. All locators use the `data-test` attributes already present on the site.

---

## Task 1 — Catalog page objects

**Deliverable:** `HomePage`, `ProductGridComponent`, `ProductCardComponent`, `FilterSidebarComponent`

Build against the `BasePage` contract published by Youssef. `ProductGridComponent` must expose the rendered product list as `List<Product>` carrying name and price — the sort assertions depend on reading real rendered values, not on the dropdown state.

**Acceptance criteria:** all four classes compile, extend `BasePage`, and expose a small public API. No locators declared outside a page object.

---

## Task 2 — `TS-CAT-01` Search with a valid term

Search for a known product term and verify the result set.

**Acceptance criteria:** every returned product name contains the search term. Tagged `smoke`.

---

## Task 3 — `TS-CAT-02` Search with a partial term

Search using a partial word and verify matching products are returned.

**Acceptance criteria:** results are non-empty and every result matches the partial term.

---

## Task 4 — `TS-CAT-03` Search with no results

Search for a term that matches nothing.

**Acceptance criteria:** the empty-state message is displayed and the product grid is empty.

---

## Task 5 — `TS-CAT-04` Sort by name, A→Z

Apply the A→Z sort and read the rendered product list.

**Acceptance criteria:** the list of names returned by the page is in ascending alphabetical order. Assert the actual order, not that the dropdown value changed. Tagged `smoke`.

---

## Task 6 — `TS-CAT-05` Sort by name, Z→A

**Acceptance criteria:** the rendered names are in descending alphabetical order.

---

## Task 7 — `TS-CAT-06` Sort by price, ascending

**Acceptance criteria:** prices parsed to `BigDecimal` are in ascending numeric order. String comparison is not acceptable — `"10"`, `"9"`, `"100"` sorts incorrectly as text.

---

## Task 8 — `TS-CAT-07` Sort by price, descending

**Acceptance criteria:** prices parsed to `BigDecimal` are in descending numeric order.

---

## Task 9 — `TS-CAT-08` Filter by category

Apply a single category filter.

**Acceptance criteria:** every product in the filtered result belongs to the selected category.

---

## Task 10 — `TS-CAT-09` Filter by brand

**Acceptance criteria:** every product in the filtered result belongs to the selected brand.

---

## Task 11 — `TS-E2E-01` End-to-end purchase journey

The full journey in one test: search for a product → open its details page → add to cart → log in → checkout → pay → order confirmation.

Build this from the page objects owned by other members — `ProductDetailsPage` (Hend), `CartPage` and `CheckoutPage` (Youssef), `LoginPage` (framework). If one is not yet merged, raise it rather than writing a duplicate.

**Acceptance criteria:** the confirmation page is reached and displays the correct order total. The test creates its own data and passes when run in isolation.

---

## Task 12 — Suite README

Document what you automated, what you deliberately left manual, and why.

---

## Out of scope this round

Price slider · pagination · combined filter permutations · language selector · product card click-through · header and footer.

---

## Working rules

- `data-test` locators first. Absolute XPath is rejected in review.
- Explicit waits only — no `Thread.sleep`.
- Every test builds its own state and passes alone, in any order.
- Test data comes from `TestDataBuilder` or a JSON fixture, never a literal in the test body.
- One pull request per group of related tests, each referencing its task ID.
- **Definition of done:** merged · scenario ID in the `@Test` description · passes headless in CI · 3 consecutive clean runs.
