### BUG-03

**Title:** Add to cart does not work for some products for problem_user

- **User:** problem_user
- **Severity:** High
- **Environment:** Windows 11, Chrome and Edge (latest)
- **Linked test case:** TC-05

**Steps to reproduce:**
1. Log in as `problem_user` with an empty cart
2. Click **Add to cart** on each product, one by one

**Expected result:** Every product is added and its button changes to **Remove**.

**Actual result:** (list the products that stay on "Add to cart", and the badge number)

**Impact:** Users can't buy those products, so sales are lost.

**Evidence:** bug-03-add-to-cart-fails.png
