### BUG-04

**Title:** Last name input overwrites the First name field for problem_user

- **User:** problem_user
- **Severity:** High
- **Environment:** Windows 11, Chrome and Edge (latest)
- **Linked test case:** TC-07

**Steps to reproduce:**
1. Log in as `problem_user` / `secret_sauce`
2. Add any product to the cart and open the cart
3. Click **Checkout**
4. Type a first name in the First Name field
5. Click the Last Name field and start typing

**Expected result:** The text appears in the Last Name field and the First Name keeps its value.

**Actual result:** Typing in Last Name changes the First Name field instead, and the Last Name field stays empty. The user can't enter a last name.

**Impact:** Users can't complete checkout, so every order from this account is blocked.

**Evidence:** bug-04-lastname-overwrites-firstname.mp4
