# Gameplay and Controls

## Objective

In **Bug Hunter: Junior Dev Edition**, you play as a junior software developer reviewing Senior Dev pull requests (`PR #101` through `PR #115`) before they ship to production. Some pull requests contain bugs on a specific line, while others are clean and safe to merge. There is no speedrun timer, so you can read diffs and use hints at your own pace.

## Controls

| Action | Desktop | Touch / Mobile |
| :--- | :--- | :--- |
| Move character | `W`, `A`, `S`, `D` or `Arrow Keys` | On-screen D-pad (bottom-left) |
| Open Pull Request / Shift Report | Walk near your glowing desk and press `Space`, `Enter`, or click the desk | Walk near desk and tap the desk |
| Grab Espresso Boost | Walk near the breakroom espresso machine and press `Space`, `Enter`, or click it | Walk near espresso machine and tap it |
| Catch a Bug | Click the exact line of code containing the defect inside the review modal | Tap the buggy line of code |
| Approve a Clean PR | Click **APPROVE PR (NO BUGS)** in the modal footer when no line has a bug | Tap **APPROVE PR (NO BUGS)** |
| Reveal a Clue | Click **SHOW HINT** in the pull request toolbar | Tap **SHOW HINT** |
| Toggle Sound Effects | Click **SFX: ON / OFF** in the top-right HUD | Tap **SFX: ON / OFF** |

## Office Landmarks

- **Your Workstation:** Located in the center of the office. While pull requests remain in the queue, it pulses blue with `PR READY!`; once all 15 PRs are reviewed, it switches to `REPORT!`.
- **Breakroom Espresso Machine:** Located in the upper-right area of the office. Interacting with it grants a **15-second Espresso Boost** that increases movement speed by 45% and turns your character gold while active.
- **Senior Dev Desks:** Office obstacles placed around the floor that you must navigate around.

## Scoring, Severity, and Career Progression

- **Severity Tiers:** Each pull request shows its severity and base point value in the modal header:
  - `MINOR`: `100` base points
  - `MAJOR` or `CLEAN`: `150` base points
  - `PROD-OUTAGE`: `250` base points
- **Streaks and Penalties:** Solving a PR awards `basePoints + (streak - 1) * 25`. Clicking a wrong line on a buggy PR or clicking a line on a clean PR deducts `25` points (minimum `0`) and resets your streak to `0x`. Approving a buggy PR deducts `35` points (minimum `0`) and resets your streak to `0x`.
- **Career Ladder (15 PRs):** Your role in the top-left HUD updates as you complete pull requests:
  - **0–4 PRs Reviewed:** Intern
  - **5–9 PRs Reviewed:** Mid Dev
  - **10–13 PRs Reviewed:** Senior Dev
  - **14–15 PRs Reviewed:** Staff Eng
- **Shift Report & Local Best Score:** Completing all 15 PRs opens the **SHIFT REPORT** screen showing your final rank, total score, first-try accuracy, hints used, and **ALL-TIME BEST** score saved in `localStorage`. You can click **PLAY AGAIN (SHUFFLED)** for a randomized queue or **RESET STATS** to clear saved local stats.