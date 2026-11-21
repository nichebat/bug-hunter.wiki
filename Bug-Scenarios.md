# Bug Scenarios and Code Review Guide

Version `v0.3` includes 15 pull requests (`PR #101` through `PR #115`) spanning JavaScript, Python, SQL, React, CSS, and TypeScript. Thirteen scenarios contain a single buggy line, and two scenarios (`PR #104` and `PR #109`) are clean pull requests that should be approved without clicking a line.

## Pull Request Catalog

| PR ID | Language | Severity | Focus Area | Expected Action & Defect / Clean Pattern |
| :--- | :--- | :--- | :--- | :--- |
| PR #101 | JavaScript | MAJOR | Checkout math | Click buggy line: multiplying subtotal by a whole-number percentage instead of dividing by `100` |
| PR #102 | Python | MAJOR | List iteration | Click buggy line: removing items from a list while iterating forward over it |
| PR #103 | JavaScript | PROD-OUTAGE | Config safety | Click buggy line: leaving a hardcoded fallback test token string in config code |
| PR #104 | SQL | CLEAN | User lookup | Click **Approve PR**: parameterized `$1` lookup with `deleted_at IS NULL` and `LIMIT 1` |
| PR #105 | React | PROD-OUTAGE | Hook dependencies | Click buggy line: updating `searchCount` inside `useEffect` while listing it in dependencies |
| PR #106 | SQL | PROD-OUTAGE | Data safety | Click buggy line: running `DELETE FROM support_tickets;` without a `WHERE` clause |
| PR #107 | JavaScript | MINOR | Async control flow | Click buggy line: calling `delay()` inside a retry loop without `await` |
| PR #108 | Python | MINOR | Dictionary access | Click buggy line: using direct bracket lookup `flags[flag_name]` instead of `.get()` |
| PR #109 | JavaScript | CLEAN | Cart state update | Click **Approve PR**: sanitizes quantity and returns a new array/object via `.map()` |
| PR #110 | CSS | MINOR | Overlay interaction | Click buggy line: setting `pointer-events: none;` on a full-screen modal backdrop |
| PR #111 | JavaScript | MINOR | Input parsing | Click buggy line: calling `parseInt(raw)` without handling `NaN` on missing/invalid input |
| PR #112 | SQL | MAJOR | Aggregation queries | Click buggy line: selecting non-aggregated `customer_id` alongside `AVG()` without `GROUP BY` |
| PR #113 | TypeScript | MAJOR | Type assertions | Click buggy line: asserting `unknown` payload directly with `as` before checking null/fields |
| PR #114 | JavaScript | PROD-OUTAGE | DOM rendering | Click buggy line: assigning raw user text to `.innerHTML` instead of `.textContent` |
| PR #115 | CSS | MINOR | Sticky positioning | Click buggy line: using `overflow: hidden` on a container that clips `position: sticky` |

## Using Hints Effectively

If a diff is tricky or looks clean at first glance, click **SHOW HINT** in the code review toolbar to reveal a targeted clue before making your decision.