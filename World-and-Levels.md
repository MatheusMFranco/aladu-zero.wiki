<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/explore.gif" alt="Aladu climbing platforms and slashing spirits" width="480">
</p>

## The road west

The world is a line of places from east to west:

**Starting sanctuary → Bamboo grove → Temple → Graveyard → Caves → Mountain → Umbral**

* The **starting sanctuary** is the hub, under a golden sky. Its west exit leads to zone 1. To the east there is a **stretch of 3 rooms** to explore: spirits in the first two, the last one peaceful. These rooms change with the run.
* **Umbral** is a fixed arena where Death waits.

## Zones

| Zone | Scenery | Effect on play |
|---|---|---|
| 1 Bamboo grove | **wind** in gusts (~2 s cycle), with flying green leaves | pushes Aladu (up to 0.75 px per frame); crouching resists it |
| 2 Temple | **fire**: embers rise, swaying | none |
| 3 Graveyard | **rain** in slanted drops | every ~4 s a **lightning bolt** may strike: white sky and everything in black silhouette for an instant (two flashes) |
| 4 Caves | **water** in the 3 lowest bands. **Air bubbles** come out of Aladu's mouth and rise until they pop at the surface | drag, slow sinking and swimming |
| 5 Mountain | **ice** and slow snowflakes | friction drops to about 1/8: Aladu slides when stopping, turning and crouching |

The weather only plays in common rooms; arenas and sanctuaries stay calm. The spirits of each zone are in [Enemies and Guardians](Enemies-and-Guardians#by-zone).

## The zone map

* Each zone is a **4×3 grid of rooms**. The entrance is in the top right corner and the exit is on the west edge of the bottom left room.
* Moving sideways is always possible.
* **Going down** is through the holes in the middle of some floors ("D" rooms); the room below has its ceiling open at the same spot ("U" rooms).
* **Going up** is through the same hole: flying (Angel), with the gravity flip (Wraith) or with a jump that clears it. Whoever goes up shows up at floor height in the room above, with at least 4 bar points to fly out of the hole. The mouth of a hole is always clear at body height.
* Each zone has **2 guardian arenas** (one in the top row, one in the bottom row) and **1 sanctuary**. An arena stays locked until its guardian falls.
* Some rooms have **ladders** linking the floor to the high platforms.

## Fake wall and hidden sanctuary

On the east edge of one room of a zone there can be a **fake wall**: a smooth block, a little darker than the terrain. It blocks the way until it takes a hit; then it breaks in a flash and crumbles into sand. Behind it is a **hidden sanctuary**, outside the 4×3 grid: the bar fills and the whole zone becomes peaceful, with every room counted as cleared. The Phantom aura can also walk through it.

## Procedural generation

The model is a **hybrid**: hand-drawn pieces, put together by rules that guarantee a readable and fair level. Pure randomness makes dull, incoherent rooms, so it is not used.

* **Rooms**: 18 zone layouts plus 4 fixed arenas (2 guardian arenas, the sanctuary and Umbral) and the versus tower. Every layout can also show up **mirrored**, which doubles the number of rooms.
* **Built from half rooms.** The asset generator (`tools/gen_assets.py`) puts the layouts together from hand-drawn "half rooms". It **simulates Aladu's jump** and throws away any combination with an unreachable platform or a blocked exit. A room with a block top that Aladu could never stand on is swapped for the best one of the same type.
* **Variation on top of the layout**: the zone palette, the sand strip, the number of spirits and the [yokai traps](Enemies-and-Guardians#yokai-traps).
* **One seed per run.** The whole map comes from it.

## The sand strip

Right above the floor of every room there is a strip of sand. Everything that dies, Aladu included, crumbles into grains that fall, slide diagonally and pile up there. The sand stays on the floor until the room is rebuilt.
