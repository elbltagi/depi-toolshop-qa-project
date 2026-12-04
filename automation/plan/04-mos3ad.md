# Automation Tasks — Mos3ad

**Project:** Toolshop Test Automation
**Area:** Authentication — login, logout, session
**Stack:** Java 17 · Maven · Selenium 4 · TestNG · Page Object Model
**Environment:** `https://practicesoftwaretesting.com`
**Reviewer:** Mostafa first pass, then Youssef

---

## Setup

Open https://practicesoftwaretesting.com and confirm it loads. Then:

- Log in and out manually a few times and record the exact error text for a wrong password and for an unknown email.
- Read the commented reference test Youssef provides in the repo — your tests follow the same structure.
- Book 30 minutes with Youssef to pair on your first test.

---

## What comes from the framework

`LoginPage`, `SessionHelper`, `BasePage`, `DriverFactory` and `TestDataBuilder` are provided. Use them — do not write your own login flow or driver handling. If something you need is missing, raise it with Youssef rather than building a local workaround.

`ValidationMessages` comes from Mostafa. Import it for all expected error text.

---

## Task 1 — Account page object

**Deliverable:** `AccountPage`, built against the `BasePage` contract. Keep it small — enough to confirm a user is signed in.

Also record the login form locators: email field, password field, submit button, error container, logout link.

**Acceptance criteria:** compiles, extends `BasePage`, no locators declared outside it.

---

## Task 2 — `TS-AUTH-01` Login with valid credentials

Start with this one. It is the closest match to the reference test.

**Acceptance criteria:** after logging in with a valid account, the account page is displayed and the user is signed in. Tagged `smoke`.

**Reference structure — every test you write follows this shape:**

```java
public class LoginTest extends BaseTest {

    @Test(groups = {"smoke", "identity"},
          description = "TS-AUTH-01 - valid credentials sign the user in")
    public void login_withValidCredentials_signsUserIn() {
        LoginPage loginPage = new LoginPage(driver);
        User user = TestDataBuilder.standardUser();

        AccountPage accountPage = loginPage
                .open()
                .loginAs(user.getEmail(), user.getPassword());

        assertThat(accountPage.isSignedIn())
                .as("user should be signed in after valid login")
                .isTrue();
    }
}
```

Three parts every time: **arrange** (page object and data), **act** (the behaviour under test), **assert** (one clear expectation with an `.as()` message).

---

## Task 3 — `TS-AUTH-02` Wrong password

**Acceptance criteria:** the correct error message from `ValidationMessages` is displayed and the user remains on the login page.

---

## Task 4 — `TS-AUTH-03` Unknown email

**Acceptance criteria:** the correct error message is displayed and the user remains on the login page.

Tasks 3 and 4 may be combined into a single `@DataProvider` method if you are comfortable with it. Two separate methods is equally acceptable.

---

## Task 5 — `TS-AUTH-04` Empty submit

Submit the login form with both fields empty.

**Acceptance criteria:** validation errors appear on both fields; no request is submitted.

---

## Task 6 — `TS-AUTH-05` Logout clears the session

**Acceptance criteria:** after logout the user is signed out, and the header reflects the signed-out state.

---

## Task 7 — `TS-AUTH-06` Protected page redirects when signed out

Navigate directly to `/account` without a session.

**Acceptance criteria:** the browser is redirected to the login page.

---

## Task 8 — Suite README

List your scenarios and note anything left manual.

---

## Out of scope this round

Account management · profile editing · change password · Google sign-in.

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
