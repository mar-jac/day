# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML5 game ("A Nice Day") exported from Clickteam Fusion 2.5. There is no build step, no package manager, and no external dependencies.

### Running the application

Serve the project root over HTTP (the game refuses to run from `file://`):

```
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080` in Chrome.

### Project structure

- `index.html` — entry point; bootstraps the game canvas (480×640)
- `src/Runtime.js` — minified Clickteam Fusion HTML5 runtime engine
- `resources/` — game data files (`.cch`, `.cc1`), images, and audio

### Testing / linting

There are no automated tests, linters, or build scripts in this repository. Verification is done by loading the game in a browser and interacting with the five clickable objects (sun, balloon, truck, barrel, cone).
