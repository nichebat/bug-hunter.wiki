# Gameplay and Controls

## Objective

In **Bug Hunter: Junior Dev Edition**, you play as a junior software developer responsible for catching critical defects in senior developers' pull requests before they merge into production. There is no speedrun timer in v0.1, allowing you to read every diff carefully and review code at your own pace.

## Controls

| Action | Desktop | Touch / Mobile |
| :--- | :--- | :--- |
| Move character | `W`, `A`, `S`, `D` or `Arrow Keys` | On-screen D-pad (bottom-left) |
| Open Pull Request | Walk near your glowing desk and press `Space`, `Enter`, or click the desk | Walk near desk and tap the desk |
| Grab Espresso Boost | Walk near the breakroom espresso machine and press `Space`, `Enter`, or click it | Walk near espresso machine and tap it |
| Catch a Bug | Click the exact line of code containing the defect inside the review modal | Tap the buggy line of code |
| Reveal a Clue | Click **Show Hint** in the pull request toolbar | Tap **Show Hint** |
| Toggle Sound Effects | Click **SFX: ON / OFF** in the top-right HUD | Tap **SFX: ON / OFF** |

## Office Landmarks

- **Your Workstation:** Located in the center of the office. When pull requests are waiting for review, the workstation pulses blue with a `PR READY!` indicator.
- **Breakroom Espresso Machine:** Located in the upper-right area of the office. Interacting with it grants a **15-second Espresso Boost** that increases your movement speed by 45% and turns your character gold while active.
- **Senior Dev Desks:** Office obstacles placed around the floor that you must navigate around.

## Scoring and Career Progression

- **Catching a Bug:** Awards `100` base points plus a streak bonus (`+25` extra points for each consecutive bug caught without a miss).
- **Wrong Line Selected:** Deducts `25` points (minimum score `0`) and resets your current streak to `0x`. You can immediately try another line or use **Show Hint**.
- **Career Ladder:** Your title in the top-left HUD updates automatically as you catch more bugs:
  - **0–2 Bugs Caught:** Intern
  - **3–5 Bugs Caught:** Mid Dev
  - **6–8 Bugs Caught:** Senior Dev
  - **9–10 Bugs Caught:** Staff Eng