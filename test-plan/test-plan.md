# Test Plan: Swag Labs (saucedemo.com)

## 1. Project Overview
  SauceDemo is an e-commerce demo application used to practice software testing concepts such as login, shopping cart, sorting, and checkout.
---

## 2. Test Objectives
- Verify the Login feature.
- Verify Product Listing.
- Verify Cart functionality.
- Verify Checkout process.
- Verify Logout.
- Verify basic behavior across browsers and devices.
---
## 3. Scope
### In Scope
- Login
- Inventory (Products) page, including sorting
- Cart
- Checkout
- Logout
- Basic cross-browser check (main flows in a second browser)
- Basic response-time observation for performance_glitch_user

### Out of Scope
- Load and stress testing
- Security testing
- Automated testing (QA track)
---
## 4. Test Strategy
- Functional Testing
- UI Testing
- Positive Testing
- Negative Testing
- Exploratory Testing
- Edge Case Testing
- Cross-Browser Testing (basic)
---
## 5. Test Environment
- Windows 11
- Google Chrome (latest version) and Mozilla Firefox
- iPhone XS Max (iOS 18.7.12), Safari
- SauceDemo website: https://www.saucedemo.com
## 6. Test data
### User Accounts

Password for all accounts: `secret_sauce`

| Username | Purpose | Expected Behavior |
|---|---|---|
| standard_user | Baseline, normal flow | All features work |
| locked_out_user | Negative login test | Error message, no access |
| problem_user | Find UI and functional bugs | To be confirmed during exploration |
| performance_glitch_user | Check slow loading | To be confirmed during exploration |

### Invalid Login Data

- Valid username with wrong password
- Non-existent username
- Empty username
- Empty password
- Both fields empty
- Wrong capitalization (e.g. `Standard_User`)

### Checkout Data

**Valid:**
- First name: Trace
- Last name: Collins
- Postal code: 74464

**Invalid / edge cases:**
- One field left empty at a time
- Numbers in name fields
- Very long text
- Special characters
- Letters in the postal code

## 7. Test cases

### Test Case Summary

### Test Case Summary

| ID | Title | Area | Priority | Status |
|----|-------|------|----------|--------|
| TC-01 | Login with valid credentials | Login | High | Pass |
| TC-02 | Login with locked-out user | Login | High | Pass |
| TC-03 | Login with empty fields and wrong password | Login | Medium | Pass |
| TC-04 | Sort products by price and name | Products | Medium | Fail |
| TC-05 | Add and remove items from the cart | Cart | High | Fail |
| TC-06 | Complete checkout with valid details | Checkout | High | Pass |
| TC-07 | Checkout with missing information | Checkout | Medium | Fail |
| TC-08 | Page load time with performance_glitch_user | Performance | Low | Fail |
| TC-09 | Logout | Logout | Medium | Pass |
| TC-10 | Main flow on Firefox and iPhone Safari | Cross-browser | Medium | Pass |
| TC-11 | Checkout with an empty cart | Checkout | Medium | Fail |

---

### TC-01: Login with valid credentials

- **Area:** Login
- **Priority:** High
- **Test data:** standard_user / secret_sauce
- **Preconditions:** Browser open on https://www.saucedemo.com

**Steps:**
1. Enter `standard_user` in the Username field.
2. Enter `secret_sauce` in the Password field.
3. Click **Login**.

**Expected result:** The user lands on the Products page and 6 products are displayed.

**Actual result:** The product page opened and 6 products displayed 

**Status:** Pass

**Linked bug:** None

---

### TC-02: Login with locked-out user

- **Area:** Login
- **Priority:** High
- **Test data:** locked_out_user / secret_sauce
- **Preconditions:** Browser open on the login page

**Steps:**
1. Enter `locked_out_user` in the Username field.
2. Enter `secret_sauce` in the Password field.
3. Click **Login**.

**Expected result:** The user stays on the login page and an error message says the user has been locked out.

**Actual result:** The Login page stays open with a error "Epic sadface: Sorry, this user has been locked out." displaying.

**Status:** Pass

**Linked bug:** None

---

### TC-03: Login with empty fields and wrong password

- **Area:** Login
- **Priority:** Medium
- **Test data:** Empty fields; standard_user / wrongpassword
- **Preconditions:** Browser open on the login page

**Steps:**
1. Leave both fields empty and click **Login**. Note the message.
2. Enter `standard_user`, leave the password empty, and click **Login**. Note the message.
3. Enter `standard_user` and `wrongpassword`, then click **Login**. Note the message.

**Expected result:** The user is not logged in each time. A clear error message is shown for each case (username required, password required, and credentials do not match).

**Actual result:** The user not logged in and error "Epic sadface: Username and password do not match any user in this service" displaying.

**Status:** Pass

**Linked bug:** None

---

### TC-04: Sort products by price and name

- **Area:** Products
- **Priority:** Medium
- **Test data:** standard_user / secret_sauce, then problem_user / secret_sauce
- **Preconditions:** Logged in and on the Products page

**Steps:**
1. Open the sort dropdown and select **Name (Z to A)**. Check the order.
2. Select **Price (low to high)**. Check the order.
3. Select **Price (high to low)**. Check the order.
4. Repeat steps 1 to 3 as `problem_user`.

**Expected result:** The products reorder correctly each time, and every product keeps the correct name, image, and price.

**Actual result:** The product order does not change when selecting Name (Z to A), Price (low to high), or Price (high to low).

**Evidence:** bug-01-sort-no-effect.mp4, bug-01-sort-no-effect.png

**Status:** standard_user / secret_sauce (Pass), problem_user / secret_sauce(Fail)

**Linked bug:** BUG-01, BUG-02

---

### TC-05: Add and remove items from the cart

- **Area:** Cart
- **Priority:** High
- **Test data:** standard_user, then problem_user
- **Preconditions:** Logged in with an empty cart

**Steps:**
1. Click **Add to cart** on 3 different products.
2. Check the cart badge number.
3. Click **Remove** on one of the products from the Products page.
4. Open the cart and check which items are listed.
5. Repeat steps 1 to 4 as `problem_user`.

**Expected result:** The badge always matches the number of items added. The Remove button works, and the cart lists exactly the items you added.

**Actual result:** The standard_user: add and remove work, and the badge matches the cart. problem_user: (Sauce Labs Bolt T-Shirt, Sauce Labs Fleece Jacket, Test.allTheThings() T-Shirt (Red)) cannot be added in Chrome or Edge, even in a private window.



**Evidence:** bug-03-add-to-cart-fails.mp4

**Status:** Fail

**Linked bug:** BUG-03

---

### TC-06: Complete checkout with valid details

- **Area:** Checkout
- **Priority:** High
- **Test data:** standard_user; First name: Trace, Last name: Collins, Postal code: 74464
- **Preconditions:** Logged in with at least 1 item in the cart

**Steps:**
1. Open the cart and click **Checkout**.
2. Enter the first name, last name, and postal code.
3. Click **Continue**.
4. Check the item list, item total, tax, and total on the overview page.
5. Click **Finish**.

**Expected result:** The overview shows the right items and a correct total. After Finish, the confirmation page says the order is complete and the cart is empty.

**Actual result:** Checkout completed with valid details. The overview showed (items and totals, correct or not). After Finish, the confirmation page displayed "Thank you for your order!".

**Status:** Pass 

**Linked bug:** None 

---

### TC-07: Checkout with missing information

- **Area:** Checkout
- **Priority:** Medium
- **Test data:** problem_user, then standard_user
- **Preconditions:** Logged in with 1 item in the cart, on the checkout information page

**Steps:**
1. Leave all fields empty and click **Continue**. Note the message.
2. Enter only a first name and click **Continue**. Note the message.
3. Enter a first name and last name, leave the postal code empty, and click **Continue**. Note the message.
4. As `problem_user`, fill in all three fields (type the last name carefully) and check what each field shows.

**Expected result:** A clear error appears for each missing field, and the user cannot continue until all fields are filled. Each field keeps exactly what was typed.

**Actual result:** standard_user: error messages shown for missing fields and the form accepts input normally. problem_user: typing in Last Name writes into the First Name field and Last Name stays empty, so the form can't be completed. Same result in Chrome and Edge.

**Evidence:** bug-04-lastname-overwrites-firstname.mp4

**Status:** Fail

**Linked bug:** BUG-04

---

### TC-08: Page load time with performance_glitch_user

- **Area:** Performance
- **Priority:** Low
- **Test data:** performance_glitch_user / secret_sauce
- **Preconditions:** Browser open on the login page

**Steps:**
1. Log in as `performance_glitch_user` and note roughly how many seconds the login takes.
2. Compare it with `standard_user`.
3. Add an item to the cart and go through checkout, noting any slow steps.

**Expected result:** Login and each page load within a reasonable time (a few seconds), and the full flow still works even when it is slower.

**Actual result:** Measured with a phone stopwatch (approximate). standard_user: Products page loaded in about 2.15 seconds after clicking Login. performance_glitch_user: about 8.12 seconds, roughly 4 times slower. Other actions (add to cart, sorting, checkout, logout) showed no noticeable delay, and the full flow completed.



**Status:** Fail

**Linked bug:** BUG-05

### TC-09: Logout

- **Area:** Logout
- **Priority:** Medium
- **Test data:** standard_user / secret_sauce
- **Preconditions:** Logged in on the Products page

**Steps:**
1. Open the menu and click **Logout**.
2. Click the browser back button.
3. Try opening the inventory page URL directly.

**Expected result:** The user returns to the login page and cannot see the Products page without logging in again.

**Actual result:** After logging out as standard_user and pressing the browser Back button, the login page was shown with the message "Epic sadface: You can only access '/inventory.html' when you are logged in." The Products page was not visible. Opening the inventory URL directly while logged out showed the same message.

**Status:** Pass

**Linked bug:** None

---

### TC-10: Main flow on Firefox and iPhone Safari

- **Area:** Cross-browser
- **Priority:** Medium
- **Test data:** standard_user / secret_sauce
- **Preconditions:** Firefox on Windows 11, and Safari on iPhone XS Max

**Steps:**
1. Log in, add an item to the cart, and complete checkout in Firefox.
2. Repeat the same flow in Safari on the iPhone.
3. Compare layout and behavior with Chrome.

**Expected result:** The flow works the same and the layout is usable in both browsers.

**Actual result:** Logged in as standard_user, added an item to the cart, and completed checkout in Firefox (Windows 11) and in Safari on iPhone XS Max. The flow worked in both, and the layout and behavior matched Chrome. No differences found.

**Status:** Pass

**Linked bug:** None

### TC-11: Checkout with an empty cart

- **Area:** Checkout
- **Priority:** Medium
- **Test data:** standard_user / secret_sauce
- **Preconditions:** Logged in with an empty cart

**Steps:**
1. Click the cart icon.
2. Click **Checkout**.
3. Enter the checkout information and click **Continue**.

**Expected result:** The user can't proceed to checkout with an empty cart.

**Actual result:** **Actual result:** The checkout overview opens with no items and $0.00 totals. Clicking Finish shows the "Thank you for your order!" confirmation, so an empty order is accepted.

**Status:** Fail

**Linked bug:** BUG-06

## 8. Risk Assessment

### Risk Summary

| ID | Area | Risk | Likelihood | Impact | Priority |
|----|------|------|-----------|--------|----------|
| R-01 | Products (problem_user) | Wrong images, broken sorting, or wrong product details | High | Medium | High |
| R-02 | Cart (problem_user) | Add/Remove buttons not working, cart badge not matching the cart | High | High | High |
| R-03 | Checkout (problem_user) | Form fields not saving what the user types | High | High | High |
| R-04 | Checkout totals | Wrong item total, tax, or final total | Medium | High | High |
| R-05 | Login | Locked-out or invalid users getting wrong or unclear messages | Medium | High | High |
| R-06 | Performance (performance_glitch_user) | Slow login and page loads causing timeouts or repeated clicks | High | Medium | Medium |
| R-07 | Cross-browser / responsive | Layout or behavior differences on other browsers or screen sizes | Medium | Medium | Medium |
| R-08 | Session and navigation | Cart or login state lost on refresh, back button, or direct URL access | Medium | Medium | Medium |

### Risk Details

**R-01: Product display issues (problem_user)**
- **Why this matters:** `problem_user` is described as a user with intentional bugs, and the Products page is the first thing users see.
- **What I’ll look for:** Images, names, prices, and sorting for both `standard_user` and `problem_user`, side by side.

**R-02: Cart behavior**
- **Why this matters:** The cart combines several actions (add, remove, badge count, cart page) and each one can fall out of sync with the others.
- **What I’ll look for:** The badge number against the real cart contents after adding and removing items, on both the Products page and the product detail page.

**R-03: Checkout form input**
- **Why this matters:** Lost or changed input at checkout directly blocks a purchase.
- **What I’ll look for:** That each field keeps exactly what was typed, and that error messages appear for each missing field.

**R-04: Order totals**
- **Why this matters:** Wrong money values hurt user trust and can cause financial loss.
- **What I’ll look for:** Item total, tax, and final total against my own calculation for 1, 2, and 3 items.

**R-05: Login handling**
- **Why this matters:** Login is the entry point, and unclear errors confuse users or hide access problems.
- **What I’ll look for:** Error messages for locked-out, empty, and wrong credentials, plus direct access to the inventory page without logging in.

**R-06: Slow responses**
- **Why this matters:** Slow loading can lead users to click twice or abandon the flow.
- **What I’ll look for:** Login and page load times for `performance_glitch_user` against `standard_user`, and whether double clicks cause duplicate actions.

**R-07: Cross-browser and responsive layout**
- **Why this matters:** Behavior can change between browsers and screen sizes.
- **What I’ll look for:** The main flows in Firefox and on iPhone Safari, checking that layout and behavior match Chrome.

**R-08: Session and navigation**
- **Why this matters:** Users often refresh the page or use the back button during checkout.
- **What I’ll look for:** Whether the cart survives a refresh, what happens after logout and back, and what happens when I open a page URL directly.

### Areas Most Likely to Fail

1. Anything involving `problem_user`: Products, Cart, and Checkout.
2. Cart state and badge accuracy.
3. Checkout input and totals.

### Mitigation

- Test each high-risk area with both `standard_user` (baseline) and `problem_user` and compare the results.
- Record every failure in the bug report with steps, expected and actual results, and a screenshot.
- Re-test failed cases after reproducing them a second time, to confirm they are consistent.

  
