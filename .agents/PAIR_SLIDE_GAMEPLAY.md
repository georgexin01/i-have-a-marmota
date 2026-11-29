# Pair slide gameplay and stage progression

## First release rules

Play one portrait board at a time. Press a tile and steer it along horizontal or vertical lanes. Turn or reverse while the pointer is still held. The selected tile can push a contiguous group along an open corridor. It stays at its released cell with surviving pushed tiles, even if the drop clears zero pairs. The goal is an empty board. No countdown affects an attempt.

These are Marmota rules. See [reference gameplay evidence](GAMEPLAY_RESEARCH.md) for what the published games show.

### Resolve a drag

1. Convert viewport coordinates to board coordinates. Capture one pointer on an occupied cell. Show the tile highlight and keep the actual board state unchanged. Ignore additional fingers until the gesture ends.
2. Cross the dead zone, 24% of the smaller cell dimension clamped to 8–14 logical pixels. Choose the current dominant axis as the pointer moves. Use cardinal cell steps so a corner is two consecutive steps. The tile stays upright.
3. Advance a temporary board for each full step. Stop at a board edge or a group with no room; change direction without lifting. Draw the fractional remainder so the tile stays responsive. Preview a possible partner with a soft fade.
4. Snap to the nearest reachable cell on release. Check from that exact cell, across any empty spaces in the four cardinal directions. A tile in between blocks the line. Prefer the last swipe direction, then north, east, south, west. Only the selected tile and one stationary partner clear. A release can place a tile without a match.
5. Commit the placement and any clear in one action. Touch cancellation or release outside the board restores the prior state. Turn and push segments are saved as one action and Undo reverses them together.
6. Show **Stage Clear** on an empty board. An open reposition remains playable even when there is no immediately clearable pair. When the board has neither a direct match nor a possible placement, offer available recovery tools. If neither Undo nor Shuffle is usable, show **Stage Lost** and require **Restart Stage**. See [drag cases](GROUP_DRAG_CASES.md) and [player flow](PLAYER_FLOW_AND_RETRIES.md).

Use typed GDScript, `Vector2i` cell coordinates, and one pure move evaluator for touch, replays, hints and deadlock detection. Keep cell occupancy and view geometry independent. [Godot touch](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreentouch.html), [screen drag](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreendrag.html)

### Pair clear animation

The playable build snaps the group to its integer cells and shows a 260 ms pair clear. These are the current visuals and planned refinements.

| Phase | Feedback |
|---|---|
| Release and snap | Settle the group into its candidate cells. A direct adjacent match stays in place |
| Match confirmation | Draw a warm edge highlight on both matched tiles. A ceramic sound and adjustable haptics are future polish |
| Clear, 260 ms | Shrink and fade both tile bodies and symbols at 0°. Expand and fade the generated firefly burst at each matched cell |
| Final pair | Save the next unlock at commit. Show Stage Clear after both tiles finish fading |

Changed board state is authoritative before the animation. Block further board commands during the clear, keep pause available, and rebuild from the saved replay if the app closes during the animation. A reduced-motion setting with only a quick fade is future polish. The build uses [Godot Tween](https://docs.godotengine.org/en/4.7/classes/class_tween.html).

## Starting campaign and seeded generation

The grid dimensions are columns × rows. Each new tier adds one symbol. A stage may drop by one or two tiers and return toward the high point one tier per stage. The first maximum grid appears at Stage 101. Stages 108–110 demonstrate a two-tier drop and a two-stage climb.

| Tier | Grid | First stage | Opening tiles at that stage | Symbol kinds |
|---|---:|---:|---:|---:|
| 1 | 8 × 10 | 1 | 46 | 5 |
| 2 | 10 × 12 | 7 | 74 | 6 |
| 3 | 10 × 14 | 18 | 86 | 7 |
| 4 | 12 × 16 | 34 | 126 | 8 |
| 5 | 14 × 18 | 57 | 180 | 9 |
| 6 | 14 × 20 | 101 | 206 | 10 |

Stage 120 uses the maximum 14 × 20 grid with 208 tiles. Starting at Stage 121, levels are generated on demand from a stable stage-number seed. The generator uses verified templates, checked reflections and a split of existing symbol groups that preserves each witness pair. Later bands favor denser boards and grow to 22 symbols by the 10,000 milestone. The existing one- and two-tier dips continue with one-tier recovery. Each generated challenge at `stage_number % 13 == 1` has a checkpoint halfway through its recorded solution where exactly one distinct pair can clear with a straight swipe. Turning or placing a tile can change that state.

Every opening has even counts, a verified winning route and zero equal symbols already facing across a clear row or column. Touching cells count as a clear line. The witness has at least one legal next pair until the final clear. A different move may reach another successful route or a deadlock.

The draw area is borderless, with warm-white empty cells on a true white playfield and botanical art at 20% opacity. Cell height is `min((H - 4) / rows, (W - 4) / (0.82 × columns))`. The cell is 0.82 times as wide as it is tall. The gutter scales down on dense boards to maximize visible tile size. Validate finger targeting and symbol legibility on Android.

## Gameplay tools

- **Hint** highlights a verified winning move when it can find one. It uses the recorded route when reached and bounded search after a deviation, including an open setup placement when one can lead to a verified continuation. If the search cannot verify a continuation within its budget, the hint remains available and the charge stays intact.
- **Undo** reverts a single accepted move or shuffle. Charges spent on other tools stay spent.
- **Shuffle** relocates the remaining tiles to new positions while preserving all symbols. The resulting disjoint adjacent pairs guarantee a route. The 3.4-second animation launches quickly and eases into slower landings. Board input resumes when it settles.
- A fresh attempt starts with 3 Hint, 1 Undo and 1 Shuffle. Using a tool reduces its badge. At zero the button is disabled and gray. Charges persist with successful swipes and seeded shuffles. Restart resets the layout and all three charges. The confirmed stage-picker reset also clears unlocks.

Use the [opening campaign generator](../tools/generate_campaign.py), [procedural generator](../game/procedural_stages.gd) and [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) to build and verify layouts. The [early slide fixture](../reference/design/slide-board-v1.json) remains historical.
