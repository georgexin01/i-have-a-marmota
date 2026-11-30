# Game brief

## Direction

An original portrait mobile puzzle players can open and play immediately. A cute 2D anime-style marmota (土拨鼠, marmot) based on the user's real animal photos hosts a tactile board of mahjong-style tiles. The board reads from above, with shallow depth from bevels, offset faces and shadows. Use symbols and silhouette to distinguish tile families across languages. Keep the offline play path short and support localized UI text.

The primary genre reference is 砖了个砖. 羊了个羊 and 抓大鹅 are secondary references. Use these games for interaction and readability research. Design original levels, symbols, palette, UI, title, audio and mascot. Screenshots are read-only references.

## Six reference observations

| User image | Observable pattern | Design takeaway |
|---|---|---|
| 1 | Character-heavy lobby, crowded side buttons, large bottom action | Give the marmota one focal spot and offer one clear start action |
| 2 | Small illustrated tile grid, partially covered pieces, horizontal tray and three controls | Teach one active tile, one covered tile and the first match before adding complexity |
| 3 | Dense flat matrix, repeated objects and gaps | Use silhouettes with strong internal differences and test readability on a phone |
| 4 | Scattered rotated objects and a progress indicator | Explore a separate pile mode only after the main stack rules work consistently |
| 5 | Layered board, darkened covered cells, visible empty tray and utilities | Make eligibility and available space visible at a glance with cues beyond color |
| 6 | Dense themed lobby, many characters and a dominant action | Use expressive mascot variants sparingly, keeping focus on play |

Original uploads are identifiable by filenames `image-1.png` through `image-6.png` in the user's attachment set. The images show layouts and an interaction vocabulary. Exact rules, invisible state and difficulty odds are unverified.

## First playable prototypes

1. Start on a white 10 × 12 board with 68 tiles and nine symbols. The first 120 stages grow to 16 × 22 and 40 symbols, with periodic grid dips. On-demand generation continues through 10,000 and beyond. Release the picked tile to match its nearest visible partner in any of the four directions. Every opening requires a slide for its first match.
2. Keep the earlier layered board and seven-slot matching tray available as a comparison. Its move rules differ from the slide board's.
3. Once the interaction is chosen, author an easy teaching level and a distinct harder board. Track their solution traces. Defer boosters until core readability and rules are established.

Both are original Marmota prototypes. The primary game has no timer. Offer offline single player as the default and an optional online ladder separately. See the [pair slide rules and stage plan](PAIR_SLIDE_GAMEPLAY.md), [player flow](PLAYER_FLOW_AND_RETRIES.md), and [workflow](WORKFLOW.md) for replay and device checks. Distinguish a solvable board from a fair or fun one through playtesting.
