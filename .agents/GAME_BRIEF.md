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

1. Start on a white 10 × 12 board with 118 tiles and 20 symbols, including four animated Marmota variants. A fresh attempt randomizes the opening and keeps identical tiles apart horizontally and vertically. Two open cells allow the first move, with one additional open cell on odd-area boards. Each layout has a verified route to empty. Add one symbol per stage through Stage 37, then space new faces across the middle and late campaign to reach 65 kinds at Stage 165. The grid grows every three stages from Stage 2 to 20, with later increases at Stages 35, 55 and 80. The campaign continues beyond Stage 10,000 with a 14 × 18 grid cap.
2. Keep the earlier layered board and seven-slot matching tray available as a comparison. Its move rules differ from the slide board's.
3. Once the interaction is chosen, author an easy teaching level and a distinct harder board. Track their solution traces. Defer boosters until core readability and rules are established.

Both are original Marmota prototypes. The primary game has no timer. Offer offline single player as the default and an optional online ladder separately. See the [pair slide rules and stage plan](PAIR_SLIDE_GAMEPLAY.md), [player flow](PLAYER_FLOW_AND_RETRIES.md), and [workflow](WORKFLOW.md) for replay and device checks. Distinguish a solvable board from a fair or fun one through playtesting.
