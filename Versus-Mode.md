<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/versus.gif" alt="Two players climbing the versus tower and dueling" width="480">
</p>

A duel for 2 players, **6 lives each, hit kill**. Each life lasts seconds.

## The players

* Both players are Aladu. In versus **nobody wears a scarf**, and the colors do not change with powers: player 1 is black, and player 2 gets a **color drawn every match** from [8 dark ones](Art-Direction#palette-and-contrast).
* Both start with only the sword, and every power comes from the **arena ghosts**. The chakra is off, so there is no ult.

## The tower

* The arena is a **tower 2.5 screens tall**, **drawn at random every match**: the platforms move around (64 possible towers) and so does the sky (bamboo grove, sanctuary, graveyard or mountain).
* Platforms only stop whoever is **falling**: jumping, a player passes through from below without bumping the head or the sides. There is always a platform within reach of the double jump.
* A **clear gap** runs down the middle of the screen, top to bottom, to fall straight down.

## The camera

* It rises when someone gets near the top and goes down with whoever falls.
* Whoever is lower is in charge: they never leave the screen.
* Whoever is above never goes past the top of the screen and is **dragged** down when the rival falls.

## Combat

* Both swords have the same reach. Player 2's comes out after a short windup.
* **Blade against blade parries**: both strikes vanish and nobody falls.
* The **dash** cuts on contact; if both are dashing, they cross. The start of player 1's dash is invulnerable, as in story mode.
* The **boost** crosses the arena to the edge, kills whoever is in front and cannot be hurt.
* Both falling on the same frame: each loses a life.
* Strikes go where each player faces.

## Lives and respawn

* Whoever is defeated **comes back alone** right after turning into sand (~0.5 s): they fall from the top of the screen, on the side farthest from the rival, always on top of a platform. The other player carries on from where they are, with whatever power they have.
* Whoever comes back, and both players at the start of a match, **blink for 1 s** and cannot be hit. Striking, dashing or boosting ends that protection at once.
* **The remains stay**: the sand of every defeat falls onto the floor at the base of the tower and stays there until the end of the match, even with the camera up high.

## Ghosts and powers

* After about 5 s with no ghost, one shows up with a warning sound. It is pale (ice colored), goes back and forth in the lower half of the screen, bobbing up and down, and leaves after about 7 s. It follows the camera.
* In its first second it **materializes**: it blinks and harms no one.
* After that, **touching it kills**. A protected player (blinking after a respawn) does not fall.
* Whoever hits the ghost (strike, shot or dash through it) **takes its power**, and the ghost vanishes in a flash. The strike beats contact: if the strike lands and the body touches on the same frame, it is a capture. The slash only hurts from its 3rd frame on, so striking while already touching does not save you.
* **Captured ghosts add up** until the next fall: whoever comes back has only the sword. The last ghost captured is worn at once; **↓↓ on the ground** switches among the ones captured.
* There are 8 ghosts: all but the Wraith and the Phantom, since the ceiling and going through floors are no use in a tower that already lets you drop with ↓.
* **Nothing spends the bar** in versus: the powers are free. Only the **boost** recharges: it comes back every ~4 s for both players, and on respawn. Without a charge, the Raijū button gives the sword.
* The gestures and passives work with any form after capturing their ghost. The **Angel** gives flight for about 1.7 s per climb (player 1 with ↑↑↑, player 2 with the 3rd tap of ↑ in the air) and the **Demon** gives the fury run.

| Scarf | Button, for both players |
|---|---|
| Sword / Angel | white slash (~20 px) |
| Poltergeist | a solid object, as in story mode: it hits on the way and becomes a platform |
| Banshee | a ~0.5 s shield in front: it stops strikes and shots but does not kill, and after it there is a rest where you can be hit |
| Oni | dash |
| Demon | a straight shot to the edge of the arena |
| Yokai | lightning on the column where the rival was: a spark up high warns, and leaving the column saves you |
| Hantu | the stone spike, as in story mode; the user stands still |
| Raijū | boost |

## Score and game over

* Every rival fall is worth **1 point**, whatever the cause: strike, shot, dash or the arena ghost.
* The score **adds up over consecutive matches**, up to 99, so friends can play a series. Playing story mode in between, or turning the console off, resets it.
* The match ends when one side runs out of lives. The loser stays as sand.
* After 1 s, the button on either joystick goes back to the menu.
