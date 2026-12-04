# What to confirm in the application

Everything below is written in the user stories. Open the application, do
what the line says, and tick the ones you see with your own eyes. Anything
that does not match is a mistake in the story, and it has to be corrected
there first.

Application: https://practicesoftwaretesting.com

---

## US-001 Home Page

*Home page. Search for something that does not exist, then look at the price slider.*

- [ ] message "There are no products found."
- [ ] limit from 1 to 100

## US-002 Product Details

*Any product page. Add to cart, add to favourites signed out and signed in, find an out of stock product.*

- [ ] message "Product added to shopping cart."
- [ ] message "Product added to your favorites list."
- [ ] message "Product already in your favorites list."
- [ ] message "Unauthorized, can not add product to your favorite list."
- [ ] message "Out of stock"
- [ ] limit from 1 to 99
- [ ] limit 1 and 99

## US-003 Favorites

*Favourites page, signed in and signed out.*

- [ ] message "Unauthorized, can not add product to your favorite list."
- [ ] message "Product already in your favorites list."

## US-004 Shopping Cart

*Cart with a product in it. Change the quantity, delete the row, then empty the cart.*

- [ ] message "Product quantity updated."
- [ ] message "Product deleted."
- [ ] message "The cart is empty. Nothing to display."
- [ ] limit from 1 to 99

## US-005 Checkout

*Checkout. Go through the address, payment and gift card steps.*

- [ ] limit 16 digits
- [ ] limit 3 digits
- [ ] limit 4 digits
- [ ] limit 16 characters

## US-006 Registration

*Registration page. Press Register with every field empty: most of the messages appear at once.*

- [ ] message "Your password must:"
- [ ] message "First name is required"
- [ ] message "Last name is required"
- [ ] message "Date of Birth is required"
- [ ] message "Please enter a valid date in YYYY-MM-DD format."
- [ ] message "Country is required"
- [ ] message "Postcode is required"
- [ ] message "House number is required"
- [ ] message "Street is required"
- [ ] message "City is required"
- [ ] message "State is required"
- [ ] message "Phone is required."
- [ ] message "Email is required"
- [ ] message "Password is required"
- [ ] message "Password must be minimal 6 characters long."
- [ ] message "Password can not include invalid characters."
- [ ] limit 8 characters
- [ ] limit 6 characters

## US-007 Authentication

*Login page. Press Login empty, then with a wrong password. Then open Forgot password.*

- [ ] message "E-mail is required."
- [ ] message "Password is required."
- [ ] message "Invalid email or password."
- [ ] message "Account locked, too many failed attempts. Please contact the administrator."
- [ ] message "A password reset link has been sent to your email address."

## US-008 Account Management

*Account / profile page, signed in. Save with the first name cleared, then open the password section.*

- [ ] message "Please correct the highlighted fields before saving."
- [ ] message "The first name field is required."
- [ ] message "Please enter a valid phone number (digits, spaces and ( ) + - only)."
- [ ] message "Your profile is successfully updated!"
- [ ] message "Unauthorized"
- [ ] message "Your password must:"
- [ ] message "Your current password does not matches with the password."
- [ ] message "The new password field must be at least 8 characters."
- [ ] limit 8 characters

## US-009 Order History

*Invoices page, signed in. Open one invoice, then put another customer's invoice id in the address.*

- [ ] message "Invoice not found"

## US-010 Contact

*Contact page. Press Send with every field empty, then attach a file that is not .txt.*

- [ ] message "Hello [First Name] [Last Name], please fill out this form to submit your message."
- [ ] message "First name is required"
- [ ] message "Last name is required"
- [ ] message "Email is required"
- [ ] message "Subject is required"
- [ ] message "Message must be at least 50 characters"
- [ ] message "Only files with the txt extension are allowed"
- [ ] message "files must be 0kb"
- [ ] message "Thanks for your message! We will contact you shortly."
- [ ] limit 50 characters
- [ ] limit 0 KB

---

63 things to confirm.
