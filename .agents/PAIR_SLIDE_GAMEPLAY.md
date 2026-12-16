# Pair slide gameplay and stage progression

## Revision 54 · mixed routes

New attempts keep the verified opening and reassign surviving tile IDs through vacant corners. Above 0.38 greedy pressure, retain 67% of the push chain, otherwise one third. Keep the face inventory and 3–5 independent opening taps. Reject incomplete replays, pressure loss over 0.10 or stage-one drift over 0.06. Preserve revision 53 for existing saves.

Above nine straight clears in the final two thirds, compare up to three independent retries against the same source. Keep only improvements. Nine is a retry threshold, not a guarantee.

The mixed candidate target grows by 20% through stage 7 and tapers toward 0.75. Actual pressure is the average fraction left by four greedy policies, not player difficulty. Run tools/check_mixed_routes.gd with -- 49127 1 200 for paired replays or -- 49127 70 for 128 tail seeds on one fixed opening. Compare straight clears and cumulative visible pairs after the first third separately.

## Revision 53 · staggered openings

Keep revision 52 targets and 3–5 independent opening taps. Friendly.stagger rewrites eligible parallel and odd-band clears as slides. Accept only full replays. Try up to four variants to limit greedy pressure drift. Compare tools/verify_filled_stages.gd default against -- 52. The final column counts equal faces reflected across either board axis.

## Revision 52 · gentler campaign (legacy)

Scale revision 51 pressure targets by 0.70 before interpolation. Keep growth and recovery factors and the 3–5 tap opening rule. Compare tools/verify_filled_stages.gd default against -- 51.

## Revision 51 · welcoming openings (legacy)

New campaign attempts target 70% of the previous pressure curve. Select 3–5 independent adjacent pairs using seeded cycle exchanges or packed layouts. Require full occupancy and replay to empty. Preserve revision 50 on resume. Compare tools/verify_filled_stages.gd with and without -- 50.

## Revision 50 · full campaign openings (legacy)

New attempts require full occupancy, exactly one visible adjacent pair and a complete Solver.index_route replay. Use the revision 49 pressure targets to rank eligible layouts without inserting easy dominoes. Stage 75+ uses a seeded 13×16 core from the stages 65–74 pool with the current stage palette and two opposed rows that clear across the empty core. Keep the original 13×17 catalog and revision 49 code for existing attempts. Run tools/verify_filled_stages.gd for seeded coverage. Arbitrary choices can still lead to dead ends.

## Revision 49 · fresh campaign boards

In game/stages.gd, _paced_opening scores seeded variants by the mean fraction of tiles remaining after four greedy runs. Lower is easier. It penalizes stuck runs and aims for 90% of the preceding opening score every tenth stage, then ramps toward the cycle peak. Direct entries without a score use the planned curve. These are targets, not guarantees. Keep the seed and combo_reference for replay, validate the solution with Solver.index_route, and leave revision 48 saves on their original generator.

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

Revision 48 keeps the first eight stages from revision 47. Every tenth stage retains about 90% of the preceding grid's pair capacity in its original solution tail. The next stage targets 120% of that reduced count, capped at grid capacity. Later steps interpolate to the current grid capacity by the ninth stage of each cycle. The table lists capacity. Easy pairs refill some vacated cells. Verify actual routes with Solver.index_route.

Revision 47 uses the existing catalogs with seeded reflections and verified solutions. Stages 1–8 can start below the tile counts in the table. They replace part of the solution prefix with easy adjacent pairs in vacated cells, leaving unused spaces empty. Four greedy scans select the closest average remaining fraction to 40%, 48%, 57.6%, 69.12%, then 72–76.5%. These targets measure greedy stalls, not human win rates. Stage 9 onward uses the catalog difficulty. Earlier save revisions retain their original generator.

The grid dimensions are columns × rows. Revision 34 adds one row or column at each milestone, 9–10 stages apart. Stage 75 reaches the 13 × 17 cap for the rest of the campaign.

| Stages | Grid | Opening tiles |
|---|---:|---:|
| 1–9 | 10 × 12 | 120 |
| 10–18 | 10 × 13 | 130 |
| 19–27 | 10 × 14 | 140 |
| 28–37 | 11 × 14 | 154 |
| 38–46 | 12 × 14 | 168 |
| 47–55 | 12 × 15 | 180 |
| 56–64 | 12 × 16 | 192 |
| 65–74 | 13 × 16 | 208 |
| 75 onward | 13 × 17 | 220 |

Campaign openings use the [seeded group-drag templates](../game/full_campaign_cores.gd), fill the largest even number of cells, and provide at least one adjacent opening pair. The odd 13 × 17 grid leaves one corner empty so all 220 tiles can form pairs. The guard follows the moved tiles and prevents certain cross-pair matches. Revision 25 triples the requested guarded prefix for opening and Shuffle layouts, capped by the available chain and pair count. Revision 34 replays the full route before accepting a candidate, then grades its carry depth and direct-match opportunities.

Each planned progression pair includes a tile carried by at least two prior drags. Between difficulty milestones, the seeded chance of protecting one extra route step increases with each stage.

Continue restores revisions 22–43 using the recorded seed and moves, including revision-specific Shuffle. Existing saves keep their original grid and gaps. Revisions older than 22 start a new attempt and retain unlocked stages and tool charges. Restart and Replay use revision 43.

Revision 35 selects from [precomputed guarded clearance routes](../game/campaign_pressure_data.gd). [Campaign generation](../game/campaign_pressure.gd) reduces the target direct-match streak by a factor of 1.4 per stage down to a floor of one. It gives more weight to repeated passenger pushes and early dead ends as stages advance. A seeded reflection and face assignment vary each opening. The accepted full route also serves as the Hint index. Alternative player routes can deadlock. Run [the difficulty verifier](../tools/verify_campaign_difficulty.gd) with `-- --pressure` to compare route choices, push depth, direct runs and generation time with revision 34.

Revision 29 grades the first three stages by pairs carried at least five times and distance carried before greedy dead ends. Revision 30 keeps that revision as its same-seed fallback. It replays alternate openings, including [routes with rebuilt tails](../game/combo_campaign_cores.gd), then picks the layout with the fewest visible straight-line pair opportunities after clears. A candidate must clear the board, preserve the count of pairs carried at least five times, and avoid lengthening the consecutive run of steps with a directly visible pair. Other player routes can still deadlock. Run `tools/verify_campaign_difficulty.gd -- --combo-guard` to compare both revisions at fixed seeds.

Revision 31 compares the longest direct-match run and direct opportunities per clear with the preceding stage. The target divides both previous values by 1.4, with a minimum target of one opportunity and one step. It picks the closest verified candidate, prioritizing the longest run, and retains at least as many five-push pairs as revision 30. A cleared stage supplies its opening profile to the next stage. Direct entry generates a same-seed predecessor reference, and Continue restores the saved reference. The [full-board templates](../game/combo_campaign_cores.gd) cover the 14 × 18 step at Stage 75. Run `tools/verify_campaign_difficulty.gd` with `-- --combo-curve-early` or `-- --combo-curve-late`.

Run [the shortcut check](../tools/verify_campaign_shortcuts.gd) for the revision 23 comparison across the first 18 moves and the revision 24 comparison across the first 45 moves. Run [the difficulty probe](../tools/verify_campaign_difficulty.gd) for repeated group shifts and dead-end samples. Run [the campaign verifier](../tools/verify_campaign.gd) to replay each drag and [the shuffle verifier](../tools/verify_chain_shuffle.gd) to verify remaining tile IDs and clearance after Shuffle. [Procedural Generation of Initial States of Sokoban](https://ijcai.org/proceedings/2019/646)

### Symbol progression

Each of the five alternate faces independently has a one-in-five chance per campaign attempt. A selected face takes one distinct ordinary Stage 1 symbol ID present on that board. The same seed restores the mapping. Training and mascot faces use their standard artwork. Matching, replay, and board generation stay keyed by symbol ID.

Every campaign stage includes the hat, matchstick, yarn ball, bucket and coffee, plus one each of the animated cat, dog and honey jar pairs. The existing six drag-core faces and the original 20 progression faces retain their debuts.

Revision 32 introduces six [additional faces](../game/art/campaign-expansion-symbols.png) at Stage 1, two at Stage 2 and one per stage through Stage 20. Every later stage includes all 26. Revision 34 retains the expansion and progression pairs and trims ordinary faces as needed when the smaller board reaches its pair capacity.

Revision 35 starts with 50 active faces and reaches 100 at Stage 300, adding one active kind every 5–6 stages. The other 77 existing faces debut one at a time every 3–4 stages and rotate through the available slots. Mascots and animated special faces remain single pairs.

Revision 36 starts Stage 1 with 40 active faces across 120 tiles. Repeated faces use guarded groups selected against sample dead ends. Stages 2–11 each restore one of the ten deferred faces. Stage 12 returns to the revision 35 palette and route selection. The Stage 13 rotation may introduce two previously unseen faces while adding only one active slot. Campaign audits still check all 127 debuts by Stage 300.

Revision 37 keeps revision 36's palette and footprint. It uses selected repeated-face groups at Stages 1, 2 and 9. Later stages rank route candidates against the same-seed revision 36 selection, targeting sampled alternatives divided by 1.4. Candidates trade two fewer alternatives for each added step of direct-match streak. With a baseline depth of 20 or more, they may trade one push for meeting the alternative target, with a floor of 20. Four greedy policies must match or exceed the baseline's dead-end count and total remaining tiles before an alternate candidate can replace it. The accepted route is replayed to clear and indexed for Hint. [Per-stage comparison](../tools/verify_pressure_progression.gd)

Revision 38 compares added route candidates, reflections and a new face assignment with the same-seed revision 37 board. It measures sampled alternatives on the actual board and rejects candidates that increase them, reduce the greedy dead-end count, or reduce the remaining tiles. New route candidates at Stages 90 and later contain a 20-push dependency. The generator reuses prior greedy scores where available. To test randomized visible-release play, pass a first stage, last stage and a positive seed to [the campaign verifier](../tools/verify_campaign.gd).

Revision 39 moves screening for selected stages to the [offline compiler](../tools/compile_pressure_overrides.gd). The [curated catalog](../game/campaign_pressure_overrides.gd) stores passing route, face-group and reflection combinations. A new attempt picks a seeded combination, assigns the faces and indexes the clear route once. Stages without a passing combination use revision 38 generation.

Revision 40 adds stage-specific combinations compared against the 1.32 (revision 39) layout. The [face rebalance tool](../tools/rebalance_campaign_faces.gd) exchanges pair symbols on a known route and retains its push profile. Screen new candidates with the [paired verifier](../tools/verify_pressure_progression.gd) and replay independent seeds with the campaign verifier before adding them to the catalog.

Revision 41 shortens direct-match runs on five late stages through a different verified route suffix and face grouping. The paired verifier checks total direct opportunities, the longest direct run, sampled alternate pairs, and push depth. It permits a small reduction in simulated remaining tiles when the longest direct run is cut by at least half and the greedy dead-end count is preserved.

Revision 43 adds [screened opening variants](../game/campaign_opening_variants.gd). The [offline selector](../tools/select_opening_route_variants.gd) checks full routes, greedy outcomes, direct-match streaks, alternate pairs and push depth against a revision 42 baseline. It counts a new design when at least one third of the steps in the first third differ even after aligning mirrors. New attempts choose a verified design by seed. The save remembers the last design per supported stage, and Replay prefers a different design. The [diversity verifier](../tools/verify_opening_route_diversity.gd) reports per-stage coverage. Additional designs are still needed for the 100-route target.

Revision 44 loads stage-specific [opening catalogs](../game/openings/) screened by [Godot](../tools/screen_campaign_openings.gd). The [offline generator](../tools/rebuild_campaign_openings.py) constructs and reconstructs full geometric clear routes, then assigns complete pairs to face groups. The screen checks a single opening pair, an independently replayable first third, carry depth, direct-match streak and four greedy policies. The diversity audit ignores reflections, renamed faces and reordered copies of the same moves. Replay skips the last opening pair wherever a catalog offers another. Saved attempts continue using their recorded revision and seed. Keep a released catalog immutable because revision 44 seed selection depends on its ordering and length.

Revision 45 reads [expanded catalogs](../game/openings_45/) and [offline fallbacks](../game/opening_fallbacks/). Earlier catalog files still resolve their saved seeds. On a larger grid, the [offline generator](../tools/rebuild_campaign_openings.py) uses `--inherit-stage-one <catalog>` to place the first third of a Stage 1 route, build its continuation and retry face groups. Only geometrically distinct routes count toward expansion. Use the [route audit](../tools/verify_opening_route_diversity.gd) with `45 --expanded-only` to replay each expanded entry twice. Use `--compare 49127 <CSV> <reference JSONL>` to compare expanded and fallback stages against the previous runtime. Use `--worker-time <seed> <CSV>` to replay all 300 stage entries and record worker times.

Revision 33 adds the existing kiwi and watermelon to Stage 1 by reassigning two complete pairs. The 10 × 12 opening has 120 tiles and 50 kinds. The [planning candidates](../game/planning_campaign_cores.gd) target one third of revision 32's alternative immediately clearable pairs at 12 evenly spaced points along the clearance route. A candidate must replay to an empty board, preserve the count carried five times, retain at least 95% of the total carry distance, and stay within the baseline's direct-match count and streak. The verified revision 32 opening supplies the fallback. Run the [difficulty verifier](../tools/verify_campaign_difficulty.gd) with `-- --planning-early` and `-- --planning-late`.

The [palette expansion](../game/stages.gd) assigns each face to both original positions of a proven solution pair. It splits the largest duplicate group first and keeps the first tap. When there are fewer repeat groups than new faces, it reassigns selected single pantry pairs. This keeps the board dimensions and solution commands stable. The generator replays the finished rows before accepting them.

Pair clears measure the board workload. Opening flexibility varies with the layout and the available taps and slides. Training, the mascot rotation, Hint, Undo, Shuffle and earned charges use their existing rules.

### Marmota tile symbols

- Four animated Marmota variants appear from Stage 1. The teal-scarf original breathes, the straw-hat Gardener hops, the red-apron Chef sways and blue Winter Marmota shivers. Each included mascot has exactly two tiles. Each matching mascot pair triggers its own portrait, gold aura, fireworks and chime after either a tap or a swipe.
- Every fourth stage from Stage 24 rotates out one outfit variant and adds a reserve pantry object in its slot. This preserves the stage's planned symbol count. The original Marmota remains available on rotation stages.
- The four costumes and their animations have distinct symbol IDs. Only the same variant matches, at any frame of its animation. Each variant replaces both tiles of one verified solution pair and keeps the board grid and tile count.
- Cat, dog and honey jar have their own IDs, idle motions and the same celebration sequence. Each appears once as a pair from Stage 1. Training and the alternate-face roll exclude these IDs.

Every opening has even symbol counts. Different moves can lead to another solution or a deadlock. Hint uses the recorded route when available and searches from the current board after other moves.

The draw area is borderless, with warm-white empty cells and botanical art at 20% opacity. Campaign boards aim for 5 logical px on each side and widen cells from the usual 0.82 width-to-height ratio up to 0.98 when needed to approach the margins without exceeding the available height. The entire board fits without scrolling. Training reserves at least 40 logical px on each side and caps tile height. Touch targeting uses the full cell. Validate finger targeting and symbol legibility on Android.

## Gameplay tools

- **Hint** prefers a verified winning route and falls back to a currently legal pair when the bounded search cannot prove a win. The 0.575-second preview points first from the selected tile to its landing cell, then from there to the exact partner. Direct matches show a single arrow. A gold marker identifies turns and reversals. The board zooms up to 1.55× around the route and follows the slide, collision and shatter before returning to its normal view over 0.23 seconds. Mascot celebrations use the same 2× animation clock. The HUD stays fixed. The match and its Hint charge are saved together when the automated move commits. Pause freezes the sequence.
- **Undo** restores the exact board before the last accepted move, up to the most recent successful Shuffle. A Shuffle entry in the saved history disables Undo until another move commits. Returning to the shuffled position disables Undo again. Undo preserves charges already spent on other tools. Board tools are unavailable during an automated Hint, pair impact, Undo or Shuffle.
- **Shuffle** moves every remaining tile, prefers one opening pair and replays a route to an empty board before accepting the layout. Seven or more pairs use a chain layout and fewer use the small-board shuffle. Larger shuffles prefer a sampled dead-end profile. A failed shuffle preserves the board and charge. New saves record `chain_shuffle`. The flight lasts 3.4 seconds.
- At exactly 39 pairs in Stages 112, 146, 148, 204 and 219, Shuffle compares up to 32 chain candidates with the original layout for the same board and seed. It checks player-visible drag replays, the count of pairs carried at least five times, total push depth and four greedy move policies. The `pressure_shuffle` receipt stores the chosen positions and route so Resume and Undo can verify and reuse the result. Stored `chain_shuffle` moves use the original algorithm. Both receipts stop Undo at the shuffled layout.
- A new campaign starts with three charges each for Hint, Undo and Shuffle. Each successful campaign clear, including a replay, adds one charge to each tool. All three badges update and each tool shows a gold highlight with a floating +1 when Stage Clear opens. Charges carry across stages, restarts and relaunches. At zero, a tool is disabled and gray. Training leaves the balances unchanged. Confirming Reset All Stages restores three charges per tool along with the starting unlock state.

Use the [packed campaign generator](../game/packed_campaign.gd) and [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) to build and verify layouts. The [early slide fixture](../reference/design/slide-board-v1.json) remains historical.
