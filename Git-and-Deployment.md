# Git, Releases, and GitHub Pages

This page documents the workflow used to update `bug-hunter`, publish versioned releases, and host the playable game on GitHub Pages.

## Updating the Repository from VS Code

1. Save your changes to `index.html` or `README.md` in VS Code (`Ctrl+S`).
2. Open the VS Code Terminal (`Ctrl+~`) and stage, commit, and push your changes:
   ```powershell
   git add index.html README.md
   git commit -m "Describe your update"
   git push