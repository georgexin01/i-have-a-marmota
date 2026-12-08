# Pair slide gameplay and stage progression

## First release rules

Play one portrait board at a time. The first deliberate drag locks the gesture to either the row or the column. Reverse on that axis or return to the pickup point to choose a new axis without lifting. A matching release clears the picked tile and its partner. Other members of the final group stay in their shifted cells. An unmatched release restores the whole preview. The goal is an empty board. No countdown affects an attempt.

These are Marmota rules. See [reference gameplay evidence](GAMEPLAY_RESEARCH.md) for what the published games show.

### Tap to match

Release inside the board before crossing the drag threshold to check the picked tile's four edge-sharing cells. Clear a tile with the exact same symbol in up, right, down, left priority. The held tile previews equal symbols in all eight neighboring cells. Corner-sharing tiles are visual cues. A tap match uses the drag's ceramic impact, authenticated save and Undo path as a zero-step move.

In campaign play, the same tap scans the four straight directions when it finds no adjacent pair. Each scan stops at the first occupied cell. The nearest visible equal tile wins, with up, right, down, left as the tie order. The picked tile travels to the partner and saves as a zero-step `visible_drop`. Guided Training follows its authored tap and drag targets.

### Resolve a drag

1. Convert viewport coordinates to board coordinates. Capture one pointer on an occupied cell. Show the tile highlight and keep the actual board state unchanged. Ignore additional fingers until the gesture ends.
2. Cross the dead zone, 24% of the smaller cell dimension clamped to 8–14 logical pixels. Lock to the dominant axis. The tile stays upright.
3. Measure travel from the press point. The moving group consists of the selected tile and its contiguous neighbors in that direction. The first gap separates it from tiles beyond. The group slides into available empty cells and stops before the next fixed tile or the table edge. When the pointer path enters the return zone within 85% of the drag threshold around the press point, the preview returns to its original cells and the next deliberate motion can choose either axis. A blocked group stays locked while the pointer remains away from the pickup point.
4. During a campaign drag, scan from the nearest reachable stop. If it misses, check one and then two cells away on both sides of the locked axis. Fractional travel breaks the side tie, then the last direction of travel. At each stop, the pointer's side relative to the cell center chooses the first direction to scan. Near the center, use the last direction of travel. Continue in the reverse direction and then the remaining two in up, right, down, left order. Only the first occupied tile in each direction can match. A shifted group member can be the first tile. Highlight the first partner found. Guided Training keeps its authored target rules.
5. Releasing a drag inside the pickup cell cancels it and restores the group. Releasing outside the cell can still clear at a clamped stop, including a blocked swipe or a release beyond the board. Save a successful pair as one action. Undo restores the prior board. An unmatched drop or a touch cancellation restores the original positions without saving a move.

On campaign release, use the last highlighted stop and partner, even when the lift event crosses a snap boundary. Slide the group to that stop, move the picked tile into impact, and record the actual stop for replay. [Release regression](../tools/verify_drag_release_preview.gd)
6. Show **Stage Clear** on an empty board. When no exact stop can clear a pair, offer available recovery tools. If neither Undo nor Shuffle is usable, show **Stage Lost** and offer **Restart Stage**. See [drag cases](GROUP_DRAG_CASES.md) and [player flow](PLAYER_FLOW_AND_RETRIES.md).

Use typed GDScript, `Vector2i` cell coordinates, and one pure move evaluator for touch, replays, hints and deadlock detection. Keep cell occupancy and view geometry independent. [Godot touch](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreentouch.html), [screen drag](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreendrag.html)

### Pair clear animation

An unmatched drag eases back in 160 ms. A matched drag settles the group into exact cells, then animates the picked tile approaching its partner and breaks both at contact.

| Phase | Feedback |
|---|---|
| Release and settle | Align the group to its candidate cells in up to 55 ms. Surviving group members stay there |
| Approach | Move the picked tile across the open cells toward its partner after the group settles. The effect can run perpendicular to the held drag axis. Manual approaches take 120 to 550 ms depending on distance |
| Impact | Show fracture lines on both tile faces, then scatter and fade eight ceramic fragments per tile over 270 ms |
| Final pair | Save the next unlock and tool reward at commit. Show Stage Clear after the burst and the reward highlight |

Changed board state is authoritative before the animation. Block further board commands during the clear, keep pause available, and rebuild from the saved replay if the app closes during the animation. A reduced-motion setting with only a quick fade is future polish. The build uses [Godot Tween](https://docs.godotengine.org/en/4.7/classes/class_tween.html).

When an animated pair breaks, its portrait grows and fades over 0.95 seconds with a gold aura, fireworks, and a [dedicated sound](VISUAL_EFFECTS.md). Pause freezes both. Stage Clear follows the effect if the animated pair was last.

## Starting campaign and seeded generation

The grid dimensions are columns × rows. Stages 2 and 3 each add a row, and Stage 4 adds a column. Stage 75 reaches the 14 × 18 cap for the rest of the campaign.

| Stages | Grid | Opening tiles |
|---|---:|---:|
| 1 | 10 × 12 | 120 |
| 2 | 10 × 13 | 130 |
| 3 | 10 × 14 | 140 |
| 4–5 | 11 × 14 | 154 |
| 6–9 | 12 × 14 | 168 |
| 10–14 | 12 × 15 | 180 |
| 15–19 | 12 × 16 | 192 |
| 20–29 | 13 × 16 | 208 |
| 30–49 | 14 × 16 | 224 |
| 50–74 | 14 × 17 | 238 |
| 75 onward | 14 × 18 | 252 |

New campaign openings fill every cell with the [seeded group-drag templates](../game/full_campaign_cores.gd) and provide one adjacent pair. Clearing it creates space for the planned pushes. The guard follows actual tile positions after each planned push and prevents legal stops from matching tiles assigned to different planned pairs. Revision 25 triples the requested guarded prefix for opening and Shuffle layouts, capped by the available chain and pair count. The generator grades up to four seeded layouts using two scanning directions and favors layouts where both first-match policies reach a dead end. The game validates a complete clearance route before revealing the board.

Each planned progression pair includes a tile carried by at least two prior drags. Between difficulty milestones, the seeded chance of protecting one extra route step increases with each stage.

Continue restores revisions 22–29 using the recorded seed and moves, including revision-specific Shuffle. Revision 22 retains its original gaps and sizes. Restart and Replay start a revision 29 board. Revision 26 raised the early guard-depth floor and added six Stage 1 symbols in dependent slots. Revision 27 extends cross-pair guards through the full planned route, including outer bands. Revision 28 grades four deterministic candidates with four greedy policies. Revision 29 uses [full-footprint early templates](../game/deep_campaign_cores.gd), extends the 10 × 14 core to later boards where it improves core size, and grades the first three stages by pairs carried at least five times and distance carried before greedy dead ends. Revisions older than 22 start a new attempt and retain unlocked stages and tool charges. New openings prepare in a worker during the maple transition.

Run [the shortcut check](../tools/verify_campaign_shortcuts.gd) for the revision 23 comparison across the first 18 moves and the revision 24 comparison across the first 45 moves. Run [the difficulty probe](../tools/verify_campaign_difficulty.gd) for repeated group shifts and dead-end samples. Run [the campaign verifier](../tools/verify_campaign.gd) to replay each drag and [the shuffle verifier](../tools/verify_chain_shuffle.gd) to verify remaining tile IDs and clearance after Shuffle. [Procedural Generation of Initial States of Sokoban](https://ijcai.org/proceedings/2019/646)

### Symbol progression

Each of the five alternate faces independently has a one-in-five chance per campaign attempt. A selected face takes one distinct ordinary Stage 1 symbol ID present on that board. The same seed restores the mapping. Training and mascot faces use their standard artwork. Matching, replay, and board generation stay keyed by symbol ID.

Every campaign stage includes the hat, matchstick, yarn ball, bucket and coffee, plus one each of the animated cat, dog and honey jar pairs. Six original symbols each replace one repeated pair in the drag core. Stages 1–20 add one more progression symbol per stage in atlas order, with exactly two tiles of each unlocked symbol. Stage 1 begins with 36 kinds across 118 tiles. Stage 20 has all 20 progression symbols and 72 kinds across 206 tiles. Stage 42 introduces blueberry as the last regular pantry face.

| Phase | New faces and first stage | Active symbol kinds | Pair clears per board |
|---|---|---:|---:|
| Stages 1–9 | Six drag-core faces, nine progression debuts, animated cat, dog and honey jar, and regular debuts | 36–50 | 59–83 |
| Stages 10–39 | Progression debuts 10–20 and one regular pantry face per stage through Stage 33 | 52–85 | 89–111 |
| Stages 40–99 | Blueberry (42), scissors (57), whale (67), padlock (77), dragon fruit (92) | 85–90 | 111–125 |
| Stages 100–165 | Owl (105), toy locomotive (120), spyglass (140), snail (165) | 90–94 | 125 |
| Stage 166 onward | All progression faces are active | 94 | 125 |

Pair clears measure the board workload. Opening flexibility varies with the layout and the available taps and slides. Training, the mascot rotation, Hint, Undo, Shuffle and earned charges use their existing rules.

### Marmota tile symbols

- Four animated Marmota variants appear from Stage 1. The teal-scarf original breathes, the straw-hat Gardener hops, the red-apron Chef sways and blue Winter Marmota shivers. Each included mascot has exactly two tiles. Each matching mascot pair triggers its own portrait, gold aura, fireworks and chime after either a tap or a swipe.
- Every fourth stage from Stage 24 rotates out one outfit variant and adds a reserve pantry object in its slot. This preserves the stage's planned symbol count. The original Marmota remains available on rotation stages.
- The four costumes and their animations have distinct symbol IDs. Only the same variant matches, at any frame of its animation. Each variant replaces both tiles of one verified solution pair and keeps the board grid and tile count.
- Cat, dog and honey jar have their own IDs, idle motions and the same celebration sequence. Each appears once as a pair from Stage 1. Training and the alternate-face roll exclude these IDs.

Every opening has even symbol counts. Different moves can lead to another solution or a deadlock. Hint uses the recorded route when available and searches from the current board after other moves.

The draw area is borderless, with warm-white empty cells and botanical art at 20% opacity. Cells and tile bodies keep a fixed 0.82 width-to-height ratio. The entire board fits without scrolling. Campaign boards aim for 5 logical px on each side and reclaim the courier strip and padding when height is limited. Training reserves at least 40 logical px on each side and caps tile height. Touch targeting uses the full cell. Validate finger targeting and symbol legibility on Android.

## Gameplay tools

- **Hint** prefers a verified winning route and falls back to a currently legal pair when the bounded search cannot prove a win. The 0.575-second preview points first from the selected tile to its landing cell, then from there to the exact partner. Direct matches show a single arrow. A gold marker identifies turns and reversals. The board zooms up to 1.55× around the route and follows the slide, collision and shatter before returning to its normal view over 0.23 seconds. Mascot celebrations use the same 2× animation clock. The HUD stays fixed. The match and its Hint charge are saved together when the automated move commits. Pause freezes the sequence.
- **Undo** restores the exact board before the last accepted move, up to the most recent successful Shuffle. A Shuffle entry in the saved history disables Undo until another move commits. Returning to the shuffled position disables Undo again. Undo preserves charges already spent on other tools. Board tools are unavailable during an automated Hint, pair impact, Undo or Shuffle.
- **Shuffle** moves every remaining tile, prefers one opening pair and replays a route to an empty board before accepting the layout. Seven or more pairs use a chain layout and fewer use the small-board shuffle. Larger shuffles prefer a sampled dead-end profile. A failed shuffle preserves the board and charge. New saves record `chain_shuffle`. The flight lasts 3.4 seconds.
- A new campaign starts with three charges each for Hint, Undo and Shuffle. Each successful campaign clear, including a replay, adds one charge to each tool. All three badges update and each tool shows a gold highlight with a floating +1 when Stage Clear opens. Charges carry across stages, restarts and relaunches. At zero, a tool is disabled and gray. Training leaves the balances unchanged. Confirming Reset All Stages restores three charges per tool along with the starting unlock state.

Use the [packed campaign generator](../game/packed_campaign.gd) and [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) to build and verify layouts. The [early slide fixture](../reference/design/slide-board-v1.json) remains historical.
