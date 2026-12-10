### BUG-06

**Title:** Checkout can be completed with an empty cart

- **User:** standard_user
- **Severity:** Medium
- **Environment:** Windows 11, Chrome (latest)
- **Linked test case:** Found during exploratory testing (see TC-11)

**Steps to reproduce:**
1. Log in as `standard_user` / `secret_sauce`
2. Make sure the cart is empty (no badge on the cart icon)
3. Click the cart icon
4. Click **Checkout**
5. Fill in the checkout information and click **Continue**

**Expected result:** The user can't start checkout with an empty cart, and sees a message or a disabled Checkout button.

**Actual result:** The checkout overview opens with no items and shows Item total: $0, Tax: $0.00, Total: $0.00. (Add what happened after Finish, if you tested it.)

**Impact:** Users can place empty orders, which creates meaningless orders for the business and confuses customers.

**Evidence:** bug-06-empty-cart-checkout.mp4
