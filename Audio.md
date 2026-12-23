The TIA has two sound channels. Aladu Zero gives each one a job, so music and effects never fight.

| Channel | Use |
|---|---|
| 0 | sound effects; the map track when no effect is playing |
| 1 | the zone ambience (wind, fire, rain); the boss theme in the arenas and Umbral |

## The map track: Aladu's theme

* A calm melody in a pure tone, made of 4 phrases of 32 steps, one step every 8 frames, played in the order A B A D C B A D: about 34 s before it repeats.
* Short and long notes alternate, the long ones fade in volume, and a third of the steps are rests, so it never gets tiring.
* It plays on channel 0 whenever there is no effect. Effects have priority, and the track comes back on the right beat.

### Score

<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/score-aladu.png" alt="Sheet music of the map track in 4/4, 112 beats per minute, with the phrases A B A D C B A D" width="900">
</p>

Each phrase is 2 bars long, and the letters mark which one is playing. One step of the game is a sixteenth note. After the last bar, the track goes back to the start.

## The boss theme

* With a guardian alive, or Death, the map track goes silent and channel 1 plays the boss theme. Effects carry on in channel 0, so sword hits never cut the music.
* A threatening 32-step phrase in **E Phrygian dominant** (E, F, G sharp, A, B, C), stored in 16 bytes. Each note fades (volumes 6, 4, 2, 0), which separates repeated notes.
* **Theme and variations**: each boss plays its own version, at 1 byte per boss. A version picks the timbre of the even and the odd phrase (normal, high or a low buzz; changing the timbre changes the pitch without putting the melody out of tune) and the tempo (fast, 4 frames per step, or slow, 8).

| Boss | Even phrase | Odd phrase | Tempo |
|---|---|---|---|
| Angel | high | normal | slow |
| Wraith | normal | high | fast |
| Phantom | normal | normal | slow |
| Poltergeist | high | normal | fast |
| Banshee | high | high | slow |
| Oni | low | normal | fast |
| Demon | low | high | slow |
| Yokai | normal | normal | fast |
| Hantu | normal | low | slow |
| Raijū | high | low | fast |
| Death | low | low | slow |

Death gets the low buzz in both phrases, the heaviest version. Once the boss is beaten, channel 1 goes quiet and the map track comes back. The boss theme never plays in versus.

### Score

<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/score-death.png" alt="Sheet music of Death's theme in the bass clef, 4/4, 112 beats per minute, starting on a low C" width="900">
</p>

Death's version, the last one in the story, starts on a low C. The other timbres play the same melody from other notes: the normal one starts on E, and the high one on B.

<p align="center">
  <img src="https://raw.githubusercontent.com/MatheusMFranco/aladu-zero/main/docs/media/score-guardians.png" alt="Sheet music of the boss theme in the normal timbre, starting on E, and in the high timbre, starting on B" width="900">
</p>

The slow versions run at 112 beats per minute and the fast ones at twice that, 225. The dots over and under the notes mean they are cut short.

The scores show the closest note of the piano. The TIA has only 32 pitches per timbre, so some notes sound up to a third of a semitone away from it. The pitches and the tempo are those of the NTSC version.

## Ambience

| Zone | Sound |
|---|---|
| Bamboo grove | wind that rises and falls with the gusts |
| Temple | crackling fire |
| Graveyard | rain, and a low thunder with every lightning bolt |
| Caves, Mountain | quiet |

Arenas and sanctuaries have no ambience sound. The wind also plays in the ending.

## Sound effects

All effects play on channel 0, from one table:

| Effect | When |
|---|---|
| jump | Aladu jumps |
| dash | a dash starts |
| boost | a boost starts |
| slash | a sword strike |
| shot | a shot is fired |
| kill | a dry hit when an enemy falls |
| death | Aladu falls |
| warning | an enemy is about to attack; in versus, an arena ghost appears |
| gesture | a gesture was recognized |
| "no" | ↓↓ with nothing to switch to |
| charge | the chakra fills the bar |
| thunder | a lightning bolt in the graveyard |

When an effect ends, channel 0 stays silent for 1 frame, to avoid clicks.
