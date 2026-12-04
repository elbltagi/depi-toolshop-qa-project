# Toolshop Automation — Task Distribution

Send each person their own file. Each is self-contained: environment setup, their tasks with acceptance criteria, what is out of scope, and the working rules.

| File | Member | Area | Tasks |
|---|---|---|---|
| `00-youssef-lead.md` | Youssef Elbeltagi | Framework, CI, cart and checkout | 20 |
| `01-abdulrahman.md` | Abdulrahman | Catalog + end-to-end journey | 12 |
| `02-hend.md` | Hend | Product details and add to cart | 10 |
| `03-mostafa.md` | Mostafa | Registration + shared validation | 10 |
| `04-mos3ad.md` | Mos3ad | Authentication | 8 |
| `05-mohammed.md` | Mohammed | Navigation and contact form | 8 |

---

## Shared facts in every file

- **Application under test:** Toolshop, `https://practicesoftwaretesting.com`
- **Stack:** Java 17 · Maven · Selenium 4 · TestNG · Page Object Model
- **Locators:** `data-test` attributes, already present throughout the site
- **Definition of done:** merged · scenario ID in the `@Test` description · passes headless in CI · 3 consecutive clean runs

## Cross-member dependencies

These are the only places one person's work blocks another. Call them out at kickoff.

| Deliverable | Owner | Needed by |
|---|---|---|
| `BasePage` contract | Youssef | Everyone — publish as soon as it compiles |
| `LoginPage` + `SessionHelper` | Youssef | Mos3ad, Abdulrahman, and the checkout suite |
| `ProductDetailsPage.addToCart()` | Hend | Youssef (cart), Abdulrahman (end-to-end) |
| `ValidationMessages` | Mostafa | Mos3ad, Mohammed |
| `ProductCardComponent` | Abdulrahman | Mostafa (`TS-PRD-02`) |

## Review pairings

| Author | First pass | Final |
|---|---|---|
| Abdulrahman, Hend, Mostafa | — | Youssef |
| Mos3ad | Mostafa | Youssef |
| Mohammed | Abdulrahman | Youssef |

---

Planning documents, not for distribution: `../AUTOMATION-4-DAY-SPRINT.md` (schedule, cut list, risks) and `../AUTOMATION-TASK-ASSIGNMENTS.md` (round-2 backlog).
