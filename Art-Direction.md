## Style

Pure Atari 2600: wide pixels, flat colors, horizontal bands of sky and a playfield of solid blocks. The goal is a game that looks like it could have shipped on the console, made lively by motion: the scarf, the sand, the weather and the effects.

## Palette and contrast

* **Light, saturated backgrounds** and terrain in mid tones. The background luminance is always 8 or more, so the **black hero** and his colored scarf stand out on every screen.
* **Gradient skies**: one palette per zone, plus Umbral, the sanctuary and the lightning flash.
* The floor is dark earth with its top line in the terrain color, as an edge.
* Near the floor the sky is never white or light yellow, because the white sword slash needs a contrast of 1.4 or more.
* In versus, player 1 is always black. Player 2's 8 dark colors are red, pink, purple, violet, petrol blue, sea green, green and brown, chosen to keep a contrast of 2 or more with all 4 versus skies and to stay far from the platform blue.

## Aladu

* An 8 px wide, 16-line sprite.
* Poses: standing, a 6-frame run cycle, jump, fall, crouch, climb, dash, slash windup and follow-through, and two poses for walking on the ceiling.
* **The scarf** moves on its own when he stands, runs and falls, and a fold runs from the neck to the tip like a flag. While running, the cloth draws **Z** and **~** shapes.

## Enemies

* Common spirits are single-width sprites, each with two animation frames.
* **Guardians and Death** are drawn at double width, so a boss is visibly bigger than a spirit.
* **Yokai platforms** are drawn at quad width, in the terrain color, to pass as scenery.
* Ghosts that are harmless (materializing spirits, ectoplasm, the versus ghost while it appears) are pale and blink.
* Enemies use their own color in their attacks, so the player knows where a danger comes from.

## Effects

* **The sword slash**: a white crescent, 16 px × 32 lines, in 3 phases of 2 frames: the blade rising, the full crescent, the tip coming down.
* **The boost** uses the full crescent, blinking between white and blue.
* **The Banshee aura** pulses between white and pink.
* **The stone spike** grows out of the ground and sinks back into it.
* **The dash** leaves a speed trail behind Aladu, at two alternating heights, thinning until it vanishes; the scarf stretches along with it.
* **The chakra**: a blue aura of particles rising around the body.

## The logo

* A **white ALADU in front of a red 0**. The letters have 1-column vertical strokes, and the A has a bar that sticks out on both sides.
* The 0 is 10 columns wide with 2-column walls, so it does not look round on the wide Atari pixels.

## Promotional art

The README and the repository card use the real logo and gameplay captures: an animated CRT version of the logo, four gameplay GIFs and a 1280×640 social preview with Aladu running west toward a banded sunset.
