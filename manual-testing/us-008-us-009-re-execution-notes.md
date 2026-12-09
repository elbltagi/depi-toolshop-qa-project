# US-008 and US-009 — re-execution of the failed cases

Run on 2026-12-07 against https://practicesoftwaretesting.com (v2.5, built 2026-11-26),
signed in as the seeded demo account `customer@practicesoftwaretesting.com` (Jane Doe).
The original execution was 2026-11-11, so the build is not the same one.

Reference order placed for the comparison cases:
- Placed at **2026-12-07 23:39:53** local time (UTC+2) -> invoice **INV-2026000011**
- Billing entered at checkout: street `QA Verify Street`, house number `12`,
  postal code `1010`, city `Vienna`, state `Wien`, country `Austria`
- Payment method chosen: `Cash on Delivery`
- Product: Combination Pliers x1, $14.15

---

## US-009 Order History and Invoice Details

| Case | Was | Now | Evidence |
|---|---|---|---|
| OHI46 Invoice date and time are correct | Failed | **Still fails** | Order placed 23:39:53 local; invoice shows `2026-12-07 21:39:53`. Exactly 2 hours earlier (UTC), and no timezone is labelled anywhere on the list or the details page. |
| OHI47 Invoice list shows the billing street | Failed | **Still fails** | `QA Verify Street` was entered at checkout; the list shows `Marvin-Krenn-Gasse`. Same root cause as OHI52. |
| OHI48 Details button opens the invoice | Failed | **Passes** | Details on INV-2026000010 and INV-2026000011 both opened the invoice page. |
| OHI51 Payment method is correct | Failed | **Passes** | Invoice shows `Cash on Delivery`, which is what was chosen. |
| OHI52 Billing address in the invoice is correct | Failed | **Still fails** | Entered street `QA Verify Street`, city `Vienna`, state `Wien`. Invoice holds street `Marvin-Krenn-Gasse`, city `Mittersill`, state `Vorarlberg`. Postal code and country were kept. The generated address is also internally inconsistent: 1010 is Vienna, Mittersill is in Salzburg, Vorarlberg is a third state. The checkout hint "Enter country, postal code and house number. We will fill in the rest automatically." overwrites what the user typed. |
| OHI53 Download PDF works | Failed | **Not re-executed** | Needs a file download, which was not approved for this run. |
| OHI54 Cannot open another user's invoice from the URL | Failed | **Not re-executed** | Needs a valid invoice id belonging to a second account. Guessing ids was not done. |
| OHI55 Fake invoice id shows a proper message | Failed | **Passes** | `/account/invoices/00000000000000000000000000` renders "This invoice doesn't exist." The API returns 404 and the page does not crash. |

### Finding raised outside the suite
The invoice details page renders **Credit Card Number and Cvv in plain text** for card
orders. On INV-2026000010 the Cvv field held `123` and the full card number was present
in a read-only input. A CVV must never be stored after authorisation. Severity: High.

---

## US-008 Customer Account Management

### The blocker that explains most of this module
The saved profile of the account has **Phone, Postal code and State empty**, but the
profile form marks all three as **required**. Every attempt to save returns the generic
banner "Please correct the highlighted fields before saving." and never reaches the
server. So a user cannot save any profile change at all until they fill three fields the
account was allowed to be created without. On top of that, invalid fields are only
turned red: **no per-field message is shown**, so nothing tells the user what is wrong.

| Case | Was | Now | Evidence |
|---|---|---|---|
| CAM09 Empty first name is rejected | Failed | **Passes** | Banner shown, profile not updated. |
| CAM11 First name of spaces only is rejected | Failed | **Still fails** | Five spaces leave the field valid (`ng-invalid` not set). Only the unrelated required fields stop the save. |
| CAM12 Invalid email is rejected | Failed | **Passes** | `not-an-email` marks the field invalid. No message explains why. |
| CAM13 Letters in phone are rejected | Failed | **Passes** | `abcdef` marks the field invalid. No message explains why. |
| CAM16 Changes are not saved without clicking Update | Failed | **Passes** | Typed a new first name, navigated away and back; `Jane` was restored. |
| CAM22 Empty current password is rejected | Failed | **Passes, wrong message** | Submitting the password form empty returns "Your current password does not matches with the password." It reports a mismatch rather than a missing value, and the sentence is ungrammatical ("does not matches"). |
| CAM31 New password without a special symbol is rejected | Failed | **Still fails** | `Abcdefg1` is not flagged, although the rules shown on the same page say "Have at least one special symbol (e.g., @, #, $, etc.)". The rules are displayed but not enforced in the browser. |
| CAM38 2FA section displays its elements | *Passed* | **Would now fail** | The whole section is replaced by "Access denied: If you want to configure TOTP, please create your own account." |
| CAM39, CAM40, CAM41 TOTP validation | Failed | **Cannot be executed** | There is no code field and no Verify TOTP button on this account, only the access-denied alert. |
| CAM10, CAM14, CAM15, CAM20, CAM21, CAM23, CAM24, CAM25, CAM27, CAM32, CAM33 | Failed | **Blocked** | Each needs either a profile save that completes or a real password change. The required-field blocker prevents the first; the second was not done because the account is shared with the team and the automation suite. |

---

## What is needed to finish

A dedicated account registered for this purpose would unblock the 14 cases above:
its profile would have Phone, Postal code and State filled, its password could be
changed freely, and its 2FA section would be available. Creating one needs approval.
OHI53 additionally needs approval to download a file.
