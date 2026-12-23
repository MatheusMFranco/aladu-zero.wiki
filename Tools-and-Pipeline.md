Everything that turns the source into a tested ROM lives in the repository. How to build is in the [README](https://github.com/MatheusMFranco/aladu-zero#build); this page explains what each piece does.

## Source layout

| Path | Contents |
|---|---|
| `src/aladu.asm` | the entry point; it includes the 8 banks |
| `src/bank_*.asm`, `src/versus.asm`, `src/vs_ghost.asm` | the game code, by bank |
| `src/vars.asm` | the RAM map |
| `src/vcs.h`, `src/macro.h` | the standard DASM headers, unchanged (CC0), so every machine builds the same ROM |
| `tools/` | the asset generator, the simulator, tests and release helpers |
| `tests/` | the simulator scripts |
| `docs/` | the decision record and the README media |

## Asset generator

`tools/gen_assets.py` generates everything the code reads as data, for one TV standard at a time:

* the sprites of the hero, the spirits, the guardians and the effects, drawn as text art in the script;
* the scarf shape tables;
* the room layouts, built and checked as described in [World and Levels](World-and-Levels#procedural-generation);
* the versus tower strips, checked for all 64 draws;
* the sky palettes and the colors of each TV standard;
* the map track and the boss theme;
* the packing of the data pages into the video banks.

## Simulator

`tools/vcsim.py` is a headless Atari 2600 emulator written for this project. It runs the ROM frame by frame, takes PNG snapshots, presses joystick inputs and reads RAM through the symbol file. It models the details the game relies on, such as `HMOVE` at the end of the line and the 1 px delay of players at double and quad width.

It is made for tests; to play, use any Atari 2600 emulator.

## Tests

* `tools/bot.py` drives the simulator through named scenarios and checks the results: gestures, the sword, the dash, survival, every power, the guardians, Death, the traps, the ladders, the ceiling walk, the ambiences, the HUD, the score, the ending, the screen edges, the versus tower, the versus ghost and more. Run it with the ROM and the scenario names; with no names it runs the quick set (`gestures`, `sword`, `dash`, `survive`).
* `tests/*.txt` are short scripts for the simulator: run some frames, press a direction, take a snapshot, print RAM values.
* The `edges` and `vsedges` scenarios look for any object drawn on both screen edges on the same line.

## Builds

* `build.ps1` and `tools/build.sh` produce the same ROM byte for byte, and check that it has exactly 32768 bytes.
* `-Test` / `--test` takes quick simulator snapshots.

## Continuous integration and releases

The workflow in `.github/workflows/release.yml`:

1. On every push and pull request, it builds one ROM per TV standard with DASM 2.20.18, downloaded and checked against its SHA-256.
2. It runs the quick `tools/bot.py` tests on each ROM and keeps the `.bin` files as artifacts.
3. On `main`, if the newest version in `CHANGELOG.md` has no release yet, it creates the tag `vX.Y.Z` and the release "Aladu Zero vX.Y.Z" with that version's notes, plus the footer from `.github/release_footer.md`.
4. The release has six `.zip` files: NTSC, PAL-M (the NTSC ROM again), PAL, PAL60, PAL-N and SECAM. Each holds one ROM named the GoodTools way, like `Aladu Zero (V1.0.0) (PAL) [!].bin`, and some emulators pick the TV standard from that name.

`tools/release_notes.py` reads `CHANGELOG.md` and prints the newest version or a version's notes.

## Website

* `tools/site.py` builds the static website into `build/site`: one folder per language, with English at the root, and the pages home, about, ghosts, download, changelog, FAQ, troubleshooting, report a bug and contact. It also writes `sitemap.xml`, `robots.txt`, `llms.txt`, `llms-full.txt`, the web manifest and a 404 page.
* The texts live in `site/i18n/<code>.json`, one file for each of the 31 languages Steam supports, with `en.json` as the source. The build lists any string a language is missing and uses the English one.
* The sprites come from the same tables as the ROM, through `tools/gen_assets.py` and `tools/vcsim.py`. The screenshots and GIFs come from `docs/media`.
* `site/game.js` is the Phaser 4 menu scene, `site/site.js` fills in releases and issues from the GitHub API and builds the bug report link, and `site/style.css` holds the styles.
* `site/warp.js` is the page transition in three.js: it paints the page on a canvas, breaks it into cubes that form the ghost of the next page, and builds the new page from the same cubes. The footer has a switch between the full and the calm version.
* `tools/site_art.py` draws the loading screen of the first visit: Aladu's running frames, the sunset and the torii gate.
* Without JavaScript, the page shows a notice in place of the scene (`nojs` in `tools/site.py`, texts in the `nojs` block of each language). To see it, turn JavaScript off in the browser.
* `site/moves` holds the scenes of "How to play". They are GIFs recorded from the ROM, and need a new recording when a move, a power or a sprite changes.
* `site/cover.png` is the picture shown when someone shares a link to the website. It has the title logo, Aladu and the sunset of the game.
* `site/icons` holds the site icon in every size.
* `site/fonts` holds the Hack typeface, reduced to the letters the site uses, and its license.
* On touch screens the scene moves its buttons to a deck below it, and a swipe pans the street. Phones also get a menu with every gate in the header.
* `python tools/site.py --url http://localhost:8642/` builds a local copy; serve `build/site` with any static server to try it.
* The `Website` workflow (`.github/workflows/pages.yml`) builds the site on every push to `main` that touches it and publishes it to GitHub Pages. Pull requests only build it.

## Versioning

* `CHANGELOG.md` is only for what is new in each release, so it stays empty until the first one. After that, every change gets a line in English under `## [Unreleased]`, following Keep a Changelog.
* At release time the section `## [X.Y.Z] - yyyy-mm-dd` is written with the notes of that version, following Semantic Versioning, and goes to `main`.
