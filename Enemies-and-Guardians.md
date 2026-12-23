<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/guardian.gif" alt="Aladu beating a guardian ghost and earning a new scarf" width="480">
</p>

## Wandering spirits

Each room is a sequence of **duels**: the spirits come in waves, one after the other (see [Design Pillars](Design-Pillars) for the reason).

### Life of a spirit

1. **Materialize** (~0.8 s): it appears blinking, away from Aladu, and harms no one.
2. **Move** (~0.8 to 1.9 s): it moves in its own style.
3. **Warn** (18 frames, 30 after beating the Yokai): a windup pose, a color flash and a warning sound.
4. **Attack**: its signature move.
5. **Rest**, then back to moving.

### The three kinds

| Kind | Movement | Attack |
|---|---|---|
| Chaser | closes in on Aladu | a lunge (4 px per frame) |
| Hopper | hops toward Aladu | a leap |
| Keeper | keeps about 60 px away | a shot (2 px per frame) |

### By zone

Each zone has its own cast of three spirits, one of each kind, and each new spirit in a room is drawn from that cast.

| Zones | Chaser | Hopper | Keeper |
|---|---|---|---|
| Bamboo grove, Temple | Curacanga | Saci | Corpo-Seco |
| Graveyard | Mapinguari | Saci | Corpo-Seco |
| Caves, Mountain | Mapinguari | Cuia | Suindara |

### Waves

The number of spirits in a room grows with depth:

| Where | Spirits per room |
|---|---|
| Starting sanctuary's east stretch | 1 or 2 |
| Zones 1 and 2 | 1 or 2 |
| Zones 3 and 4 | 2 or 3 |
| Zone 5 | 3 or 4 |

## Yokai traps

Some rooms have no spirits: **the scenery itself is the enemy**. The chance of a trap room grows with depth: 25% in zone 1, 37.5% in zones 2 and 3 and 50% in zones 4 and 5. The yokai disguise themselves as terrain, with the same color as the platforms.

* **Ittan-momen**: a floating platform, useful and in the right place, often over a hole. When Aladu steps on it, it **shakes and blinks** and then **shoots straight up to the ceiling**, crushing whoever does not jump off in time. Then it comes down slowly and goes back to its place.
* **Tsurube-otoshi**: a block hanging from the ceiling by a rope. It **slides along the ceiling after Aladu**, slower than him, and when it is right above him it shakes and **drops**. On the floor it becomes a useful step, until it shakes again and **rises**, crushing whoever is on top.
* **Catapult**: a floor platform that looks like terrain. When Aladu steps on it, it blinks and **throws** him toward the center of the room, with no control in the air. If he hits a wall or the ceiling before landing, he **bursts into particles**. The Wraith form is not thrown.

To help tell them from the scenery, the ittan-momen winks an eye now and then. **A strike or a dash destroys any yokai platform**: if in doubt, cut.

## Guardians

* There are **two in each zone**, and their order is **shuffled** on every run.
* Each hit costs a guardian one life, and the last one turns it into sand and releases its [ectoplasm](Ghost-Forms-and-Powers#ectoplasm).

| Guardian | Lives | Lunge speed (px/frame) | How it fights |
|---|---|---|---|
| Angel | 3 | 3 | flies high, keeps its distance and shoots |
| Wraith | 3 | 4 | vanishes and reappears behind Aladu |
| Phantom | 3 | 3 | blinks while it walks, then lunges |
| Poltergeist | 3 | 3 | throws objects in an arc |
| Banshee | 3 | 4 | a quick scream |
| Oni | 4 | 4 | lunges in a dash |
| Demon | 4 | 5 | throws fireballs from afar |
| Yokai | 3 | 4 | calls lightning down on Aladu's column |
| Hantu | 4 | 4 | sends a spike running along the ground: jump it |
| Raijū | 4 | 5 | boosts across the arena |

## Death

Death is always the last one. She has **9 lives**, in 3 phases of 3. She reappears on the opposite side and keeps her distance, and each hit makes her back off and become intangible for about 0.7 s.

| Phase (lives) | Attack pattern (repeats) |
|---|---|
| 1 (9 to 7) | lunge, shot, lunge, dive |
| 2 (6 to 4) | shot, dive, lunge, shot |
| 3 (3 to 1) | dive, lunge, shot, lunge, with a **faster lunge** |

* The lunge goes at 5 px per frame, 6 in phase 3.
* The shot is the Demon's fast fireball, at 3 px per frame.
* The dive rises above Aladu and plunges.
