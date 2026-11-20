# Bug Scenarios and Code Review Guide

Version `v0.1` includes 10 realistic pull requests spanning JavaScript, Python, React, SQL, and CSS. Each scenario focuses on a common real-world engineering mistake that often slips through fast code reviews.

## Pull Request Catalog

| PR ID | Language | Focus Area | Core Defect Pattern |
| :--- | :--- | :--- | :--- |
| PR #101 | JavaScript | Checkout math | Multiplying by a whole-number percentage (`20`) instead of dividing by `100` |
| PR #102 | Python | List iteration | Removing items from a list while iterating forward over it, skipping elements |
| PR #103 | JavaScript | Configuration security | Leaving a hardcoded fallback token string in client configuration code |
| PR #104 | React | Hook dependencies | Including a state variable in `useEffect` dependencies while updating that same state inside the effect |
| PR #105 | SQL | Data safety | Running `DELETE FROM support_tickets;` without a `WHERE` clause |
| PR #106 | JavaScript | Async control flow | Calling an async `delay()` helper inside a retry loop without `await` |
| PR #107 | Python | Dictionary access | Using direct bracket indexing (`flags[flag_name]`) instead of safe `.get()` lookup |
| PR #108 | CSS | Overlay interaction | Applying `pointer-events: none;` to a full-screen modal backdrop |
| PR #109 | JavaScript | Input parsing | Passing missing or non-numeric query values to `parseInt()` without handling `NaN` |
| PR #110 | SQL | Aggregation queries | Selecting a non-aggregated column alongside `AVG()` without a `GROUP BY` clause |

## Using Hints Effectively

If a pull request looks valid at first glance, click **Show Hint** in the top-right corner of the code review toolbar. The hint banner highlights the specific concept, API, or edge case to inspect without giving away the exact line number.