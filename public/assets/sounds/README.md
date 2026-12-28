# Play Mahjong sound effects

Clips made for the game, and short clips from three [Kenney](https://kenney.nl) packs, all released under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (public domain;
credit is appreciated, not required). Each clip of theirs was trimmed of leading silence,
faded out, normalized and saved as 32 kHz mono 16-bit WAV, so a tile click
plays with no delay. The cues that use them are `CUES` in `js/mahjong-game.js`.

| File | Source clip | Pack |
| --- | --- | --- |
| `discard-1.wav`, `discard-2.wav`, `discard-3.wav` | made for the game: a tile set down on a wooden table, over `chip-lay-3` | Casino Audio, in part |
| `draw-1.wav`, `draw-2.wav`, `draw-3.wav` | made for the game: a tap on bamboo | none |
| `tap-1.wav`, `tap-2.wav`, `tap-3.wav` (a tile picked, a button; played lower when a tile leaves the points calculator's hand) | made for the game: a fingertip on a tile | none |
| `wooden-fish.wav` (your turn, or a tile you can call) | made for the game: two knocks on a temple's wooden fish | none |
| `scroll-open.wav` | made for the game: rice paper unrolling, then the roller stopping | none |
| `ink-wash.wav`, `wind-breath.wav`, `brush-ring.wav`, `wind-land.wav` (the rest of the opening) | made for the game (the website's `scripts/make-opening-sounds.js`): a wet brush, a gust of mountain wind, a brush pulled round, and a wooden seal set down | none |
| `step-back.wav`, `step-forward.wav` (the playback's Previous and Next) | made for the game: two wooden notes, down and up | none |
| `temple-bowl.wav` (the wall runs out) | made for the game: a temple bowl tuned to the flower's chime | none |
| `tile-discard.wav` | `chip-lay-3` (the duller, thump-like one; under a pung, a kong, and a kong landing) | [Casino Audio](https://kenney.nl/assets/casino-audio) |
| `tile-claim-1.wav` | `chips-stack-1` | Casino Audio |
| `tile-claim-2.wav` | `chips-stack-3` | Casino Audio |
| `tile-kong.wav` | `chips-collide-1` | Casino Audio |
| `flower.wav` | `glass_001` | [Interface Sounds](https://kenney.nl/assets/interface-sounds) |
| `meld-land.wav` | `chip-lay-3` and `chips-stack-3` played lower, with `impactWood_light_000` and `impactWood_medium_000` under them, then the two chips twice more, softer: mixed for the game | Casino Audio, Impact Sounds |
| `win-land.wav` (the winning tile lands and the hand opens) | `chip-lay-3`, `chips-stack-3`, `chips-stack-1`, `impactWood_light_000`, `impactWood_medium_000`, and `impactMining_000` in one strike, with a sweep of guzheng strings synthesized for the game rising out of it | Casino Audio, Impact Sounds |
| `impact-chow.wav` | `impactMining_001` | [Impact Sounds](https://kenney.nl/assets/impact-sounds) |
| `impact-pung.wav` | `impactMining_000` | Impact Sounds |
| `impact-kong.wav` | `impactMining_002` | Impact Sounds |
| `tiles-reveal.wav` | `impactMining_003`, the whole clip (Show hands), only converted to mono WAV | Impact Sounds |

Every sound but the flower's soft glass chime, the temple bowl, the opening's wind, and the strings in the win's is something physical on the table (tiles, wood, bamboo, paper, a brush, mining-pick hits). A draw, a discard, and a tap have three takes each, played in
turn, so a sound heard hundreds of times never repeats exactly. The ones made for the game are synthesized (Jorge's
picks, 2026-12-26).
