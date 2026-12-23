How Aladu Zero fits on a plain Atari 2600 cartridge. The source is 6502 assembly for DASM, in `src/`; the generated data comes from `tools/gen_assets.py` (see [Tools and Pipeline](Tools-and-Pipeline)).

## Budget

| Resource | What the game has |
|---|---|
| ROM | 32K, standard **F4** bankswitching: 8 banks of 4K, no helper chip |
| RAM | the console's **128 bytes**, stack included |
| Video objects | 2 players, 2 missiles, 1 ball and the playfield (TIA) |
| CPU | 76 cycles per scanline |
| Frame (60 Hz) | 262 lines: VBLANK of 37×64 cycles, 192-line play area, overscan of 43×64 cycles |
| Frame (50 Hz) | 312 lines: VBLANK of 67×64 cycles, the same 192-line play area, overscan of 72×64 cycles |

## Banks

| Bank | Contents |
|---|---|
| 0, 1, 5 | zone room video: the kernel plus 6 room layouts each |
| 2 | arena video: the kernel, the 4 arenas and the versus tower |
| 3 | logic: enemies, projectiles, sand, sound and the map track, the versus ghost |
| 4 | map: rooms, ladders, room changes, and the versus logic |
| 6 | HUD, chakra, ambiences, the menu and the ending screen |
| 7 | main loop, input, the scarf and the kernel setup |

* The video code is the same in all 4 video banks; each one's data is packed by the generator.
* No table read by the kernel may reach `$FFF4-$FFFB`, because reading there switches banks.
* Leftover space in the data pages holds three routines (`bank_gap.asm`, placed by `CODE_GAPS` in the generator).
* The order in which tables are packed (`PACK_ORDER`, and `GUARD_PACK` for the guardians) decides whether everything fits. When a sprite change runs out of room, the order has to change to one that works in all 4 video banks together.

## The kernel

* A **2-line kernel** with `HMOVE` on every line, ending at **cycle 73 or 74**.
  * In the usual place (cycle 3), `HMOVE` blanks the left 8 px in black. At the end of the line it falls entirely into the next horizontal blank, so the screen is clear from edge to edge.
  * The price: each object only moves **left**, 0 to 15 px per line (`HM ^ 8`, with `$80` = still). That is why the tables keep only the steps and the kernel does `eor #$80`. `KernelSetup` leaves the `HMxx` registers at `$80`, not at zero. This behavior was checked in an emulator.
* **No spare cycle.** No `(ptr),y` pointer may cross a page: that costs 1 cycle per line and the screen gains a line. `RunPtr` swaps a negative line (above the top of the screen) for the blank strip, so the ball and missile 1 strips never cross.
* `KernelSetup` positions the objects first and writes the other registers after `HMOVE`, in the time the `HMxx` change has to wait.

## Playfield and rooms

* The terrain is a **32-column asymmetric playfield**, 128 px in the center, in bands of 8 lines.
* **Mirrored rooms** come from a second copy of the kernel that swaps register pairs, at no RAM cost.
* **Floor and ceiling run edge to edge.** The 16 px margins use `PF0`, turned on only in the ceiling band (when column 0 is solid) and on the 16 floor lines. Rooms keep the edge columns clear for the rest of the height.
* `TerrainAt` also answers for lines off the screen: from 168 to 191 it is the floor; from 192 to 255 (a negative line, the head of someone leaving through the ceiling) it is the ceiling band.
* **Ladders** are a short list (`LadR`, `LadX`, `LadT`: room, x and top), not a table per room. The **room draw** (`Hash`) is two passes over a 64-byte table.
* The 4 arenas are symmetric: each keeps only 2 columns, and two of them share an 84-byte block (`RoomK`).

## Video objects

| Object | Use |
|---|---|
| Player 0 | Aladu |
| Player 1 | the enemy, with no flicker. On even frames it also draws the sword slash, the Banshee aura, the Hantu spike and the boost wave |
| Missile 0 | the scarf |
| Missile 1 | enemy projectiles, in the enemy color; in versus, player 2's blade |
| Ball | the Demon's shot, the Yokai's lightning and the Poltergeist's objects (in the terrain color); the dash speed trail; the ambience particles and the air bubbles |
| Playfield | terrain, sky edges and the HUD |

* **The sword slash** (`SLASH`) is an 8×16 drawing at double width. It uses the enemy object on even frames (30 Hz); with no enemy on screen, it shows on every frame.
* **The reach** of the slash and the boost is a software box (`SlashBox`, bank 7), independent of the frame drawn.
* **The Banshee aura** (`AURA`) lives in place of the 2nd sand frame of the hero's death, so it fits in the common pages. The **Hantu spike** (`SPIKE`) has 10 empty lines at the end: starting the read further along makes it grow and sink.
* **Two Poltergeist objects** alternate every frame (30 Hz each). Both stay solid, because "standing on top" is checked in software.
* Players at double or quad width come out 1 px later than normal; each frame's `HMOVE` corrects it. The slash, the boost wave and the aura touch the right edge at x = 140, not 141, so their last pixel never wraps to the left edge.

## The scarf

* The scarf is missile 0, shifted line by line by precomputed shape tables. It takes 3 logical lines (knot, shoulders, chest), each applying one shift over its 2 scanlines: 3 independent slope segments, the minimum for a **Z** (flat, upright, flat).
* An 8-phase wave slides over the table and moves the fold along the cloth.
* A spring-driven "angle" (hanging, running or falling) and the wind phase pick the shape every frame; the current form picks the color.
* Since the missile only moves left, the strip is always a "/": facing right the tip is at the bottom; facing left, at the top.
* Near the screen edge the missile would wrap around. A shape that does not fit becomes the shorter hanging one and, if even that does not fit, a collar at the neck. The limits (`ScarfMinX`, `ScarfMaxX`) come from the generator.

## Sky and particles

* **Gradient sky**: 8 palettes with 10 bands of 16 lines each. The kernel reads one color every 2 bands in a free 9-cycle slot (`lda (ptr),y / sta.w COLUBK`). The palettes are interleaved in an 80-byte block at the end of the video banks' code.
* **Ambience particles** (rain, embers, leaves, snow, the ending grains) are the ball, whenever it is not a shot or a dash trail. It reads a sparse table (`RainTab`, period 16, a long and a short drop) that fits in the leftovers of the data pages. The base slides 0 to 15 (falling or rising) and the kernel sets `HMBL = envHM ^ $80` on 2 of the 16 lines of each pair of bands, which slants the trails. There are 4 trails, one per frame. `envHM` also sets the ball width.
* **Air bubbles** underwater are the ball too, so they take the terrain color: there is only one `COLUPF` on screen and no other object left.

## Sand

* The strip lives in RAM, and building a room (`ClearRoom`) clears it. The sand does not reach the 16 px margins (`TerrEdge`).

## Screen edges

An object that goes past x = 159 reappears on the left, and without the black `HMOVE` strip that would show. The hero goes from x = 4 to 145 (6 to 144 in versus), `PosClip` pushes whatever would leave the screen back against the edge, and the white slash drawn in the corner does not count as body (`Body`).

## Frame timing

* The waits read the `TIMINT` flag (it stays set), never `INTIM = 0`: if a frame runs over time, it ends one line late instead of wrapping the timer around.
* The scarf and the hero's pose (`PreFrame`, bank 6) run at the start of VBLANK. The hero's physics runs in the overscan, after the ambience physics (bank 6).
* **Time guards.** Work that can wait checks the timer first and skips a frame when there is not enough time: the enemy (`ENEMY_T` = 7; it waits in about 1% of the busiest arena frames), the sand grains (`GRAIN_T`; `GRAIN1_T` in versus), the sound and the track (`SOUND_TS` = 6 in story mode, which pays for the boss theme, `SOUND_T` = 5 in versus) and the ambience (`ENVLATE_T`, at the end of the overscan). If a frame runs late `INTIM` wraps around, so every guard also tests bit 7. In the 50 Hz builds every guard adds `OS_EXTRA`, the extra overscan, to make the same choices as NTSC.
* **Room change in 2 frames**: on the crossing frame only the new cell and the direction are noted (`roomReq` bit 6); the next frame stays frozen as a hit-stop and builds the room (`EnterCell`, about 900 cycles); the layout loads in the VBLANK after it.

## Hero powers

* `AttackButton` (bank 7) has a cost table and a routine table per scarf. `Pay` charges the bar, and `NoPow` handles an empty one.
* `HasPower` answers whether a ghost has been beaten (`powers` in story mode, `caps` in versus). It is the only condition for the gesture sequences.
* **Boost** (`BoostStep`, bank 6): 6 px per frame with no physics, up to x = 4 or 144. At the edge the video bank checks whether the body fits; inside a wall, it backs off 4 px per frame until it fits. The arrival freezes 1 frame, which pays for that check.
* **Returned shot**: it moves at 5 px per frame (`REFL_V`), and enemy shots go up to 4. The speed is the mark: only a returned shot hurts enemies, and only the others hurt the hero.

## RAM tricks

* **The map** keeps only the seed, the position and 12 "cleared room" bits, one for each room of the current zone; everything else is regenerated from the seed.
* **The ectoplasm** uses no RAM: it takes the room enemy's place as `ES_SPAWN` (harmless and invisible to collisions) with `ewave = 0` (room cleared), and runs in `Ecto` (bank 3).
* **The map track** uses no RAM: the step is `frame / 8` and the phrase lives in bits 0 to 2 of `mode`.
* **`mask1`**, the enemy mask pointer, lives in the last 2 bytes of RAM, under the stack. It is only valid from `KernelSetup` to the end of the kernel, where the stack is shallow.
* **The score** (2 BCD bytes) came from shrinking the random generator from 16 to 8 bits (mixed with `frame`) and from the sand (3 active grains instead of 4).

## Sound engine

* What plays on each channel is in [Audio](Audio). The effects are in the `Sfx*` tables, and the map track is in `SongData` and `SongOrder`.
* **Boss theme** (`BossTheme`, 16 bytes, 4 bits per step: 0 = rest, n = `AUDF` 16+n) with one version byte per boss (`BossVer`): the `AUDC` of each phrase (12 normal, 4 three times higher, 1 low buzz) and the tempo. It plays when a guardian (`etype` `$10` to `$19`, with `ewave` ≠ 0) or Death (`$1A`) is alive. Once the boss is beaten, `EnvLate` zeroes `AUDV1` again when there is no ambience.
* Versus calls `SoundVs`, which skips the boss part, because there the ghost borrows player 2's `etype` on alternate frames.

## Menu and ending kernel

* A single kernel in bank 6 (`Menu`/`Ending`), with an **asymmetric** playfield (6 writes per line, no reflection).
* **Logo** (103 lines): the letters are playfield in white, in front (`CTRLPF` = 4) of a red 0 made by both players at quad width: player 0 at column 15 draws the left half and player 1, mirrored (`REFP1`) at column 17, the right half, from the same byte. The top cap of the 0 (`CapG`/`CapH`, 5 rows) is drawn by the players only; the bottom one is the same table read backwards (`CapRow`). On the letters (15 rows, 3 lines per art row) the walls of the 0 do not change, and the loop only writes the playfield.
* The art was converted from 80 to 40 columns, and its tables are in `bank_hud.asm`.
* After the logo come 29 rows: a gap, HISTORIA and VERSUS (3×5 font) and 17 rows for the credits. The ending (`mode` bit 7) jumps from the menu rows to the credit rows and starts higher.
* **Colors per group**: each row's color is `TitleCol` AND its group's color (`MenuCol`). The kernel counts the groups itself: each gap row moves on to the next one.
* **The ending lights up** through a 48-bit register in the sand strip RAM (`EndM` to `EndM+5`, free on the menu): every 4 frames a 1 bit comes in at the top (`sec` and 6 `ror`). Each byte is the AND mask of one part: a pause, the red 0, ALADU and the 3 credit lines. A mask goes from `$00` to `$FF` through `$80`, `$C0`, `$E0`..., so each color fades in from dark, and a part only starts when the previous one is done. It takes 192 frames (`MenuWait`), and the wind volume is `MenuWait`/64.

## Score digits

* 2 sprites with 2 digits each (3×5 font), in BCD (`score`, 2 bytes). `Digits` (bank 6) builds the 5 rows in the kernel pointer RAM (`gfx0` to `gfx1`), which `KernelSetup` rebuilds every frame.
* The writes happen at the end of each line of the power dots (`PIPLINE`).
* Story mode uses single width (lines H8 to H13) and an `HMOVE` brings the 2 sprites together; versus uses double width (H6 to H13).
* In story mode, bit 0 of `score+1` marks "points from the previous run" (the ones digit is always 0).

## Versus internals

* **Player 2** is the enemy's player 1. `etype` `$1C` to `$1F` are entries at the end of the guardian table that point to hero frames (standing, running, jump, strike), present in every video bank. They use the hero's 13-line mask and single width, with missile 1 as the blade.
* **Colors**: `TowerSet` draws player 2's color (`VsColors`, bank 3) and keeps it in `scarfT`. `PostSetup` (bank 3, between `KernelSetup` and the kernel) points player 1's per-line color to the zero strip (`RunOff`): a black body and no scarf. Player 1 cannot have another color, because its color comes per line from ROM tables and no solid color table fits in the arena video bank.
* **Logic** lives in the map bank (`versus.asm`), in place of `MapUpdate`: the right joystick, player 2's movement, the camera and the strikes. Player 2's falling and landing (`P2Phys`) are in the arena video bank, where the terrain is. Bank 7's `Collisions` only note what they saw in `envHM`, and the map bank decides who falls.
* **The tower**: 52 bands of 8 lines. Each 32 px column reads one of 4 strips of 52 bytes, interleaved in page `$FF` of bank 2, so drawing a tower is just picking 4 low bytes (`TowerSet`). The strips come in 2 classes that complement each other, and the generator checks all 64 draws (`check_tower`).
* **The camera** (`VsCam`) moves in steps of 8 lines. A step adds ±4 to the pointers and ±8 to the y of both players and the strikes. Its position lives in `roomReq`, which versus does not otherwise use.
* **The ghost** is drawn in place of player 2 on even frames, and only every 4 frames while it materializes. In the odd frame's overscan player 2 is saved and the ghost comes in with the `etype` of its guardian; the next overscan gives player 2 back. Its clock, position and swap are in bank 3 (`vs_ghost.asm`). Its collisions are its own (`GhostHits`, bank 4); player 2 is checked against it in software.
* **Player 2's strikes** have 8 types (sword, shot, object, lightning, spike, shield, dash and boost), with a table per type for the duration, the time standing still and the sound.
* **RAM reuse**: only the score has its own RAM; everything else borrows the story variables. Lives live in `cleared`, player 2's form in `mapPos`, the protection timers in `mvx` and `etimer`, the ghost in `seed+1` and the captured ghosts in `caps`, one bit each.
* Time guards split what is left of the overscan after player 1's physics: player 2 (`VS_T`), its strike (`VS_TA`), lives and protection (`VS_TL`) and the ghost (`VS_TG`). The smallest slack measured is about 36 cycles.

## TV standards

* PAL, PAL-N and SECAM are 50 Hz builds; the extra lines go to VBLANK and overscan.
* Colors are written as `TVC_xx` constants and converted by the generator to each standard's palette. SECAM has 8 colors.
* PAL60 uses the PAL palette at 60 Hz. PAL-M uses the NTSC ROM.
