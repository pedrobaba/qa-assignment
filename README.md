# Swag Labs QA Assignment

Manual QA testing of the Swag Labs demo store (https://www.saucedemo.com).

**Candidate:** Sogo Oluwafemi Omolanbe
**Track:** QA (manual testing, so no automation scripts are included)

## Videos

- **Video 1: Test plan walkthrough:** (Loom link)
- **Video 2: Manual bug demo:** (Loom link)

## Repository Contents

| Folder | What's inside |
|--------|---------------|
| [test-plan](test-plan/test-plan.md) | Scope, test strategy, environment, test data, 11 test cases, and risk assessment |
| [bug-reports](bug-reports/bug-report.md) | 6 documented bugs with steps, expected and actual results, severity, and impact |
| [bug Evidence](bug%20Evidence) | Screenshots and screen recordings for the bugs |
| [test-summary](test-summary/test-summary.md) | Short summary of results and findings |

## Test Environment

- Windows 11: Google Chrome, Microsoft Edge, Mozilla Firefox
- iPhone XS Max (iOS 18.7.12): Safari
- Test accounts: standard_user, locked_out_user, problem_user, performance_glitch_user

## Results at a Glance

- 11 test cases run: 6 passed, 5 failed
- 6 bugs found: 2 High, 3 Medium, 1 Low
- Most defects came from `problem_user` (sorting, images, add to cart, checkout form)
- One bug (checkout with an empty cart) was found through exploratory testing outside the planned cases

## How to Review

1. Start with the test plan to see what I tested and why.
2. Open the bug report. Each bug lists its evidence file in the `bug Evidence` folder.
3. Check the test summary for the overall picture.
4. Watch the two videos for the walkthrough and the live bug demo.#