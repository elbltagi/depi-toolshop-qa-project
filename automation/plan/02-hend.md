# Automation Tasks — Hend

**Project:** Toolshop Test Automation
**Area:** Product details page, quantity selector, add to cart
**Stack:** Java 17 · Maven · Selenium 4 · TestNG · Page Object Model
**Environment:** `https://practicesoftwaretesting.com`
**Reviewer:** Youssef

---

## Setup

Open https://practicesoftwaretesting.com and confirm it loads. All locators use the `data-test` attributes already present on the site.

---

## Task 1 — Product page objects (priority)

**Deliverable:** `ProductDetailsPage` and `QuantitySelectorComponent`, built against the `BasePage` contract published by Youssef.

Keep the public API small and obvious: `addToCart()`, `setQuantity(int)`, `getName()`, `getPrice()`, `getCartBadgeCount()`.

**Merge this before writing your own tests.** Youssef's cart suite and Abdulrahman's end-to-end journey both import `addToCart()`. If you change a public method signature after merging, notify both of them before pushing.

**Acceptance criteria:** both classes compile, extend `BasePage`, and are merged to `main` ahead of the dependent suites. No locators outside the page object.

---

## Task 2 — `TS-PRD-01` Product information renders

Open a product details page and verify its content.

**Acceptance criteria:** name, price, description and image are all displayed. Tagged `smoke`.

---

## Task 3 — `TS-PRD-02` Product data matches the catalog card

Open a product from the catalog grid and compare the details page against the card it was opened from.

Use Abdulrahman's `ProductCardComponent` to read the card values rather than re-reading the grid yourself.

**Acceptance criteria:** name and price on the details page match the originating card exactly.

---

## Task 4 — `TS-PRD-03` Add to cart, single item

**Acceptance criteria:** the cart badge shows 1 after adding one item. Tagged `smoke`.

---

## Task 5 — `TS-PRD-04` Quantity increment

**Acceptance criteria:** the quantity field increases by one per click and the displayed value updates.

---

## Task 6 — `TS-PRD-05` Quantity decrement

**Acceptance criteria:** the quantity field decreases by one per click and the displayed value updates.

---

## Task 7 — `TS-PRD-06` Quantity floor

**Acceptance criteria:** the quantity cannot be reduced below 1 by any means — decrement button or direct entry.

---

## Task 8 — `TS-PRD-07` Add to cart with quantity greater than one

**Acceptance criteria:** the cart badge reflects the selected quantity, not 1.

---

## Task 9 — `TS-PRD-08` Repeat add of the same product

Add the same product to the cart twice.

**Acceptance criteria:** the quantity accumulates on a single cart line; no duplicate line is created.

---

## Task 10 — Suite README

Document what you automated, what you deliberately left manual, and why.

---

## Out of scope this round

Favorites · related products · specifications tab · cross-browser matrix (Firefox, Edge).

---

## Working rules

- `data-test` locators first. Absolute XPath is rejected in review.
- Explicit waits only — no `Thread.sleep`. The cart badge updates asynchronously: wait for the **value to change**, not for the element to exist.
- Every test builds its own state and passes alone, in any order.
- Test data comes from `TestDataBuilder` or a JSON fixture, never a literal in the test body.
- One pull request per group of related tests, each referencing its task ID.
- **Definition of done:** merged · scenario ID in the `@Test` description · passes headless in CI · 3 consecutive clean runs.
