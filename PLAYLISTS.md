# Garland Music — Demo Playlists

All 50 track names below are made up. No real artists, no copyrighted music.
The sound for each track in the demo is a generated Web Audio tone.
There are 10 playlists, 5 tracks each.

## 1. Morning Drive — driving pop

| Track | Artist | Length | Tone |
|---|---|---|---|
| Sunrise Over Coolum | The Daybreakers | 0:12 | 440 Hz |
| Coastal Road | Mia Lane | 0:14 | 523 Hz |
| First Coffee | The Daybreakers | 0:11 | 392 Hz |
| Highway Light | Mia Lane | 0:13 | 494 Hz |
| Petrol Station Roses | The Daybreakers | 0:12 | 415 Hz |

## 2. Late Night House — house

| Track | Artist | Length | Tone |
|---|---|---|---|
| Neon Tide | DJ Marlow | 0:15 | 330 Hz |
| After Midnight | DJ Marlow | 0:13 | 370 Hz |
| City Lights Low | Sable & Co | 0:16 | 415 Hz |
| Warehouse Glow | DJ Marlow | 0:14 | 349 Hz |
| Last Train Home | Sable & Co | 0:15 | 392 Hz |

## 3. Chill Sunday — chill acoustic

| Track | Artist | Length | Tone |
|---|---|---|---|
| Slow Sunday | Willow Hart | 0:12 | 349 Hz |
| Rain on the Roof | Willow Hart | 0:14 | 311 Hz |
| Paper Planes | The Daybreakers | 0:13 | 466 Hz |
| Tea and Blankets | Willow Hart | 0:12 | 330 Hz |
| Sunday Afternoon Light | Fern Hollow | 0:13 | 392 Hz |

## 4. Golden Hour Pop — pop

| Track | Artist | Length | Tone |
|---|---|---|---|
| Golden Hour | Poppy Fields | 0:13 | 523 Hz |
| Chasing Summer | Poppy Fields | 0:12 | 587 Hz |
| Bright Side Up | The Honeybees | 0:14 | 494 Hz |
| Candy Sky | The Honeybees | 0:11 | 554 Hz |
| Dancing in the Driveway | Poppy Fields | 0:13 | 466 Hz |

## 5. Outback Rock — rock

| Track | Artist | Length | Tone |
|---|---|---|---|
| Red Dirt Road | Dusty Boots | 0:14 | 220 Hz |
| Thunder in the West | Dusty Boots | 0:15 | 247 Hz |
| Ute with No Brakes | The Road Trains | 0:12 | 262 Hz |
| Campfire Smoke | The Road Trains | 0:13 | 233 Hz |
| Southern Cross Rising | Dusty Boots | 0:16 | 277 Hz |

## 6. Rainy Day Acoustic — acoustic

| Track | Artist | Length | Tone |
|---|---|---|---|
| Umbrella Song | Fern Hollow | 0:12 | 330 Hz |
| Puddles and Porches | Fern Hollow | 0:13 | 294 Hz |
| Grey Sky Morning | Willow Hart | 0:14 | 311 Hz |
| Window Seat | Mia Lane | 0:11 | 349 Hz |
| Storm Passing Through | Fern Hollow | 0:12 | 277 Hz |

## 7. Workout Energy — workout

| Track | Artist | Length | Tone |
|---|---|---|---|
| Sprint Finish | Pulse Drive | 0:12 | 587 Hz |
| Lift Heavy, Smile Big | Pulse Drive | 0:13 | 622 Hz |
| One More Rep | Kickstart Kids | 0:11 | 554 Hz |
| Heart Rate Rising | Pulse Drive | 0:14 | 659 Hz |
| Finish Line Feels | Kickstart Kids | 0:12 | 587 Hz |

## 8. Focus & Study — focus

| Track | Artist | Length | Tone |
|---|---|---|---|
| Quiet Library | Study Hall | 0:15 | 415 Hz |
| Pencil and Paper | Study Hall | 0:13 | 392 Hz |
| Deep Work Drift | Northern Lights Lab | 0:16 | 440 Hz |
| Coffee and Chapters | Study Hall | 0:12 | 466 Hz |
| Brain Fog Clearing | Northern Lights Lab | 0:14 | 494 Hz |

## 9. Sunset Reggae — reggae

| Track | Artist | Length | Tone |
|---|---|---|---|
| Island Breeze | Coconut Radio | 0:13 | 370 Hz |
| Mango Season | Coconut Radio | 0:12 | 392 Hz |
| Barefoot on the Sand | The Tide Turners | 0:14 | 349 Hz |
| Sunset and Salt Air | The Tide Turners | 0:13 | 330 Hz |
| Slow Wave Rolling | Coconut Radio | 0:15 | 415 Hz |

## 10. Midnight Jazz — jazz

| Track | Artist | Length | Tone |
|---|---|---|---|
| Blue Note Umbrella | The Velvet Keys | 0:14 | 311 Hz |
| Smoke and Sax | The Velvet Keys | 0:15 | 294 Hz |
| Two A.M. Piano | Juno Marlowe | 0:13 | 330 Hz |
| Streetlight Serenade | Juno Marlowe | 0:12 | 349 Hz |
| Last Call Blues | The Velvet Keys | 0:14 | 277 Hz |

## Adding your own tracks

1. Open `player.html` and find the `PLAYLISTS` object near the top of
   the `<script>` section.
2. Add a playlist, or add tracks to an existing one, in this shape:

```js
{ title: "Your Track Name", artist: "Your Artist", seconds: 14, freq: 440 }
```

- `title` — the track name shown in the list.
- `artist` — the artist name shown under the title.
- `seconds` — how long the demo tone plays before moving to the next track.
- `freq` — the demo tone frequency in Hz. Change it per track so each
  track sounds a little different.

3. To use real audio files instead of tones, replace the tone code
   (`startTone` / `stopTone`) with a real `<audio>` element, and point
   each track at your own licensed audio file. See README.md —
   "Connecting your own music". Only use music you own or have licensed.

## Recommendations — how they work (demo only)

Each playlist has a genre (see the headings above). When you like a track
(♥), the "Recommended for you" box suggests up to 3 other tracks in the
same genre that you have not liked yet — for example, liking
"Red Dirt Road" (rock) recommends other Outback Rock tracks. If you have
not liked anything yet, it suggests more tracks from the current playlist.
This is a simple genre match on the 50 demo tracks, not a streaming
recommendation engine.
