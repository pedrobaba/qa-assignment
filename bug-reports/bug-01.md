### BUG-01

**Title:** Sort dropdown has no effect for problem_user

- **User:** problem_user
- **Severity:** Medium
- **Environment:** Windows 11, Chrome (latest)
- **Linked test case:** TC-04

**Steps to reproduce:**
1. Go to https://www.saucedemo.com
2. Log in as `problem_user` / `secret_sauce`
3. Open the sort dropdown on the Products page
4. Select "Price (high to low)"

**Expected result:** Products are reordered from highest to lowest price.

**Actual result:** The product order does not change. The same happens with the other sort options.

**Impact:** Users can't sort the catalog, which makes it harder to find products.

**Evidence:** bug-01-sort-no-effect.mp4, bug-01-sort-no-effect.png
