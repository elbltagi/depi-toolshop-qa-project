# Automation Tasks — Mohammed

**Project:** Toolshop Test Automation
**Area:** Header navigation + contact form
**Stack:** Java 17 · Maven · Selenium 4 · TestNG · Page Object Model
**Environment:** `https://practicesoftwaretesting.com`
**Reviewer:** Abdulrahman first pass, then Youssef

---

## Setup

Open https://practicesoftwaretesting.com and confirm it loads. Then:

- Click every item in the top navigation and record where each one lands.
- Submit the contact form once manually and record the success message and each required-field error.
- Read the commented reference test Youssef provides in the repo — your tests follow the same structure.
- Book 30 minutes with Youssef to pair on your first test.

---

## What comes from the framework

`BasePage`, `DriverFactory`, `BaseTest` and `TestDataBuilder` are provided. Use them — do not write your own driver handling. If something you need is missing, raise it with Youssef rather than building a local workaround.

`ValidationMessages` comes from Mostafa. Import it for all expected error text.

---

## Task 1 — Page objects

**Deliverable:** `HeaderComponent` and `ContactPage`, built against the `BasePage` contract.

Locators you will need, already present on the site:

- Navigation: `data-test="nav-home"`, `nav-categories`, `nav-contact`, `nav-sign-in`
- Contact form: subject select, message textarea, submit button, success alert

**Acceptance criteria:** both classes compile, extend `BasePage`, no locators declared outside them.

---

## Task 2 — `TS-NAV-01` Top navigation links resolve

Start with this one. It is the most straightforward test in the suite.

**Acceptance criteria:** each navigation item lands on its expected page. Written as a single data-driven method, not one method per link. Tagged `smoke`.

**Reference structure:**

```java
public class NavigationTest extends BaseTest {

    @DataProvider(name = "navLinks")
    public Object[][] navLinks() {
        return new Object[][]{
            {"nav-home",     "/"},
            {"nav-contact",  "/contact"},
            {"nav-sign-in",  "/auth/login"}
        };
    }

    @Test(dataProvider = "navLinks",
          groups = {"smoke", "navigation"},
          description = "TS-NAV-01 - top navigation links resolve")
    public void navLink_whenClicked_landsOnExpectedPage(String testId, String expectedPath) {
        HomePage home = new HomePage(driver).open();

        home.clickNavItem(testId);

        assertThat(driver.getCurrentUrl())
                .as("nav item '%s' should navigate to %s", testId, expectedPath)
                .endsWith(expectedPath);
    }
}
```

One method, three scenarios. Additional links are covered by adding rows to the `@DataProvider`.

---

## Task 3 — `TS-NAV-02` Logo returns to home

**Acceptance criteria:** clicking the logo from any page navigates to the home page.

---

## Task 4 — `TS-NAV-03` Cart icon opens the cart

**Acceptance criteria:** clicking the cart icon navigates to the cart page.

---

## Task 5 — `TS-CON-01` Contact form happy path

Complete and submit the contact form with valid data.

**Acceptance criteria:** the success message is displayed after submission.

---

## Task 6 — `TS-CON-02` Contact form required fields

Submit the form with required fields empty. Written as a data-driven method.

**Acceptance criteria:** each missing field produces the correct error from `ValidationMessages`; the form is not submitted.

---

## Task 7 — `TS-CON-03` Message length validation

Submit a message shorter than the minimum allowed length.

**Acceptance criteria:** the correct validation error is displayed and the form is not submitted.

---

## Task 8 — Suite README

List your scenarios and note anything left manual.

---

## Out of scope this round

Order history · order details · footer links · language selector.

---

## Working rules

- `data-test` locators only. These exist on every element you need. Absolute XPath is rejected in review.
- Explicit waits only — use `waitForVisible` from `BasePage`. **No `Thread.sleep`.** If a wait is not enough, ask rather than using sleep.
- Never hardcode an expected error string — import `ValidationMessages`.
- Every test builds its own state and passes alone, in any order.
- One pull request per group of related tests, each referencing its task ID.
- **A test that passes only on the second run is a failing test.** Report it rather than rerunning until it goes green.
- If you are stuck for 15 minutes, ask in the team channel.
- **Definition of done:** merged · scenario ID in the `@Test` description · passes headless in CI · 3 consecutive clean runs.
