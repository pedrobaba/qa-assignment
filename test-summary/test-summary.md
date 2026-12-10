# Test Summary: Swag Labs (saucedemo.com)

## Overview
Manual testing of the Swag Labs demo store covering login, product listing and sorting, cart, checkout, logout, performance, and a basic cross-browser check. I tested with standard_user, problem_user, locked_out_user, and performance_glitch_user.

## Environment
- Windows 11: Google Chrome, Microsoft Edge, Mozilla Firefox
- iPhone XS Max (iOS 18.7.12): Safari

## Results

| Total test cases | Passed | Failed |
|---|---|---|
| 11 | 6 | 5 |

Failed cases: TC-04, TC-05, TC-07, TC-08, TC-11

## Bugs Found

| ID | Title | Severity |
|----|-------|----------|
| BUG-01 | Sort dropdown has no effect (problem_user) | Medium |
| BUG-02 | All products show the same image (problem_user) | Medium |
| BUG-03 | Add to cart does not work for some products (problem_user) | High |
| BUG-04 | Last name input overwrites the First name field (problem_user) | High |
| BUG-05 | Checkout can be completed with an empty cart (standard_user) | Medium |
| BUG-06 | Slow login (performance_glitch_user) | Low |

Total: 6 bugs (2 High, 3 Medium, 1 Low).

## Observations
- Most defects came from problem_user, as predicted in the risk assessment. The cart and checkout form were the most serious.
- standard_user worked as expected, apart from the empty-cart checkout (BUG-05), which I found by exploring outside the planned test cases.
- Login, locked-out handling, and logout (including the back button) behaved correctly.
- The main flow behaved the same in Chrome, Edge, Firefox, and iPhone Safari.

## Not Covered / Next Steps
- Security, load, and stress testing (out of scope).
- Checkout edge cases such as numbers, special characters, and very long text in the form fields.
- Product detail pages and the Remove button for problem_user.