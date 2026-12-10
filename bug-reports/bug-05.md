### BUG-05

**Title:** Slow login for performance_glitch_user

- **User:** performance_glitch_user
- **Severity:** Low
- **Environment:** Windows 11, Chrome (latest)
- **Linked test case:** TC-08

**Steps to reproduce:**
1. Open https://www.saucedemo.com
2. Log in as `performance_glitch_user` / `secret_sauce`
3. Time how long the Products page takes to load after clicking Login

**Expected result:** The Products page loads within a few seconds, similar to standard_user.

**Actual result:** The page takes about 8.12 seconds, against about 2.15 seconds for standard_user. Other pages load normally.

**Impact:** Users may think the app has frozen and click Login again or leave.
