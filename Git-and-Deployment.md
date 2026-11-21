# Git, Releases, and GitHub Pages

This page documents how to commit changes to `nichebat/bug-hunter`, tag releases, publish GitHub Releases, and host the game on GitHub Pages.

## Committing Changes (Works Offline)

1. Save your changes in VS Code (`Ctrl+S`), including `index.html` and `storage.js`.
2. Stage and commit locally in the VS Code terminal (no internet connection required for `git commit` or `git tag`):
   ```powershell
   git add index.html storage.js
   git commit -m "v0.3: add 3 new PRs, HUD best score, and stats reset"
   git tag v0.3