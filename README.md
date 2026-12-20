# GuttyKreum Japanese City

A mobile-first, top-down Japanese city exploration prototype.

## Run locally
Open `index.html` through a local web server (for example `python3 -m http.server 8000`) and visit `http://localhost:8000`.

## Controls
- Keyboard: WASD / arrow keys to move; E or Space to interact.
- Touch: use the on-screen directional pad and Interact button.
- Reset returns the player to the starting point.

## Current milestone
- First self-contained Canvas build; no Phaser or external CDN dependency.
- Procedurally drawn city blocks so the page remains visible even before licensed art assets are integrated.
- Responsive Android touch controls.
- Basic collision, point-of-interest interaction, and map grid toggle.

## Asset policy
The original GuttyKreum art pack is not committed to this repository in this milestone. Before integrating or publishing any source-pack imagery, verify the licence terms and whether browser delivery is permitted. Keep raw source assets private and do not expose a separate asset download.

## Deployment
The included GitHub Actions workflow deploys the static game to GitHub Pages when Pages is configured to use GitHub Actions. GitHub Pages availability for a private repository depends on the account plan and repository settings.
