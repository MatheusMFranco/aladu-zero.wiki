<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/logo-crt.gif" alt="Aladu Zero logo" width="420">
</p>

# Aladu Zero: Game Design Document

Aladu Zero is an action platformer for the **Atari 2600**. A silent black dog with a red scarf travels west, toward the sunset, through five haunted zones to reach Umbral, the land of the dead, and face Death. One hit kills. Every guardian ghost he beats lends him its power, and his scarf takes its color.

This wiki describes the game as it is built: the design, the rules behind it and how it fits in the console. Each subject has its own page, listed in the sidebar.

## Quick facts

| | |
|---|---|
| Platform | Atari 2600: NTSC, PAL, PAL60, PAL-N and SECAM builds |
| Genre | Action platformer, one-hit-kill roguelite |
| Modes | [Story](Story-Mode) for 1 player, [Versus](Versus-Mode) for 2 players |
| Story length | ~15 minutes for a perfect run, ~1 hour to beat Death counting deaths and learning |
| Versus length | a few minutes per match |

## What makes it stand out

* **Ten forms on one button**, one for each ghost: [Ghost Forms and Powers](Ghost-Forms-and-Powers).
* **Fair one-hit kills**: [Design Pillars](Design-Pillars).
* **A scarf with a life of its own, and sand that piles up** on a 2600: [Art Direction](Art-Direction).
* **Weather that changes how Aladu moves**, on maps that are never the same: [World and Levels](World-and-Levels).

## Core loop

1. Enter a room and read the spirit as it materializes.
2. Win the duel, then the next one, until the room is clear.
3. Explore the zone map and find a guardian arena.
4. Learn the guardian's pattern and beat it.
5. Catch its ectoplasm to wear the new form, and use the new power to reach new places.
6. Reach Umbral and face Death.
7. Die, and start again a little stronger on a new map.

## Target audience

* Atari 2600 players and homebrew collectors, on real hardware, flash cartridges or emulators.
* Players who enjoy short, tense runs where skill and knowledge grow with every death.
* Two friends on one console, for quick matches that can go on as a series.

## See also

* [README](https://github.com/MatheusMFranco/aladu-zero#readme): download, build and license.
* [docs/ADR.md](https://github.com/MatheusMFranco/aladu-zero/blob/main/docs/ADR.md): every design decision with its date and reason.
* [CHANGELOG.md](https://github.com/MatheusMFranco/aladu-zero/blob/main/CHANGELOG.md): what changed in each version.
