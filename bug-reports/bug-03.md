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

**Actual result:** standard_user: add and remove work, and the badge matches the cart. problem_user: (Sauce Labs Bolt T-Shirt, Sauce Labs Fleece Jacket, Test.allTheThings() T-Shirt (Red)) cannot be added in Chrome or Edge, even in a private window. 

**Evidence:** bug-03-add-to-cart-fails.png
