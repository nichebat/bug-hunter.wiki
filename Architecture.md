# Architecture and Audio

**Bug Hunter: Junior Dev Edition** runs directly in the browser with no external build tools or bundlers, pairing `index.html` with a local persistence helper in `storage.js`.

## File Structure

```text
bug-hunter/
├── index.html   # HUD, modals, shift summary, 2D office canvas, 15 PR scenarios, and Web Audio engine
├── storage.js   # BugHunterStorage helper for reading, updating, and clearing localStorage stats
├── README.md    # Repository overview, controls, and setup instructions
└── LICENSE      # Open-source license