# Bug Hunter: Junior Dev Edition Wiki

Welcome to the documentation wiki for **Bug Hunter: Junior Dev Edition** (`nichebat/bug-hunter`).

## Live Play

Play the current release in your browser via GitHub Pages:
`https://nichebat.github.io/bug-hunter/`

## Wiki Pages

- [[Gameplay and Controls|Gameplay-and-Controls]] — Learn how to move around the office, grab espresso boosts, inspect pull requests, review clean vs. buggy diffs, and check the Shift Report in v0.3.
- [[Bug Scenarios and Code Review Guide|Bug-Scenarios]] — Review the languages, severity tiers, clean PRs, and common production bugs across all 15 pull requests (`PR #101` through `PR #115`).
- [[Architecture and Audio|Architecture]] — Explore how the canvas loop, code review modal, `storage.js` local persistence, and Web Audio sound effects work together.
- [[Git, Releases, and GitHub Pages|Git-and-Deployment]] — Reference steps for committing changes offline or online, tagging versions such as `v0.3`, creating releases, and publishing updates.

## Current Release (v0.3)

- Expanded the pull request queue to 15 scenarios across JavaScript, Python, SQL, React, CSS, and TypeScript, including clean PR approvals and severity badges (`CLEAN`, `MINOR`, `MAJOR`, `PROD-OUTAGE`).
- Added `storage.js` (`BugHunterStorage`) to save best score, best run streak, and completed shifts locally in `localStorage`.
- Added a live `BEST` counter in the top HUD, a Shift Report screen with shuffled replay, and a **RESET STATS** button.