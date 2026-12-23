<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/powers.gif" alt="A montage of the ghost powers and the ultimate attack" width="480">
</p>

## The rules

* **Each scarf has one power, on the button**, and its color tells the player which one is in hand.
* What does not come from the button (gestures and passive bonuses) works with **any** scarf, as soon as the ghost that owns it is beaten. With the Oni scarf the button gives the dash, but ←← and →→ dash with any scarf.
* **Angel, Banshee and Phantom are auras** (story mode only): their button is the sword, and the power stays on by itself while the scarf is worn. Without bar the aura goes out and the scarf stays.
* The number in parentheses is the cost in points of the [spirit bar](Core-Mechanics#spirit-bar).
* In versus some powers behave differently: see [Versus Mode](Versus-Mode#ghosts-and-powers).

## The forms

| Form | Scarf | Button (cost) | Always, after beating it |
|---|---|---|---|
| Sword | red | white slash (0) | — |
| **Angel** | white | sword (0). **Aura**: Aladu flies the whole time: ↑ rises, ↓ descends, released hovers. Spends ~1 point every 16 frames (~4 s for the whole bar); without bar, he falls | **flight** with ↑↑↑, spending the bar in the air and ending on landing |
| **Wraith** | cyan | **gravity flip**: Aladu walks on the **ceiling** (1; going back is free). Works in any room, arenas included, on the ground or in the air | — |
| **Phantom** | purple | sword (0). **Aura**: Aladu walks through **walls**, but enemies and shots still kill. Spends 1 point every 64 frames (~17 s for the whole bar) | **↓ held** drops through a high platform (1); standing still, common spirits lose sight of him |
| **Poltergeist** | brown | throws a **solid object** that stops in midair at a **random** distance (18 to 87 px), to climb on. With ↑ it goes up. Up to two at a time (2) | **telekinesis**: the sword returns shots, faster, and they hurt whoever fired them |
| **Banshee** | pink | sword (0). **Aura**: a ring around the body wipes out any shot, and pushes (~12 px) and stuns (~0.75 s) whoever touches it, without killing. Pits and the catapult still kill. It goes out while charging the chakra. Spends 1 point every 32 frames (~8.5 s for the whole bar) | the **sword wipes out shots** |
| **Oni** | blue | **dash** (1) | **dash** with ←← or →→; Aladu holds back a yokai platform that would crush him: it stops and rests |
| **Demon** | orange | **long-range shot** that crosses the screen and goes through enemies (1) | runs faster with a full bar |
| **Yokai** | green | **lightning** falls on the enemy's column (2) | enemy warnings last longer |
| **Hantu** | ice blue | **stone spike** that sprouts from the ground on the diagonal, ~20 px, with Aladu's hands on the ground. In the air, the sword (2) | the whole dash is invulnerable; enemy shots slow down near him |
| **Raijū** | yellow | **boost** (8) | **boost** with ←←← or →→→ |

## Notes on some powers

* **Gravity flip.** The physics mirrors: the ceiling becomes the floor, the scarf becomes a collar and the room above becomes the one "below". Leaving the Wraith form or dying undoes the flip.
* **Walking through walls.** Whoever runs out of bar inside a wall keeps going until coming out the other side, and switching scarves in there does not work (the Phantom comes back, with the "no" sound). The held ↓ only drops through platforms one block thick; on thick blocks Aladu just crouches, so he never gets stuck inside a wall.
* **Solid objects.** They also kill what they touch on the way. Throwing a third one removes the oldest.
* **Dash.** Long, cuts on contact, invulnerable at the start, and it can chain into a jump that keeps the momentum.
* **Boost.** Aladu shoots to the other end of the screen, invulnerable, through walls, killing everything ahead and wiping out shots. If the end of the boost is inside a wall, he backs off until his body fits.

## Ectoplasm

When a guardian turns into sand, its power already goes into the Reliquary: its dot shows on the HUD and the bar fills. Right after, **its ghost rises from the sand**, pale ice blue and blinking, and floats toward Aladu.

* **Touching it turns Aladu into the guardian's form at once**, with the same sound and scarf jolt as ↓↓.
* It is harmless, and strikes go through it. It rises for a third of a second and then chases the hero (1 px per frame sideways, half that vertically); standing still, it catches him in about 2 s.
* Leaving the room before catching it loses nothing: the form stays available through ↓↓.
* Death leaves no ectoplasm: her fall leads to the ending.

## The ult

* Unlocked only when **all 10 guardians** have fallen.
* ↓ + Button with a **full bar**: the colors invert for about half a second (white sky, terrain in silhouette) and the enemy on screen is destroyed. A guardian, or Death, loses 1 life.
* Without a full bar, the normal attack comes out. With no enemy on screen, the bar is kept.
