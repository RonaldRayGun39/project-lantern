# Project Lantern

A third-person post-apocalyptic survival and crafting game built for the browser with [Babylon.js](https://www.babylonjs.com/).

## Play the test build

**https://ronaldraygun39.github.io/project-lantern/**

Desktop browser with a mouse and keyboard. Your progress is saved in your browser.

## Testing and feedback

Found a bug, or have an idea? [Open an issue](https://github.com/RonaldRayGun39/project-lantern/issues/new/choose) and pick **Bug report** or **Feedback**. The build number is on the title screen (for example `v0.7.1`). Please include it.

## Current build: v0.7.1, the Haven, Quarry and Forest

The Haven fundamentals (follow camera, movement, gathering, crafting, cooking, eating, building, day/night) plus greybox builds of the first two low-risk areas, the Quarry and the Forest. Travel to them from the extraction pad, loot their POIs, and extract home. Press M for a map. There are no enemies yet. See [CHANGELOG.md](CHANGELOG.md).

## Repo layout

| Path | What it is |
|---|---|
| `index.html` | The game (HTML, CSS and JavaScript in one page for now) |
| `icons/` | Item icons, named by loot table ID (`LT-001.svg` = Wood) |
| `models/` | 3D models. `survivor.glb` is the player character; if it's missing, the game uses a built-in placeholder |
| `.github/ISSUE_TEMPLATE/` | Bug report and feedback forms for testers |

## Branches and releases

- `main` is the build testers play. Every push to `main` updates the live link.
- Work and quick experiments happen on other branches and get merged into `main` when they're ready.
- Each release bumps the version on the title screen and gets an entry in `CHANGELOG.md`.

## Design docs

The design source of truth lives in the Claude project "Project Lantern": Core Loop Outline, Style Sheet, Loot Table, Level Design Tracker and Animation List. Build sessions should check those before changing gameplay, art or items.
