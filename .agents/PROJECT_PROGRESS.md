# Project progress

## 2026-12-16 — Campaign victory animation

All campaign clears use game/main.gd, victory_stars.gd and victory_reward.gd. The three stars celebrate completion. Only compare the same player's pre-clear rank with a fresh confirmed your_rank. Commit inventory before animation, then reveal the badge on arrival or dismissal. Godot 4.7.2 isolated tools/leaderboard/verify_win_motion.gd passed 11 checks. Stage 25 screenshot uses simulated rank data. No live account writes, device FPS measurement or Android rebuild.

## 2026-12-16 — Offline rank snapshots

Store verified account-scoped rank snapshots in the encrypted identity store. Read the local campaign first, replay eligible clears in order with existing throttling and refresh ranks on verification and after synchronization. Victory shows previous rank until confirmed. Apps Script validates cached row hints and falls back to search. No schema change.

Isolated Godot 4.7.2 tools/leaderboard checks passed: verify_offline_campaign (28), verify_rank_cache (10), verify_rank_card (18), verify_account_sign_out and verify_account_deletion. Node verify_row_cache.mjs passed. Local only. No deployment, device or production latency measurement.

## 2026-12-16 — Post-1.42 source changes

Hint and Shuffle only. Convert legacy slots 0 and 2 and their ad masks. A campaign victory grants one randomly selected charge. A labeled Ad +1 tap requests the sample ad directly. Preserve one claim per tool per attempt and the no-fill fallback. Update dialog follows the regular popup with dark text. Seasonal startup and home share matching music with 95% holiday artwork during configured dates.

Godot 4.7.2 isolated CAMPAIGN_TOOL_ADS_OK, FRESH_OPENING_SAVE_OK, TOOL_GLOW_OK (21), update prompt and HOME_MUSIC_OK passed. No device playback, rebuild or upload.

## 2026-12-16 — 1.42 (46) Closed Testing

Signed APK and AAB saved in builds/android. Bundletool validation, previous signer match, APK v2/v3, alignment, 707 asset CRCs and both sample ad IDs passed. No upload.

Godot 4.7.2 isolated checks passed: CAMPAIGN_TOOL_ADS_OK and TOOL_GLOW_OK (30 checks). On Next after each tenth victory, show a ready sample interstitial or continue without blocking. Android playback and live account readiness remain unverified.

## 2026-12-16 — Stage breaks and tool eligibility

Source after 1.41. Preload a Google sample interstitial during every tenth campaign victory. Only Next Stage shows a ready ad. Skip missing inventory and release on close or failure. Reward eligibility pulses orange at zero. Godot verify_campaign_tool_ads.gd passed mocked events and 1–200 cadence, verify_tool_reward_glow.gd passed 24 checks. Java compilation and sample allowlist passed. No new APK or device playback.

## 2026-12-16 — Local Closed 1.41 (45)

Godot 4.7.2 headless, isolated Main scene entry, starting seed 49127, stages 60/70/75/80/90 and 100–200. Revision 55 uses structural screening before greedy simulation from 75. 106/106 playable within 3000 ms with complete routes, worst 2925 ms (167). Revision 54 had 48 over budget. Runs overlapped other tasks and 45 final seeds differed. See builds/android/Godot-1.41-106-stages.csv. Isolated verify_fresh_opening_save.gd -- 54 75 passed. No handset results.

Local APK and Closed AAB in builds/android passed Bundletool validation, signer continuity, v2/v3, alignment, closed-test APK scan and parity for 705 game assets. Image budget reported 11 oversized sources including game/art/marmota-world.png. No upload.

## 2026-12-16 — Extended tail audit

Seed 49127, tools/check_mixed_routes.gd, stages 1–200: 200 full replays, then retested 22, 25, 128, 142 and 172 after tightening retries. Combined straight clears 5021 to 413. Stage 128 retains 11. Isolated desktop verify_fresh_opening_save.gd -- 53 passed 60/70/75/80/90. Desktop entry precheck stage 80 took 3528 ms (seed 8938377617958207586). No physical Android device detected. Hold 1.41 pending timing and save validation.

## 2026-12-16 — Mixed campaign routes, revision 54

Godot 4.7.2 headless, tools/check_mixed_routes.gd -- 49127 1 120. All 120 full boards cleared on a verified route. Rechecked the five boards above 18 straight tail clears after adding bounded retries (75, 95, 98, 109, 113). Pooled straight clears after the first third fell from 2584 to 259. Fixed stage 70 opening with 128 tail seeds yielded 106 distinct last-third command sequences before stripe retries. Isolated tools/verify_fresh_opening_save.gd -- 53 70 passed old progress, replay and out-of-order hints. No device timing or human win-rate evidence.

## 2026-12-14 — Local Closed 1.40 (44)

builds/android/IHaveAMarmota-1.40-44.apk and IHaveAMarmota-1.40-Closed-44.aab passed signature continuity, alignment, Bundletool, closed-test verifier, sample-only scans and 705 matching assets. No changed compiled game scripts vs 1.39. CAMPAIGN_TOOL_ADS_OK passed. No upload. No physical device detected.

## 2026-12-14 — 1.39 isolated Android retest

Fresh API 35 install of unchanged 43 reached home and UMP permitted. Previous early OnDestroy triggered Godot self-termination before ads. OS trigger unconfirmed, no reproduction. Isolated re-signed copy replaced only startup scene routing to start stage 1 without Sheets, with zero charges. Sparse pack warned about deliberately absent Startup.tscn.remap in probe only. Native sample ready/shown/earned/closed 3/3, amounts 1, masks 1/3/7, repeat blocked after spend, stage 2 mask/bonus 0. CAMPAIGN_TOOL_ADS_OK passed. No physical device or Play release.

## 2026-12-14 — Cloudflare public verification

Deployed the standalone policy Worker. Public GET /policy and /app-ads.txt returned 200 with matching HTML and seller line. Google-adstxt user-agent check returned 200. AdMob still found no store match. Closed builds remain sample-only.

## 2026-12-14 — AdMob setup

AdMob confirmed one active rewarded unit on the original listing and no current Policy Center issues. Store link unavailable. 1.39 closed-test APK verification passed. Standalone site tests passed locally. See [AdMob runbook](GOOGLE_PLAY_AND_ADMOB.md).

## 2026-12-13 — Closed 1.39 (43)

Signed builds/android/IHaveAMarmota-1.39-43.apk and IHaveAMarmota-1.39-Closed-43.aab matched 1.38 signers. Bundletool, alignment, sample-only ID scans, closed-test verifier and 705 matching game assets passed. Updated stage_courier.gdc confirmed. Godot courier and mock campaign ads tests passed. No new device playback test or Play upload.

## 2026-12-13 — Courier grace after 1.38 export

Godot 4.7.2 isolated tools/verify_courier_pair.gd passed distribution, delays, 12 plans and live single-pair delivery. Source only, existing binaries unchanged.

## 2026-12-13 — Closed 1.38 (42)

API 35 isolated campaign probe showed Google's Test Ad, emitted ready → shown → earned → closed and logged PROBE_AFTER_CLOSE 1 1. Hint changed from 0 to 1. This probe uses a separate package and does not verify Play delivery.

Signed APK and AAB match 1.37 signers. Bundletool validation, closed-test APK checks, 680 matching game assets and API 35 upgrade/start passed. UMP returned permitted on the emulator. See [export sequence](GOOGLE_PLAY_AND_ADMOB.md#138-42-closed-testing--2026-12-13). No Play upload.

## 2026-12-13 · Android 1.37 Closed testing candidate

[Signed APK](../builds/android/IHaveAMarmota-1.37-41.apk) and [Closed AAB](../builds/android/IHaveAMarmota-1.37-Closed-41.aab) use code 41, com.sinproject.ihaveamarmota, min 24 / target 36. Godot 4.7.2 export includes revision 53 and courier pacing. Bundletool validation, AAB signature, APK v2/v3, alignment, both 1.36 signer comparisons and 679 matching game/imported files passed. Play updates, recovery and R8 mapping present. AdMob disabled. Android 15 read-only emulator retained install time over 1.36 and displayed offline home. No handset test or upload.

## 2026-12-13 · Revision 53

Godot 4.7.2 verify_filled_stages.gd vs -- 52, 29 stages × seeds 49127/49128. Reflected pairs 1300 to 539, mean greedy remaining 31.18% to 30.62%. All 58 replayed to empty. Stage 1000 seed 49127 fell 13.03 percentage points. Isolated verify_fresh_opening_save.gd -- 52 1 passed. Standalone desktop generation at 75/80/90 took 1.45–2.33s. Android unmeasured.

## 2026-12-13 · Revision 52

Godot verify_filled_stages.gd default vs -- 51, seeds 49127/49128, 29 stages. All 58 boards cleared by replay. Greedy remaining mean 44.04% to 31.18% (17 lower, 40 equal, 1 higher). Independent openings, not a sequential playthrough. Isolated verify_fresh_opening_save.gd -- 51 1 passed after clearing stale variant history on fallback.

## 2026-12-13 · Courier pacing

Godot 4.7.2 isolated tools/verify_courier_pair.gd passed timing, probability checks at 0/360/600/900 seconds, 12 delivery plans and live cancellation, insertion and restore. Android not tested.

## 2026-12-12 · Revision 51

Godot 4.7.2 verify_filled_stages.gd (default vs -- 50), 29 stages × seeds 49127 and 49128. All 58 new openings replayed to empty with 3/4/5 disjoint taps (39/9/10 boards). Mean remaining fraction across four greedy runs fell from 61.93% to 44.04%, with 16 increases. Isolated verify_fresh_opening_save.gd -- 50 80 passed. No device or player difficulty measurement.

## 2026-12-12 · First-time training

Godot 4.7.2 isolated tools/leaderboard/verify_offline_campaign.gd passed 23 checks including first-lesson restart, guest lesson persistence, registered zero-clear profile and offline reset into Stage 1. Live account sync and Android untested.

## 2026-12-12 · More Stage

Replaced numeric lookup with 5×4 pages and a 50-unit rounded watercolor panel. Godot desktop EN and zh_CN verified arrow navigation, locked and unlocked taps, page selection at 21 and 10000. See builds/browser-en.png and builds/browser-zh_CN.png.

## 2026-12-12 · Full campaign openings

Godot 4.7.2 tools/verify_filled_stages.gd passed 29 stages × seeds 49127 and 49128 including 10000 and 10001. Each board was full, even by symbol, had exactly one adjacent pair and replayed to zero. Isolated verify_fresh_opening_save.gd -- 49 90 passed. Rendered builds/full1.png and builds/full90.png at 432×769. Pressure targets remain approximate. Not a complete sweep or Android test.

## 2026-12-12 · Ambient Home and stage browser

Godot desktop 432×769 checked changing frames, ignored input on all 20 wallpapers and stopped processing when hidden. See builds/marmota-ambient.mp4. EN and zh_CN browser tests covered paging, locked and unlocked taps and stage 10000 lookup. See builds/browser-zh_CN.png. Android keyboard and touch untested.

## 2026-12-12 · Six-stage planet

StagePicker.tscn uses the AI-generated game/art/marmota-world.png without baked numbers. Godot desktop tested stage pages 1, 6, 7, 12, 13, 10000 and 10001 and animated arrivals from 1, 6 and 10000. Preview builds/marmota-map-stage7.png. Android and live rank sync untested.

## 2026-12-12 · Marmota Sleigh

tools/render_marmota_sleigh.py renders the 104 BPM arrangement for game/audio/marmot-morning.ogg. Godot 4.7.2 headless with audio enabled explicitly verified 147.69 s looping, Startup → Main player continuity and stage crossfade. Device listening pending. builds/marmota-world.png is concept art only.

## 2026-12-12 · Revision 49 pacing

Headless Godot paired checks for revisions 48 and 49 verified full routes on 363 boards per revision. Stages 1–8 used seeds 49127–49134, 9–300 and seven later probes used 49127. Equal-stage means for 1–300 in builds/marmota-rev48-49.csv dropped from 76.07% to 50.49% greedy leftovers. Stuck runs fell from 98.54% to 93.64%. These are solver proxies. Isolated verify_fresh_opening_save.gd -- 48 10 passed. No Android release.

## Courtesy tool refill

Godot 4.7.2 isolated headless tools/admob_demo/verify_campaign_tool_ads.gd passed CAMPAIGN_TOOL_ADS_OK for missing provider, deadlock Shuffle, load/show failure, cancellation, duplicate events, earned credit, Continue and Replay. Android API 35 read-only emulator ran the same checks through a Node wrapper in com.sinproject.ihaveamarmota.refillqa with online sync disabled. Logcat reported REFILL_ANDROID 53 checks, failed 0 and CAMPAIGN_TOOL_ADS_OK. Simulated provider only. Physical phone and live ad delivery unverified.

## Pause actions

Pause, recovery and loss use the borderless watercolor background in game/art/misty-hills-dialog.res, title sprigs where space permits and softly raised controls. Godot 4.7.2 desktop rendered EN and zh_CN at 432 × 769 with 3, 4 and 2 controls respectively using staged recovery states. Resume, restart confirmation and Home passed. Android and ad playback were not exercised.

Godot 4.7.2 desktop Stage 1 verified the three circular controls in English and Simplified Chinese, Resume dismissal, Restart confirmation and Home navigation. Screenshots in builds/pause-en.png and builds/pause-zh_CN.png. Android touch verification pending.

## Revision 48

Godot 4.7.2 checked planned pair counts through Stage 10001 and replayed 307 new boards (seed 49127, Stages 1–301, 999–1001 and 9999–10001). All 32 sampled recovery boards regenerated identically and offered 4–12 visible pairs. Isolated verify_fresh_opening_save.gd -- 47 10 passed. Pair counts describe the retained solution workload, not measured player success.

## Revision 47

Godot 4.7.2 headless, seeds 49127–49134, four Solver.dead_end_tiles scans per opening. Mean remaining percentages for Stages 1–8 were 39.01, 46.28, 55.78, 70.17, 73.13, 74.82, 74.90, 75.00. Previous Stage 1 averaged 79.74. Replayed Stage 1–300, 301, 1000 and 10000 at seed 49127 and matched regenerated rows. Retested affected Stages 5–8 after varying repeated full-board candidates. Isolated verify_fresh_opening_save.gd -- 45 1 passed. Android timing and human outcomes remain unmeasured.

## Android 1.36 Closed testing candidate · 2026-12-11

- [Signed APK](../builds/android/IHaveAMarmota-1.36-40.apk) and [signed Closed testing AAB](../builds/android/IHaveAMarmota-1.36-Closed-40.aab) use version `1.36`, code `40`, package `com.sinproject.ihaveamarmota`, min SDK 24 and target SDK 36. APK v2/v3 signatures, alignment, Bundletool, APK signing continuity with 1.35 and AAB upload signing continuity with 1.34 passed.
- Both distributions contain 579 identical game files, including all 83 revision 46 catalogs. The courier, board, Shuffle and Main scripts match the verified 1.35 honey-jar fix. The AAB retains the Play update bridge, recovery rules and R8 mapping. Ads are disabled. Play Console upload remains with the owner.
- The signed 1.36 APK installed in place over 1.35 on the Android 15 emulator. The original installation timestamp was retained and the updated Android activity launched successfully. Physical handset verification remains open.

## Courier delivery after off-route moves · 2026-12-11

- [Screenshot regression](../tools/verify_courier_screenshot.gd) reconstructs a 96-tile Stage 1 board and the honey-jar offer. The previous planner returned no placement when its bounded search could not prove a full clear from the current board. The countdown ended with 96 tiles.
- [Courier placement](../game/courier_delivery.gd) retains full clear proofs when available. Its fallback stores and validates a matching move that removes only the two added tiles and restores the exact prior board. The fallback ranks direct matches and nearby duplicates, and preserves the pre-delivery Hint routes. Three screenshot seeds reached 98 tiles with zero direct taps for the new pair. The live Godot countdown check confirmed both green highlights.
- The isolated Android 15 screenshot check confirmed 96→98 tiles and two green highlights after the burst. Version `1.35` (39) [signed APK](../builds/android/IHaveAMarmota-1.35-39.apk) has matching game scripts and the same direct-install certificate as 1.34. It passed the in-place emulator update and launch. [Android regression log](../builds/android/courier-qa/android15-screenshot.log)

## Android 1.34 Closed testing candidate · 2026-12-11

- The [signed APK](../builds/android/IHaveAMarmota-1.34-38.apk) and [signed Closed testing AAB](../builds/android/IHaveAMarmota-1.34-Closed-38.aab) use version `1.34`, code `38`, package `com.sinproject.ihaveamarmota` and target SDK 36. The AAB was exported from the archived 1.34 snapshot. Both packages have 579 identical game files, including all 83 revision 46 catalogs and the final 15 stages. Bundletool, 16 KB alignment, release signatures and continuity with the 1.33 signers passed local checks.
- The [Android 15 upgrade test](../builds/android/courier-qa/android15-1.34-closed-upgrade.log) played to Training 2 on the signed 1.33 APK, installed the signed 1.34 APK in place, and verified the original installation time and byte-identical progress, initialization and preference files. Continue reopened the same Training 2 board and normal play advanced to Training 3. The owner will upload the AAB to Closed testing.

## Android 1.34 courier fix · 2026-12-11

- [Signed APK](../builds/android/IHaveAMarmota-1.34-38.apk), version `1.34`, code `38`, package `com.sinproject.ihaveamarmota`. The APK matches 1.33's direct-install signer, passed v2/v3 and ZIP alignment, retains the recovery allowlist and Play update bridge, and installs and launches in place over 1.33 on the isolated Android 15 emulator. No Play release was submitted.
- In the isolated Android QA package, the actual campaign Shuffle button retained both delivered tiles without restoring the expired green glow. Reload restored the exact shuffled board and Hint route. The release APK contains identical bytecode for the five scripts used by this check. [Android gate](../builds/android/courier-qa/android15-release-gate.log)

## Single-pair courier delivery · 2026-12-11

- [Courier](../game/stage_courier.gd) shows two copies of the same symbol and [placement](../game/courier_delivery.gd) inserts those two tiles after the countdown and burst. Two empty slots are sufficient when a clear route can be verified. Placement ranks fewer direct tap matches first, then fewer drag shortcuts and nearby duplicates. A clear during the countdown cancels the delivery.
- [Godot verification](../tools/verify_courier_pair.gd) passed 12 seeded placement cases across Stages 1, 70, 80 and 90, the two-slot fallback, countdown and cancellation, expiry of both green highlights, shuffle without renewed glow, and exact save reload.
- The isolated Android 15 package `com.sinproject.ihaveamarmota.courierqa` passed Stage 1 insertion, cancellation, two matching tiles, highlight expiration, Shuffle and save reload. [Android log](../builds/android/courier-qa/android15-single-pair.log)
- Compared compiled scripts in the signed 1.33 APK and the corrected test APK. The courier scripts differ; the shuffled-board generator is byte-identical. The current planner samples each candidate at most once when up to 12 slots are empty, and the Godot check now drives the actual Shuffle button after green glow expiry, checks both tiles survive the shuffle and restores the shuffled board from disk. On current campaign openings, 30 paired shuffle cases retained clear routes, and the comparison counted 37→31 adjacent matches, 43→31 visible matches and 382→343 same-symbol pairs at distance two. [Comparison log](../builds/android/courier-qa/shuffle-current.log)

## Two-pair courier delivery · 2026-12-11

- The interim four-tile build passed desktop and Android 15 tests before the user specified a single matching pair. Its saved deliveries remain readable under the [current behavior](#single-pair-courier-delivery--2026-12-11). [Interim Android log](../builds/android/courier-qa/android15-result.log)

## Final inherited stage coverage · 2026-12-11

- The [updated 300-stage report](../builds/android/stage-timing-qa/revision46-followup/stage-opening-coverage-1-300.csv) adds all 15 remaining targets to revision 46. The original 68 packaged catalogs are byte-identical. The new catalogs contain 26 Stage 1-derived designs and retain prior designs where needed to preserve verified route counts.
- [Paired same-seed comparisons](../builds/android/stage-timing-qa/revision46-followup/same-seed-derived-difficulty.csv) select the original opening used to screen each new design. Across the 15 stages, 24–36 moves differ in the first third of the replay. The [independent audit](../builds/android/stage-timing-qa/revision46-followup/independent-inherited.csv) cleared 59 recipes twice for the 15 stages and 313 recipes twice across all 83 targets. Stages 37, 70, 76 and 88 also passed revision 45 Continue and revision 46 Replay checks.
- The [Android 15 emulator run](../builds/android/stage-timing-qa/revision46-followup/android-revision46-followup-entries.log) logged 2,141–2,531 ms from the stage-picker button to a playable board on the updated 15 stages. All 111 revision 46 samples across the 83 targets were within three seconds. Physical handset timing remains open.

## Stage 1 inheritance on larger boards · 2026-12-11

- [Revision 46 catalogs](../game/openings_46/) reuse legal Stage 1 moves on the larger grid, then rebuild the rest of the route offline. The generator checks the first six inherited moves against the Stage 1 catalog before packing. It screens legal opening count, greedy stalls, direct-match streak, push depth and first-third route differences. Runtime picks a verified recipe by seed.
- [Stage-by-stage coverage](../builds/android/stage-timing-qa/revision46/stage-opening-coverage-1-300.csv) records the prior and current route counts, the paired difficulty measurements, independent clear-route replays, Android timing and any stages still using their previous generator. Each catalog's previous designs can be retained when replacing them would reduce its measured route variety.
- Revision 46 installs 68 inherited catalogs for the 83 target stages. The remaining 15 retain revision 45 because the screened candidates did not pass the combined route-variety and pressure checks. The [paired comparison](../builds/android/stage-timing-qa/revision46/same-seed-derived-difficulty.csv) uses the same seed for both revisions on each stage and selects a Stage 1-derived design on revision 46.
- The independent audit cleared all 254 recipes twice across the 68 catalogs for 508 replays. The catalogs contain 156 Stage 1-derived recipes. After removing reflections, face renaming and reordered moves, each updated stage has 2–8 verified routes, with 56 stages gaining options and none losing options against the two-pass revision 45 baseline audit. The paired comparisons changed 20–36 moves in the first third of the solution.
- Android 15 x86_64 SwiftShader tests measure from the actual stage-picker button signal until the board accepts input. All 114 samples at the relevant revision across the 83 target stages finished in 1,869–2,923 ms. The 96 revision 46 samples finished in 1,869–2,708 ms. Physical handset measurements remain open. Desktop save checks restored revision 45 and entered revision 46 on Replay for Stages 13, 43 and 300.

## Expanded openings and entry budget · 2026-12-11

- Revision 45 adds [expanded catalogs](../game/openings_45/) for Stage 1 and 78 of the 161 previously uncovered stages. Stage 1 keeps its first 15 designs and reaches 111 distinct first-third routes with 51 opening positions. Its nearest two designs differ in 15 of the first 20 moves after excluding reflections, face renaming and reordering. Godot cleared all 502 catalog entries under two independent seeds for 1,004 replays. The [coverage report](../builds/android/stage-timing-qa/revision45/stage-opening-coverage-1-300.csv) records the measured counts and the remaining 83 stages.
- The [offline generator](../tools/rebuild_campaign_openings.py) can transplant a Stage 1 prefix into a larger grid and build and screen its remainder. All five Stage 10 designs retain 20 translated moves from Stage 1 after adding one row. One Stage 28 design does the same after adding one column and two rows. The audit replays the translated route on the actual destination grid.
- The [same-seed comparison](../builds/android/stage-timing-qa/revision45/same-seed-difficulty-all.csv) tested all 162 changed stages at seed 49127. Stage 1 changed all first 20 moves. Its four greedy policies still stalled, with 80.42% to 78.75% tiles remaining and squared carry depth of 578 to 577. The 83 [cached fallback routes](../game/opening_fallbacks/) preserved the four measured difficulty metrics at that seed.
- Stages 1–300 now load a screened catalog, an existing recipe or an offline fallback. The [worker verifier](../tools/verify_opening_route_diversity.gd) cleared all 300 stages at seeds 7829167 and 17498251. The highest worker times were 417 ms and 32 ms. The [entry test](../builds/android/stage-timing-qa/revision45/entry-budget-final.csv) recorded 33 desktop samples on 11 representative stages at 1,779–2,281 ms from selection to playable. Android resource export included all 301 route files. Android handset timing remains unmeasured.
- The [save verifier](../tools/verify_fresh_opening_save.gd) restored played revisions 43 and 44, entered revision 45 on Replay, reopened the revision 45 board and skipped its previous opening pair when restarting with the same seed.

## Rebuilt campaign openings · 2026-12-11

- Revision 44 adds [stage-specific catalogs](../game/openings/) with 482 entries on 139 stages that passed the offline screen. Stages without a larger passing catalog keep their revision 43 generation. The [generator](../tools/rebuild_campaign_openings.py) creates geometric routes before assigning face groups. The [Godot screen](../tools/screen_campaign_openings.gd) compares direct-match streaks, carry depth and four greedy policies against each stage's revision 43 reference. The game loads one stage catalog and replays only the selected proof when opening the board.
- Stage 1 keeps 40 faces and offers 15 substantially different first-third routes and 13 distinct opening positions. The nearest two differ in 16 of 20 early moves after allowing reflections and reordered moves. All four greedy policies stalled on each candidate. The remaining-tile rate was 75.83–85.42% compared with 80.83% in revision 43. The direct-match streak ranged from 1 to 6 turns compared with 5. The squared carry-depth score was 508–662 compared with 534. The layouts expose more alternative branches. The simulator does not measure human difficulty or establish the requested +400% or +40% targets.
- The [save verifier](../tools/verify_fresh_opening_save.gd) replayed a saved revision 43 move, resumed a revision 44 board after recreating Main and proved that restarting skips the previous opening even when given the same seed. Godot completed 964 player-visible clears across the 482 catalog entries and independently replayed one revision 43 reference from each of the 300 stages. The [coverage CSV](../builds/android/stage-timing-qa/revision44/stage-opening-coverage-1-300.csv) distinguishes configured revision 43 options from measured revision 44 route counts. An isolated Android resource export contained all 139 catalogs. No signed APK or AAB was built for this change.

## Required Play update overlay · 2026-12-11

- [Play update prompt](../game/play_update_prompt.gd) blocks play on a positive Play Core result and offers only **Update now**. The Play Store app and web fallback use the same package listing for Closed and Open testing. Returning from the store leaves the overlay visible until the app process is replaced or restarted. A launch without a positive result proceeds normally.
- [Godot verification](../tools/verify_play_update_prompt.gd) passed 19 isolated checks covering a late result during play, Back, Escape, backdrop, blocked clicks on the underlying Play button, competing dialogs and both store routes. Play delivery remains unverified until a newer build is available to an eligible account on a device.

## Android 1.33 Closed testing candidate · 2026-12-11

- Version `1.33`, code `37`, package `com.sinproject.ihaveamarmota`. The [signed APK](../builds/android/IHaveAMarmota-1.33-37.apk) is 73,446,901 bytes. The [signed Closed testing AAB](../builds/android/IHaveAMarmota-1.33-Closed-37.aab) is 70,760,365 bytes. Both signing certificates match their 1.32 counterparts.
- Bundletool validated the AAB. The APK and AAB contain 309 identical game assets, including revision 43 opening variants and the latest Shuffle rules. APK v2/v3 signatures, 16 KB alignment, target SDK 36, the Play update bridge, recovery backup rules, R8 mapping and disabled ads passed verification. All 79 images passed the size budget.
- An offline Android 15 emulator advanced from Training 2 to Training 3 in 1.32. An in-place installation of 1.33 preserved the original install time and all three save-file checksums. Continue Training reopened the same six-tile Training 3 board in 1.33. Play Console upload remains with the user.

## Distinct routes in the first third · 2026-12-11

- The revision 42 baseline at seed 49127 had 15 first-third routes across Stages 1–300 after removing mirrors. Stages 75–300 shared one opening location and one first-three-move sequence. The two-seed [baseline audit](../tools/verify_opening_route_diversity.gd) replayed 600 complete boards.
- Revision 43 adds [190 stage-specific opening options on 125 stages](../game/campaign_opening_variants.gd). Every added option relocates the first pair and changes at least 96.88% of the sampled first-third moves after mirror alignment. The [selector](../tools/select_opening_route_variants.gd) bounds the average greedy remaining-tile difference to five percentage points. It also checks consecutive direct matches, alternate pairs and push depth. Each option cleared under two seeds.
- A desktop test restored a revision 42 Stage 10 save, restarted on a new design, reopened the encrypted revision 43 save and restarted again on a different design. The most varied audited stage has six designs including its original route. The remaining 175 stages keep their prior generators while more options are screened.

## Campaign Shuffle spacing and courier highlight · 2026-12-11

- [Campaign Shuffle](../game/puzzle_shuffle.gd) uses the current stage's guarded chain recipe and screens verified layouts by adjacent pairs, visible pairs, carry depth and near duplicates. The five targeted 39-pair cases retain their separate pressure screen. [Main](../game/main.gd) records the validated layout and route for new shuffles and retains the legacy replay branches.
- Godot verified 30 paired shuffle samples at Stages 1, 70, 80, 90 and 112. Observed adjacent matches fell from 23 to 20, visible matches from 29 to 20, and same-symbol pairs at distance two from 374 to 317. Total squared carry depth increased from 7,715 to 8,436. All 30 new layouts replayed to completion. An isolated Main scene also restored the exact shuffled board, seed, charge and Hint routes after a reload. [Shuffle comparison](../builds/android/stage-timing-qa/revision42/device-retest/shuffle-comparison.log)
- [Shuffle animation](../game/puzzle_board.gd) clears the courier's tile IDs and cancels the old highlight tween. Godot verified expiry before shuffle, interruption during a highlight and a fresh glow on a later delivery.

## Current-stage-only loading and legacy resume · 2026-12-11

- [Campaign loading](../game/main.gd) generates a fresh opening only when the player requests that stage. Clearing a stage stores the unlocked frontier without a completed board or predecessor difficulty profile. Startup may recover only the currently active uncached attempt; existing saves retain their own recorded seed, revision and generation parameters.
- The exact legacy recovery path schedules independent greedy runs and candidate evaluations in parallel and keeps proposal comparison in the original order. Godot Windows matched all 12 original revision 41 opening specifications across Stages 70, 80 and 90. Generation fell from 3,433–4,134 to 1,671–1,992 ms, 3,123–4,419 to 1,110–2,059 ms, and 2,561–3,061 to 1,328–1,510 ms, respectively.
- [Windows save and loading test](../tools/verify_stage_loading_cache.gd) passed Stages 1, 2, 3, 70, 80 and 90. Creating a new scene and selecting Continue restored the current attempt. Returning Home preserved the same Stage 90 board. Clearing saved the unlocked frontier and released the board. Selecting Stage 90 again generated a fresh seed on demand.
- Android 15 x86_64 SwiftShader verified the same encrypted revision 41 fixtures after upgrading the isolated QA package from code 6 to 9. Continue-to-playable times were 1,806, 1,891 and 1,853 ms for Stages 70, 80 and 90. All preserved the original board, progress and route, and all were playable when the curtain ended. Fresh openings took 1,924, 1,927 and 1,899 ms. Separate cold-start-to-Continue times were 4,100, 3,243 and 3,251 ms. Physical handset timing is pending. [Android log](../builds/android/stage-timing-qa/revision42/legacy-recovery/android15-result.log)
- [Startup](../game/startup.gd) reduced the fixed splash hold from 3,000 to 350 ms and still waits for the scene to load. The [Android verifier](../tools/verify_android_stage_timing.ps1) measures from an Android log marker before launching the process, then invokes the actual Continue signal. On Android 15 SwiftShader, code 10 restored each legacy fixture and then restored the current attempt after force-stop and after returning Home. First-upgrade cold launches took 19,317, 18,674 and 18,293 ms, while button-to-play took 1,927, 1,919 and 1,835 ms. This cold-launch definition includes process and renderer initialization. Physical handset timing remains pending. [Cold-launch log](../builds/android/stage-timing-qa/revision42/device-retest/emulator-cold-launch.log)

## Harder Shuffle with 39 pairs · 2026-12-11

- [Shuffle](../game/puzzle_shuffle.gd) screens layouts at exactly 39 pairs in Stages 112, 146, 148, 204 and 219. It preserves the original same-board shuffle's five-push pair count and squared push depth, then grades four greedy policies. The new receipt records the actual tile positions and verified route for fast Resume and Undo.
- The [paired verifier](../tools/verify_midgame_shuffle_pressure.gd) used opening seed 5427 and shuffle seeds 0, 1 and 2. First-policy stalls increased from 3/15 in 1.32 to 15/15. Mean remaining tiles across the four policies rose from 2.48% to 8.89%, and mean five-push pairs from 5.93 to 7.80. All 30 independently sampled shuffles also replayed to empty. First-policy stalls in that set increased from 15 to 23.
- The desktop Main scene restored a revision 39 legacy shuffle, used the new shuffle on both revision 39 and 42 attempts, rejected a repeated-tile receipt, and resumed the new results from encrypted saves. Undo became available after a move and stopped at the exact shuffled board. In concurrent Windows runs, initial Shuffle generation had a 3.84-second median and 8.44-second maximum. Android timing remains open.

## Pre-screened Stages 70, 80 and 90 · 2026-12-11

- Campaign revision 42 uses four [pre-screened opening templates](../game/campaign_pressure_overrides.gd) for each of Stages 70, 80 and 90. Each was captured from a revision 41 opening. The attempt seed chooses the template and assigns symbols. The renderer's four board orientations and the save's recorded revision remain in use.
- Godot 4.7.2 verified all 12 templates against their source traces and measured equality for direct matches, longest direct runs, sampled alternatives, carry depth and four greedy-policy outcomes. Separate seeds for each template varied the symbol assignment. The isolated revision 41 Stage 90 save restored the original board, proof, played move, tool counts and orientation without an opening cache.
- Windows headless generation took 3,433–4,134 → 7–9 ms at Stage 70, 3,123–4,419 → 6–10 ms at Stage 80 and 2,561–3,061 → 7–9 ms at Stage 90. On the real Main scene at 60 FPS the three boards were playable at curtain end after 1,787, 1,790 and 1,790 ms. Android handset timing is pending.
- Windows Mobile/D3D12 at 432 × 769 and 60 FPS confirmed normal fresh entry with no preparation dialog remaining at curtain end. Stages 70, 80 and 90 were playable in 1,790, 1,786 and 1,789 ms. The revision 41 versus 42 difficulty verifier passed at seed 49127 for all three stages.
- Android 15 x86_64 SwiftShader passed the isolated upgrade from fixture APK code 6 to timing APK code 7, using matching signatures and the `stageqa` package. New revision 42 openings for Stages 70, 80 and 90 were playable at curtain end in 1,889, 1,937 and 1,940 ms. Workers finished in 114, 117 and 139 ms. Revision 41 fixtures deliberately lacking an opening cache preserved original rows, moves, orientation, charges and proof, with first Continue in 6,659, 9,320 and 6,587 ms. A physical handset was unavailable. [Android log](../builds/android/stage-timing-qa/revision42/android15-result.log)

## Shorter direct-match runs on five stages · 2026-12-11

- Revision 41 updates the [screened openings](../game/campaign_pressure_overrides.gd) for Stages 112, 146, 148, 204 and 219. At seed 49127, all five decreased from 19 to 14 direct-match opportunities. The longest run dropped from 12 to 7 at Stage 112 and from 12 to 3 on the other four. All retain 15 pairs carried five or more times.
- The [paired verifier](../tools/verify_pressure_progression.gd) measured Stage 112 at 87.50% mean tiles remaining in both revisions. The other four decreased by 1.14–2.05 percentage points while retaining four greedy dead ends each. Their sampled alternative pairs fell from 25 to 21.
- Visible tap and drag replays at independent seed sources 61347023 and 92836107 cleared all five stages in both runs, 550 moves per run. Checks on Stages 1, 37, 128, 139 and 168 preserved the revision 40 metrics. The comparison CSV carries forward rows outside the five new stage checks.
- Follow-up checks passed 20 additional openings and 165 shuffle layouts on the five stages. Four encrypted desktop fixtures from revisions 39, 40 and 41 restored tile positions, saved moves, tool charges, Hint routes and the Undo boundary after Shuffle.
- Shuffle difficulty at 39 remaining pairs needs follow-up. A single greedy policy stalled on 3 of 15 sampled revision 39 shuffles and cleared all 15 revision 41 shuffles. Both sets retained a verified clear route. The signed 1.32 release contains revision 39, and device checks for revision 41 remain open.

## Campaign board orientation on replay · 2026-12-11

- [Board presentation](../game/puzzle_board.gd) maps between logical and displayed coordinates using the selected horizontal or vertical reflection. All four orientations keep the faces upright and map touch, hints, entrance effects and courier tiles to the displayed cells. The generator and solution search use the original logical board.
- [Campaign entry](../game/main.gd) selects one of four orientations for each new attempt and excludes the immediately preceding orientation when replaying the same stage. The encrypted save retains the chosen orientation and uses the original view for saves without the field.
- Godot 4.7.2 checked a tap and drag on each of the four views. The Stage 1 replay check confirmed a different view with the generator output intact. Reloading the encrypted save preserved the new view, one committed move and the remaining cells.
- Main scene checks exercised all four views at Stages 2, 20, 70, 80, 90, 112, 300 and 10000. Each view picked the expected logical tile and preserved the generated cells and solution. Stage 10000 retained its saved view after reloading.

## Difficulty follow-up against 1.32 · 2026-12-11

- Revision 40 adds [screened openings](../game/campaign_pressure_overrides.gd) for Stages 37, 128, 139 and 168. Stages 112, 146, 148, 204 and 219 retain 1.32 openings. Existing saves keep their recorded revision.
- The [paired verifier](../tools/verify_pressure_progression.gd) replayed both revisions at seed 49127 on all nine targets. Stage 37 held 10 pairs carried at least five times and raised greedy remaining tiles from 90.26% to 95.45%. Stage 128 reduced sampled alternatives from 25 to 24 and consecutive direct-match states from 12 to 6. Stages 139 and 168 increased greedy remaining tiles. All nine preserved grid, face count and pairs carried at least five times.
- The campaign replay verified all nine through normal tap and drag resolution with independent seed sources 7283419 and 4159721. Both runs cleared the nine boards in 957 moves each. Spot checks of Stages 1, 38 and 300 matched revision 39. The full CSV flags results carried forward from unchanged stages.

## Courier placement after countdown · 2026-12-11

- [Courier placement](../game/courier_delivery.gd) samples distinct pairs of empty cells. It prefers placements without an immediate tap clear and can use same-row or same-column openings when the preferred placement fails. Every committed pair has a replayable proof in the existing save receipt. A clear before expiry still cancels that delivery.
- Godot 4.7.2 verified countdown expiry and encrypted receipt replay with exactly two same-row openings. A separate integration case canceled the drop after a player clear. Stages 1, 20, 70, 80 and 90 each accepted four seeded placements after two moves.

## Android 1.32 Closed testing candidate · 2026-12-10

- Version `1.32`, code `36`, package `com.sinproject.ihaveamarmota`. The [signed APK](../builds/android/IHaveAMarmota-1.32-36.apk) is 73,348,418 bytes. The [signed Closed testing AAB](../builds/android/IHaveAMarmota-1.32-Closed-36.aab) is 70,666,321 bytes. Both certificates match their 1.31 counterparts.
- Bundletool validated the AAB. The universal APK and AAB contain 307 identical game assets, including the revision 39 campaign catalog. APK v2/v3 signatures, 16 KB alignment, the Play update bridge, recovery resources, R8 mapping and disabled ads passed verification.
- On a disposable offline Android 15 emulator, 1.31 completed Training 1 and entered Training 2. Installing 1.32 with `adb install -r` preserved the original install time and both save-file checksums. Continue Training reopened Training 2 of 3 in 1.32. Play Console upload remains with the user.

## Offline opening screening · 2026-12-10

- [Revision 39](../game/campaign_pressure.gd) selects an offline-screened opening on 53 stages. It assigns faces from the attempt seed and indexes the clear route once instead of screening greedy players during loading. Other stages use revision 38 generation. Existing attempts retain their recorded revision.
- The [paired verifier](../tools/verify_pressure_progression.gd) passed Stages 1–300 at seed 49127. It improved 52 of the 61 remaining targets, including 17 of 18 through Stage 100. Stage 1 kept 40 faces and 120 tiles, with 80.00% → 80.83% mean tiles remaining after four greedy runs. Twenty-six stages reduced sampled alternatives. Twenty-two yielded fewer proof pairs carried at least five times while retaining a peak of at least 20 pushes. Stage 37 and Stages 112, 128, 139, 146, 148, 168, 204 and 219 retain their prior layouts. Consecutive-stage and human difficulty multipliers remain unverified.
- The [visible-release verifier](../tools/verify_campaign.gd) cleared all 300 stages at seed source 3196147 in 30,855 moves, with the final 53 curated stages replayed at 3196147 and 794015. Each curated replay used 5,416 moves. Desktop cold entry, saved opening restore and next-stage preparation passed. Android timings remain open.
- Windows headless generation medians over three seeds were 756 → 2.2 ms for Stage 1 and 2,811 → 6.4 ms for Stage 94. The unchanged Stage 37 stayed near 990 ms. These timings cover board generation before UI animation.

## Balanced pressure and independent random replays · 2026-12-10

- [Revision 38](../game/campaign_pressure.gd) keeps the 40-face, 120-tile Stage 1. It screens alternative routes, reflections and new face assignments against revision 37's board for the same seed. The early campaign tests one additional reflection. Four greedy policies and a full clear proof gate the replacement. The generator reuses baseline scores when available and ends a candidate's greedy check when it can no longer pass.
- The [paired verifier](../tools/verify_pressure_progression.gd) passed Stages 1–300 at seed 49127. Of the 148 previously unchanged stages, 87 improved in sampled alternatives or mean remaining tiles, including 30 of the 48 at or before Stage 100. Across all stages, 171 improved on at least one measure, with no regression in those two measures. Mean remaining tiles rose from 79.32% to 82.63%.
- The [visible-release verifier](../tools/verify_campaign.gd) checked one independent seeded opening per stage with seed source 1748023. All 300 cleared through 30,855 moves. Desktop entry, save resume and next-stage preparation passed. Cold generation incurs extra screening work. Android timing and human difficulty percentages remain open.

## Matched-seed difficulty comparison · 2026-12-10

- [Revision 37](../game/campaign_pressure.gd) preserves the 40-face Stage 1 and the revision 36 palette and board-size schedules. New routes are compared with the same-seed revision 36 layout. Up to two alternate routes and one reshuffled face assignment are screened during background generation. Four greedy policies must retain or increase both the count of dead ends and the number of tiles left. A playable clear route is required before a board is displayed.
- Across eight matched seeds, Stage 1 averaged 2 → 1.375 alternate pairs and 69.53% → 74.17% remaining. Stage 2 averaged 3 → 2.125 and 59.22% → 71.41%. Stage 9 averaged 3 → 2.125 and 63.80% → 71.35%. Stages 2 and 9 also exceeded the revision 35 remaining-tile baselines of 68.85% and 66.77%. These figures measure the scripted policies and the sampled alternatives. [Per-stage comparison](../tools/verify_pressure_progression.gd)
- Seed 49127 passed paired checks for all 300 stages. None regressed in sampled alternatives, greedy dead-end count or remaining tiles. Of the 300, 37 reduced sampled alternatives, 150 increased remaining tiles, and 152 improved at least one of those two measures. Mean remaining tiles rose from 75.54% to 79.32%. Among Stages 2–300, 31 met the alternative-count target. Desktop scene entry, saved opening restore and next-stage preparation passed. Android timing and human playtesting remain open.

## Forty-face opening and early growth · 2026-12-10

- [Revision 36](../game/campaign_pressure.gd) opens with 40 faces and 120 tiles, adding one face per stage through Stage 11 and rejoining the earlier difficulty and face schedule at Stage 12. Active earlier attempts load their original revision.
- Across eight matched seeds and four greedy policies, Stage 1 moved from three to two sampled alternative pairs per board. Greedy runs that deadlocked rose from 30/32 to 32/32. Average remaining tiles rose from 62.6% to 69.5%. The proof still reaches a ten-push pair. Stage 2 and Stage 9 greedy samples showed that the shorter early palette does not produce a strictly monotonic difficulty curve.
- [Campaign replay](../tools/verify_campaign.gd) cleared all 300 stages in 30,855 moves and checked 101 alternate layouts. [Main scene verification](../tools/verify_stage_loading_cache.gd) passed stage entry, encrypted save resume, and next-stage preparation.

## Courier timing across campaign stages · 2026-12-10

- The [shared stage courier](../game/stage_courier.gd) starts at 20 seconds. Repeat waits start at 30 seconds and adjust within 20–40 seconds. The drop timer draws from 10, 11, 12, 13, 14, 15 and 16 seconds, retaining the existing weighting toward shorter timers as the stage continues.
- Godot 4.7.2 passed 33 timing and integration checks. All seven durations appeared in 10,000 seeded draws at both early and late stage times. The checks also covered tool waits, pause, cancellation and the repeat bounds.

## Expanded Christmas soundtrack and music default · 2026-12-10

- [Snowglobe Lullaby](../game/audio/snowglobe-lullaby.ogg) layers a slow 6/8 flute melody over plucked strings and handbells. [Tinsel Street Parade](../game/audio/tinsel-street-parade.ogg) uses muted trumpet, piano, percussion and sleigh bells. Both [original renders](../tools/generate_seasonal_campaign_music.py) are 24 kHz stereo Ogg Vorbis and total 888,990 bytes.
- The [Christmas playlist](../game/campaign_music.gd) now shuffles four holiday and six regular tracks, with a holiday track first and each track played once per round. An old eight-track Christmas order resets at the next load. [Settings](../game/settings_menu.gd) defaults music to 6/10, 1.5 dB above the former 5/10 default. The existing volume scale and loaded preferences still apply.
- Both files decoded with peaks below 0.51 and RMS matching the previous seasonal mix. Godot 4.7.2 passed 112 checks covering dates, shuffle order, playback, crossfades, saved mute, effect preferences and automatic advance from a track's end. Android listening and packaging remain open.

## Android stage loading QA · 2026-12-10

- The rev. 35 device-test APK was re-exported with separate boot, worker, board, curtain and playable timestamps. Godot check-only and APK signature/package verification passed. After reconnect attempts, neither Windows Plug and Play nor ADB listed a physical Android device, so the handset run is pending. No app was installed during this connection attempt.
- The isolated QA package `com.sinproject.ihaveamarmota.stageqa` uses two matching-signer APKs. The first writes three schema-33 fixtures on Android with the system keystore. The upgraded package restores the three fixtures through the normal Startup and Continue flow, then remakes each stage. The fixture contains the original opening, proof and three recorded moves. Retail package data and online services are outside this harness. [Android verifier](../tools/verify_android_stage_timing.ps1)
- The initial Android 15 x86_64 run used four emulator CPUs and SwiftShader. New Stages 70, 80 and 90 were ready at curtain end in `1840, 1964, 1978` ms. First legacy Continue took `5910, 10651, 11106` ms with the curtain ending in `1792, 1770, 1797` ms. The board, route, progress and encrypted snapshot checks passed for all three. A physical Android device was not available to ADB.
- The follow-up removed repeated visibility scans and let the bounded candidate batches use the regular worker queue. The same Android setup measured `1826, 4835, 5755` ms for first Continue and `1933, 1986, 1946` ms for new stages. All original board, route, live move and encrypted snapshot checks remained exact. The first Continue for Stages 80 and 90 still exceeded three seconds on this emulator. Six Windows fixed-seed revision 33 specifications also matched the prior fixtures.

## Guarded campaign progression through Stage 300 · 2026-12-10

- [Revision 35](../game/campaign_pressure.gd) uses precomputed proof routes and reuses each accepted route for Hint. Stage 1 starts with 50 active faces. Stage 300 reaches 100 and completes all 77 remaining debuts. New Shuffle actions allow 220 tiles on the 13 × 17 grid. Historical replays retain their revision's Shuffle rules.
- [Campaign replay](../tools/verify_campaign.gd) passed all 300 stages, 30,855 clears and 101 alternate layouts. Stages 10000 and 10001 also passed. The [difficulty comparison](../tools/verify_campaign_difficulty.gd) passed 24 paired cases. Four Stage 1 seeds reduced alternate clears from 63 to 3 per board across 12 sampled states. Four Stage 100 seeds reduced the longest direct-match streak from 104 to 12. In a fixed-seed probe, the deepest pair first became playable after 10 pushes at Stage 1, 16 at Stage 75 and 22 at Stages 90 and 100 along the verified route.
- On Windows, Stage 1 generation and proof took 19 ms total across four seeds, down from 8,396 ms. Stage 100 took 28 ms across four seeds, down from 5,335 ms. [Main scene verification](../tools/verify_stage_loading_cache.gd) passed cold entry, encrypted resume, next-stage preparation and reset. [Shuffle verification](../tools/verify_chain_shuffle.gd) passed 704 boards. Saved shuffles restored exactly at revision 34 with 218 tiles and revision 35 with 220 tiles. Android timing and player testing remain open.

## New stage readiness during the maple reveal · 2026-12-10

- [Stage presentation](../game/main.gd) installs the board as soon as preparation completes, including during the reveal. [Board entrance](../game/puzzle_board.gd) uses the time remaining in the curtain. Symbol atlases are already preloaded by the board script. New openings validate and retry in the background, and independent opening candidates run in parallel with the original tie order.
- In a Windows Godot 4.7.2 headless run at 60 FPS, new Stages 1, 2, 3, 10, 19, 38, 56, 65, 70, 75, 80, 90, 250 and 10000 were playable in 1.773–1.804 seconds. A timed fixture completed generation during the reveal and installed the board at 1.236 seconds, before the curtain ended. Android device timing remains open.
- The [transition regression](../tools/verify_stage_transition_timing.gd) passed again with the final wave budget. In the delayed-preparation fixture, the board was installed at 1.226 seconds and the entrance wave finished by the end of the reveal.

## Legacy campaign save recovery · 2026-12-10

- [Startup](../game/startup.gd) reads the existing encrypted progress while the splash is visible and prepares only the active uncached legacy opening. [Stage recovery](../game/stages.gd) evaluates independent candidates in parallel, then selects them in original order with the same score and tie rules. [Resume](../game/main.gd) reuses that opening, replays saved actions, validates the original proof and writes the opening cache. A failed seeded replay leaves progress intact and offers Retry.
- The [upgrade verifier](../tools/verify_legacy_stage_upgrade.gd) starts the real Startup scene using isolated encrypted revision 33 fixtures with three committed moves and no opening cache. With seed `49127`, Stages 1, 2, 3, 70, 80 and 90 were playable `1777, 1776, 1778, 1785, 1777, 1804` ms after immediate Continue. All six matched the original opening, route, live cells, move history and tool counts. The headless Windows 60 FPS run excludes Android and measures splash separately.
- Sequential and parallel generation also produced identical solvable specifications for one sampled stage each in revisions 22–33, including Stages 105 and 110. The offline campaign regression passed 17 checks.

## Compact campaign board growth · 2026-12-10

- [Campaign revision 34](../game/stages.gd) grows from 10 × 12 to 13 × 17 by Stage 75. Each milestone adds one row or column, 9–10 stages apart. The largest board opens with 220 tiles and one corner empty. The complete schedule is in the [campaign rules](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation).
- Godot 4.7.2 replayed 7,521 clear commands across 90 boards, covering every Stage 1–75 opening, Stages 76, 100, 167 and 10001, and alternate seeds at the growth milestones and two later stages. Verification checked even symbol counts, reserved pairs, an adjacent opening and drag commands reachable through the normal drop rules. [Campaign verifier](../tools/verify_campaign.gd)
- The desktop Mobile render gave the Stage 75 board 97.9% of the viewport width at 432 × 769 and 360 × 800 pixels, with clear space for the header and tools. The shuffled board cleared in 109 moves. A revision 33 Stage 75 resume kept its 14 × 18 grid and 250 remaining tiles after the saved opening move. Android device testing is pending.

## Stage loading and maple transition · 2026-12-10

Historical baseline. [Current-stage-only loading](#current-stage-only-loading-and-legacy-resume--2026-12-11) replaced next-stage preparation.

- [Campaign loading](../game/main.gd) prepares one randomly seeded next stage after a victory using its predecessor's saved difficulty profile. It saves only the active opening and proof inside the existing encrypted progress envelope. Older saves can regenerate the same seeded opening. Reset invalidates the queued preparation and starts the existing training flow.
- The [maple curtain](../game/leaf_transition.gd) closes in 0.84 seconds, holds for 0.12 seconds and reveals in 0.80 seconds while leaves keep falling. Its real-time cutoff is 1.90 seconds. Slow generation keeps the preparation dialog available after reveal.
- Using seed `49127`, all six revision 33 opening specifications remained identical after optimizing move scans. Generation plus route indexing for Stages 1, 2, 3, 70, 80 and 90 went from `3117, 5138, 4897, 14960, 21360, 20515` ms to `1457, 3029, 3862, 8769, 11896, 12044` ms. Current revision 34 uses the compact campaign and recorded `1429, 234, 234, 627, 1289, 1448` ms for the same stages and seed. Android timing remains open.
- The [loading verifier](../tools/verify_stage_loading_cache.gd) exercised Main at 60 FPS in headless Godot 4.7.2 with an isolated desktop profile. The six first entries took 1.780–1.814 seconds until playable. Disk resume took 1.767–1.812 seconds. Simulated Stage 89 victory prepared Stage 90 in 1.177 seconds, and opening the prepared stage took 1.780 seconds. Reset invalidation and all 17 offline campaign checks passed.
- Three additional seeds (`0`, `19737`, `2147483647`) produced valid proofs for all 18 revision 34 samples and took 227–1364 ms for generation and route indexing. The first resume of a revision 33 save that lacks an opening cache still rebuilds that exact old board before storing the cache.

## Seasonal campaign music · 2026-12-10

- The [original score renderer](../tools/generate_seasonal_campaign_music.py) adds White Cedar Waltz and Sleighlight Shuffle for Christmas, and Lantern Courtyard and Spring Gate Procession for Lunar New Year. Four 24 kHz stereo Ogg Vorbis tracks total 1,477,944 bytes.
- [Campaign music](../game/campaign_music.gd) uses the same device dates as seasonal artwork. Each holiday adds its two tracks to the six regular tracks. Every holiday shuffle round begins with a seasonal song and plays all eight before repeating. Existing 1.35-second crossfades, pause and volume work with the expanded list. Home, Training and Stage Clear keep their existing tracks.
- Godot 4.7.2 Desktop passed `SEASONAL_MUSIC_QA checks=102 failures=0`: date boundaries, full shuffle rounds, saved and legacy orders, transition gains, pause, mute, playback and advance. All four files decoded and passed peak and sustained signal checks. `SEASONAL_MUSIC_ANDROID_PACK_OK tracks=4` verified the Android resource export. Signed packaging and Android listening remain pending.

## Faster maple stage transitions · 2026-12-10

This entry records the previous timing. See [current stage loading](#stage-loading-and-maple-transition--2026-12-10).

- The [maple curtain](../game/leaf_transition.gd) closes in 0.68 seconds, holds briefly at full cover, and reveals in 0.63 seconds. A real-time clock targets a 1.5-second limit. Cold generation continues in the background with a preparation dialog after the curtain. Same-session Continue uses the current generated stage data, and the 0.64-second board entrance can run during reveal.
- Godot 4.7.2 Windows Mobile/D3D12 measured 1.398–1.406 seconds of curtain time through Training, Stage 1 entry, Continue, Restart, Stage 75 entry, and Home. Same-session Continue installed the board in 1.400 seconds. Cold Stage 75 installed in 18.660 seconds while the curtain exited in 1.400 seconds. The [timing verifier](../tools/verify_stage_transition_timing.gd) uses an isolated profile. Android device timing and packaging remain open.

## Android 1.31 Closed testing candidate · 2026-12-08

- Version `1.31`, code `35`, package `com.sinproject.ihaveamarmota`. The [signed APK](../builds/android/IHaveAMarmota-1.31-35.apk) is 70,651,343 bytes. The [signed AAB](../builds/android/IHaveAMarmota-1.31-Closed-35.aab) is 68,169,152 bytes. Both signatures match 1.30. Bundletool, APK v2/v3, Android API 24–36 and 16 KB alignment checks passed.
- Both archives include the latest courier timing, 26 expansion faces, the random name suggestion, two holiday stage backgrounds and campaign revision 33. `RELEASE_CONTENT_OK` verified seven changed scripts, the imported face atlas, all 12 seasonal images, R8, the Play update bridge and backup resources. `ADMOB_APK_OK mode=disabled` passed.
- An offline Android 15 emulator played 1.30 through Training 1, then installed the signed 1.31 APK using `pm install -r`. The original install timestamp and saved file SHA-256 were identical after installation. Continue Training opened Training 2 of 3. Play Console upload is pending user action.

## Planning difficulty and returning faces · 2026-12-08

- Revision 33 adds one kiwi pair and one watermelon pair from the existing early fruit atlas. Stage 1 keeps its 120-tile board and grows from 48 to 50 kinds.
- The generator targets one third as many alternative clearable pairs at 12 evenly spaced positions along a verified route. Each candidate preserves the five-push pair count, at least 95% of the carried distance, and the revision 32 ceiling on direct matches and consecutive direct-clear opportunities. [Generation rules and exact check commands](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation).
- For seeds 0 and 49127, Stage 1 fell from 88 to 63 alternatives, Stage 7 from 126 to 91 and Stage 50 from 164 to 110. An isolated Main scene restored revisions 32 and 33 after one Stage 1 move and loaded distinct textures for kiwi and watermelon. The offline campaign check passed 17 checks. Threefold difficulty and Android gameplay remain unverified.
- The randomized first-match scan on seed 49127 cleared Stages 1, 7 and 15 in 9 of 36 revision 32 runs and 3 of 36 revision 33 runs. This is a threefold reduction in success for that policy and sample. Run the difficulty verifier with `-- --planning-strategy` to reproduce it.
- `PLANNING_OK` verified 28 boards across 14 stages. In the same-seed comparison, 18 boards had fewer alternatives and 10 held. The Stage 75, 76 and 166 samples kept the existing layout. The general opening verifier passed 272 moves and four alternate layouts across Stages 1–4.

## Shorter courier waits and countdowns · 2026-12-08

- [StageCourier](../game/stage_courier.gd) starts at 30 seconds, with one second added per clear before the first appearance. Repeat waits start at 40 seconds and carry their adjusted value between passes. Every ten active seconds subtracts one second and each clear after the first appearance adds one second, bounded to 30–60. Hint, Undo and Shuffle restart only the current wait at 10 seconds, with later adjustments still applied. Pause freezes both clocks.
- Drop countdowns are 10, 12, 13, 14, 15, 16 or 20 seconds. Their probabilities shift continuously from the start through the first six minutes of active stage play. The first distribution favors 16 or 20 seconds (60% combined), while at six minutes 10, 12 or 13 seconds have a combined 77% chance. Clearing a pair cancels the pending drop while preserving the stage time used for future draws.
- Godot 4.7.2 passed `COURIER_CLOCK_QA checks=33 failures=0` and 10,000 seeded countdown draws. The checks cover repeat bounds and carryover, pause, all tool entry points, cancellation, the allowed countdowns and the shift toward shorter durations.

## Expanded campaign palette · 2026-12-08

- Revision 32 adds six new pairs at Stage 1, two at Stage 2 and one at each Stage 3–20. Stage 1 grows from 42 to 48 kinds. Stage 20 has 98 kinds and retains all 26 new faces in later play. Existing attempts replay under the original generation revision.
- [The runtime atlas](../game/art/campaign-expansion-symbols.png) stores 26 original 64 × 64 sprites in 182,986 bytes. The [two reserve designs](../reference/art/campaign-expansion-spares.png) are excluded from Android exports. ImageGen masters are `20d1bc40-2fca-4c0a-9351-0f97bb82799d` and `38ef2583-ff52-4822-94e1-7a68d01add04`. The six reaction designs use original cartoon objects.
- Godot verified complete routes and unchanged carry depth for 27 sample stages covering all 1–20 debuts and the 104-pair and 14 × 18 limits. Same-seed Stage 1 non-witness same-symbol combinations fell from 112 to 56. Visible opportunities along those saved routes matched revision 31. The general verifier replayed 272 moves across four stages, and the Main scene restored a revision 31 attempt with its saved move. The atlas passed the image budget and is included in 1.31.

## Adjacent-stage combo curve · 2026-12-08

- Revision 31 compares each candidate's visible pairs per clear and longest consecutive direct-match run against the previous stage. The 1.4 target is applied to both metrics as a reciprocal. It keeps the previous revision's five-push pair floor and uses a verified candidate when the target cannot be met. Continue preserves the reference with the original seed and moves.
- In Godot 4.7.2, the new 14 × 18 layout at Stage 75 reduced the two seeded samples from 138 and 115 direct opportunities to 3 each, and the longest runs from 50 and 40 steps to 1 each. Stage 74 had 37 opportunities and a 9-step run per seed. Stage 76 held at 3 opportunities and a 1-step run. The game still allows dead ends away from the verified route.
- `COMBO_CURVE_OK` replayed 30 openings across Stages 1–8, 29–31 and 73–76 at seeds 0 and 49127. Stage 1–8 direct opportunities were 37, 9, 6, 2, 2, 2, 2 and 2 per seed. Every sample cleared. The general campaign smoke test also replayed four fresh openings and four alternate layouts.
- The isolated Main scene restored Stage 75 in revisions 30 and 31 with the saved move. Revision 31 also retained the prior-stage reference. The offline campaign check passed 17 checks. Human difficulty, the 40% target across the campaign, and Android runtime remain unverified.

## Guest registration name suggestions · 2026-12-08

- The guest registration modal in [main.gd](../game/main.gd) fills the editable field on first open with one of 100 unique English stems and a random number from 1000 to 9999. The field preserves the player's draft across retries. Only manual confirmation starts the existing registration flow.
- Godot 4.7.2 reported `REGISTRATION_NAME_QA checks=112 failures=0` in an isolated profile with the online endpoint disabled. The checks covered all stems, tutorial completion, confirmation, edits, retries, cleared drafts and the existing sign-in path. Included in 1.31.

## Fewer direct campaign matches · 2026-12-08

- Campaign generation revision 30 ranks verified layouts by visible straight-line match opportunities after each planned clear. Candidates must preserve the revision 29 count of pairs carried at least five times and avoid lengthening runs of consecutive steps with a direct match. Revision 29 is the same-seed fallback. Move rules and the ability to reach a dead end on another route are unchanged.
- [Shared campaign rules](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation) describe the comparison command. Godot 4.7.2 reported `COMBO_GUARD_OK boards=18 direct=(4421, 875)` across stages 1, 2, 3, 4, 7, 10, 20, 50 and 75 at seeds 0 and 49127. Stage 1 went from 80 to 37 opportunities and from 25 to 9 consecutive steps with an opportunity in both seeds.
- The isolated Main scene restored an in-progress Stage 1 with its original seed and saved move under revisions 29 and 30. `OFFLINE_CAMPAIGN_OK checks=17` passed. The 10× player difficulty and 40% per-stage increases remain unverified.

## Courier wait carries between passes · 2026-12-08

- [StageCourier](../game/stage_courier.gd) starts the first wait at 40 seconds. A clear adds one second to the current wait. Repeats start at 50 seconds, decrease by one second per ten seconds of active stage play and increase by one second per clear after the first appearance. The repeat interval carries across passes and clamps to 30–70 seconds.
- Hint, Undo and Shuffle cancel any pending drop and start a one-time 20-second wait that still responds to active-play reductions and matches. The repeat interval continues independently. Pause holds both the appearance clock and the drop countdown. The 10/15/20/25-second drop selection and its visual effects remain as in 1.30.
- Godot 4.7.2 clean import and `COURIER_CLOCK_QA checks=27 failures=0` verified this timing before the [shorter courier waits](#shorter-courier-waits-and-countdowns--2026-12-08) replaced it.

## Seasonal stage backgrounds · 2026-12-08

- The dated Christmas and Lunar New Year stage illustrations replace the standalone ornaments. `game/holiday_stage_decor.gd` loads the selected JPEG as a full-rect, input-transparent layer behind the board, labels and controls. Home and Training use their own art. Expired or missing files fall back to the regular playfield.
- The two 630 × 1121 JPEGs total 165,976 bytes. Godot 4.7.2 Mobile/D3D12 passed `STAGE_BACKGROUND_QA checks=26 failures=0` at 432 × 769 and 360 × 800, including a 14 × 18 grid with unchanged cells and bounds. The 78-image budget passed. `STAGE_BACKDROP_PACK_OK backgrounds=2` confirmed both JPEGs in the Android resource export. Both signed 1.31 archives include the backgrounds.

## Android 1.30 Closed testing candidate · 2026-12-08

- Version `1.30`, code `34`, package `com.sinproject.ihaveamarmota`. The [signed APK](../builds/android/IHaveAMarmota-1.30-34.apk) is 70,277,820 bytes and the [signed AAB](../builds/android/IHaveAMarmota-1.30-Closed-34.aab) is 67,801,672 bytes. Both use the 1.29 signer. The bundle passed `bundletool validate`. The APK and bundled native libraries passed the 16 KB alignment checks.
- `RELEASE_CONTENT_OK` verified ten seasonal wallpapers, 12 audio resources, seven scripts, R8 and the Play update bridge in the two archives. `SEASONAL_QA` passed 32 checks on the clean build snapshot and all 76 runtime images passed the size budget. `ADMOB_APK_OK mode=disabled` verified the release configuration.
- The signed APK upgraded 1.29 on an Android 15 emulator with the same install timestamp and preserved music and sound volume settings. The Christmas Home and Settings screens opened. The offline test profile hit the connection prompt at stage entry. Play Console upload and online stage entry remain unverified.

## Christmas and Lunar New Year themes · 2026-12-08

- Five Santa marmot and five red Lunar New Year portraits use the device calendar. Christmas is active from 2026-12-08 to 2026-12-31 and Lunar New Year from 2027-01-01 to 2027-02-20, inclusive. Eligible launches choose from the active holiday 80% of the time and avoid the previous image. The loading screen hands its texture to Home.
- The 1.30 release used three matching stage ornaments. The current [stage backgrounds](#seasonal-stage-backgrounds--2026-12-08) replace them. The date checks refresh on launch, focus, stage entry, return to Home and every 30 seconds while the app is open. The [seasonal artwork record](../reference/art/wallpapers-portrait/seasonal-2026-27.md) owns the prompts and retirement path.
- Ten 450 × 800 JPEGs total 1,864,852 bytes. `SEASONAL_QA` passed 36 checks at both 432 × 769 and 360 × 800 and 32 checks from an Android resource ZIP. Checks cover date boundaries, 30,000 seeded draws, no repeats, imported art, and ornament clearance on a 14 × 18 board. `HOLIDAY_RETIREMENT_OK` verified that the same export opens Home with regular art after removal of all ten JPEGs. The signed 1.30 packages include both seasonal themes.

## Lossless media cleanup and Android size audit · 2026-12-08

- Cleared 96 files and 273,418,360 bytes of old builds, generated previews, retired media and stale cache from the project. The [archive manifest](../../.marmota-cleanup-2026-12-08/archive-manifest.json) identifies 65 recoverable files, three verified duplicate removals and 28 disposable generated files. The signed 1.28 and 1.29 APK and AAB pairs remain in `builds/android/`.
- Kept the original JPEG bytes for the settings and leaderboard background, maple transition, victory illustration and porcelain panel. Godot verified the same dimensions, RGB pixel hashes and mipmap state for all four in the exported ZIP. Active audio, wallpaper and title textures, localization files, campaign data and rules matched their previous packaged bytes. Preview resources are excluded by the Android presets.
- Matched unsigned Android exports for `com.sinproject.ihaveamarmota` version `1.29`, code `33`, measured 68,754,039 bytes before and 67,227,937 after. The ARM64-only candidate measured 41,392,040 bytes. The resource ZIP fell from 14,996,340 to 13,480,324 bytes. `ASSET_ARTWORK_OK assets=4`, `OFFLINE_CAMPAIGN_OK checks=17`, and the 66-image runtime budget passed. The signed 1.30 packages include the cleanup.

## Mahjong tile audio · 2026-12-08

- Original 24 kHz mono cues cover tile pickup (0.09 s), match contact (0.18 s), and Shuffle (3.40 s). Pickup and Shuffle share one voice. The collision file keeps its existing resource path. In-game pause and Sound effects volume apply to all three cues.
- Godot 4.7.2 passed `TILE_SOUND_RESULT checks=19 failures=0` in the desktop run, including mute, pause and resume, rapid pickups, commit timing, the real Shuffle button, and a mixed signal with headroom from every cue. The imported audio files total 43,717 bytes. Both 1.30 archives contain the cues. Android listening remains unverified.

## Faster Hint and turn guide · 2026-12-08

- [Hint](../game/puzzle_board.gd) runs the preview, group slide, final approach, collision, special celebration and camera return at 2× speed. Preview takes 0.575 seconds and camera return takes 0.23 seconds. The guide follows the resolved landing cell and partner, including turns, reversals and partners carried in the moving group. Gold marks the turn and contact, and mint traces the final approach.
- Godot 4.7.2 passed `HINT_FAST_RESULT checks=94 failures=0`, including all four directions, direct and turning paths, saved replay, tool cost, pause, and unchanged manual impact timing. Desktop Mobile/D3D12 captured the rightward slide, up and left turns, reversal and impact at 432 × 769. Included in 1.30. Android gameplay verification remains open.

## Stage entrance wave and courier landing · 2026-12-08

- [Board renderer](../game/puzzle_board.gd) reveals occupied rows from top to bottom in 1.40 seconds. The stage starts the wave after the maple transition, and Resume starts it on the current board. Picking up a tile or starting a tool finishes the wave immediately.
- A courier tile scales from 42% through a short overshoot to full size in 0.32 seconds. The four-second glow and star burst accompany the arrival. The [landing cue](../game/audio/courier-landing.wav) plays once after the pair enters the board and follows Sound effects volume and pause.
- Godot 4.7.2 passed `COURIER_TIMING_OK checks=92`, including the 14 × 18 wave budget, unchanged board cells, pause and Resume, audio playback and mute, and courier replay. Desktop Mobile/D3D12 captures at 432 × 769 show the Resume wave and courier landing. Included in 1.30. Android gameplay verification remains open.

## Adaptive courier waits in 1.30 · 2026-12-08

- [StageCourier](../game/stage_courier.gd) starts with an 80-second first wait. Repeat waits use 120 seconds minus 2 per 30 seconds of active stage play, clamped to 60 seconds. Reductions apply during an ongoing wait. A match restarts the wait from the current stage time. Pause freezes the stage clock.
- Drops select 10, 15, 20, or 25 seconds. The first drop after entering a stage or matching a pair gives 20 or 25 seconds a combined 80% chance. Later drops increase the shorter weights over six minutes from the first drop in that sequence. Green placement glow lasts four seconds.
- Godot 4.7.2 passed `COURIER_TIMING_OK checks=77`, including interval boundaries, a reduction during an active wait, 8,000 seeded countdown draws, four-second glow, and Hint, Undo and Shuffle cancellation. Included in 1.30. Android gameplay verification remains open.

## Courier timing and placement effects · 2026-12-07

- [StageCourier](../game/stage_courier.gd) waits 64 seconds for the first pass and 152 seconds between later passes. Clearing a pair or starting Hint, Undo, or Shuffle cancels a pending offer and restarts the applicable wait. Only a completed match resets the elapsed time used to weight the next countdown. Pausing freezes both timers.
- A drop samples fixed positions on either side of the countdown badge and chooses 10, 15, or 20 seconds. The 10-second chance rises from 20% at zero seconds without a match to 65% at 180 seconds. The final second is red and the burst still precedes delivery. Newly placed tiles emit stars and glow green for two seconds.
- Godot 4.7.2 passed `COURIER_TIMING_OK checks=63`, covering each countdown, 6,000 seeded drops, immediate tool cancellations, pause, and replayable placement. Desktop Mobile/D3D12 captures at 432 × 769 verify the star burst and persistent green rim. Android release packaging and Android testing for these changes are pending.

## Android 1.29 Closed testing candidate · 2026-12-07

- Version `1.29`, code `33`, package `com.sinproject.ihaveamarmota`. The [signed APK](../builds/android/IHaveAMarmota-1.29-33.apk) and [signed AAB](../builds/android/IHaveAMarmota-1.29-Closed-33.aab) passed signature checks with the 1.28 signer. `bundletool validate` and the Android 16 KB alignment checks passed.
- `ANDROID_RELEASE_UPGRADE_OK` confirmed that the signed APK upgraded the installed 1.28 package and opened Home on Android 15 while preserving the original install timestamp.
- `ANDROID_COURIER_OK checks=33 before=84 after_delivery=86 after_cancel=84` verified the carried pair, five-second drop, red final second, zero-second burst, and subsequent two-tile placement on the Android 15 emulator. The test also verified the solution and exact placement after save replay, plus offer cancellation when a pair cleared before expiry. The isolated offline test package matched the six compiled game scripts and courier atlas in both release archives.
- Physical-device courier testing and Play Console upload remain open.

## Deep campaign chains · 2026-12-07

- Revision 29 uses full-footprint templates for Stages 1–3 and selects the new 10 × 14 core on compatible later boards when it is larger than the previous core. The first three stages prioritize pairs carried at least five times, then the accumulated carried distance. Existing saves retain their generation revision.
- With seeds 0 and 49127, Stage 1 increased pairs first reachable after at least three carries from 20 to 21 per board, and carried distance from 394 to 420 cells. Pairs carried at least five times on the verified route remained at 21, up from 7 in revision 25. The same route metric rose from 4–7 to 21 at Stage 2, from 7 to 21 at Stage 3, and from 7–21 to 21 at Stage 7.
- The Stage 20 sample also rose from 7–21 to 21 pairs with at least five carries. `ENDLESS_OK stages=10 moves=775 alternate_layouts=10` and `OFFLINE_CAMPAIGN_OK checks=17` passed with the larger core enabled.
- Early availability measures the moves offered from each state on the verified route. It does not establish a lower bound across every possible route. Android timing and 10× player difficulty remain unverified.

## Campaign trap-pressure grading · 2026-12-07

- Revision 28 tests four deterministic candidates with four greedy policies. Later stages prefer more observed dead ends, then more tiles remaining across those dead ends. Stage 1 prioritizes carried-tile depth. Every selected route must replay to empty. Continue reuses the prepared board when the active stage has no attempt to restore.
- `TRAP_PRESSURE_OK comparisons=12 policy_results=[(30, 1322), (36, 1342)]` compared revisions 27 and 28 at Stages 1, 2, 3, 7, 20 and 75. Of 48 automated runs per revision, observed dead ends grew from 30 to 36. The two Stage 1 results were unchanged. The same four policies guide generation and measure these results.
- `ENDLESS_OK stages=10 moves=775 alternate_layouts=10` and `OFFLINE_CAMPAIGN_OK checks=17` passed. Run `tools/verify_campaign_difficulty.gd -- --trap-pressure` for the matched-seed audit. Android generation time, player difficulty, and the requested 10× and 40% targets remain unverified.

## Full-route campaign guarding · 2026-12-07

- Revision 27 extends cross-pair constraints through the complete planned route, including the outer bands. New Stage 1 openings prefer deeper recorded group moves before the greedy tie-breaker. At seeds 0 and 49127, the number of pairs carried at least five times changed from 21 and 7 to 21 and 21 against revision 26.
- The full-route audit compares first-visible matching options at every planned board state. In 10 layouts at Stages 1, 2, 7, 20 and 75, cross-pair opportunities fell from 294 to 0. The first 10 stages and 10 alternate layouts replayed to empty. The sampled number of carries for Stage 2 remained unchanged. These checks do not establish 10× perceived difficulty, a 40% gain every stage, or a higher universal dead-end rate.
- Revisions 22–26 remain accepted for saved attempts. `OFFLINE_CAMPAIGN_OK checks=17` passed. Run `tools/verify_campaign_shortcuts.gd -- --full-route` for the same-seed audit. Android packaging remains pending.

## Courier red alert · 2026-12-07

- The countdown border shifts from gold to orange before the badge turns red for the last second. At zero, a 0.28-second local spark burst plays before placement starts. Pause freezes both phases. Compact portrait layouts use a 39 px courier lane with 35 px mascot art and 27.69 px dropped tiles in the tested viewport.
- [CourierDelivery](../game/courier_delivery.gd) compares up to 16 seeded placements and prefers fewer first-drag clears involving the new tiles. Accepted placements still reject direct taps and require a complete replayable solution. Stages 1, 20 and 166 each yielded a verified placement with zero such first-drag stops in the sampled boards.
- `COURIER_OK checks=23 failures=0` and `COURIER_LAYOUT_OK sizes=3` passed in Godot 4.7.2. Desktop Mobile/D3D12 captures cover 360 × 640, 432 × 769 and 480 × 891. [Android 15 emulator results](#android-129-closed-testing-candidate--2026-12-07) cover the full drop and placement sequence.

## Responsive courier and countdown · 2026-12-07

- [StageCourier](../game/stage_courier.gd) sizes the mascot using its painted height and the available lane. Carried tiles sit ahead of its face. A compact cream badge displays the seconds and a draining ring that warms to amber at one second. The countdown stays above the tools and passes touch through.
- Godot 4.7.2 Mobile/D3D12 rendered the mascot and warning at 360 × 640, 432 × 769 and 480 × 891. `COURIER_LAYOUT_OK sizes=3` checked the lane bounds and tool separation. `COURIER_OK checks=20 failures=0` verified the drop, pause, clear, and replay behavior. Android device testing remains open.

## Courier pair drop · 2026-12-07

- Campaign courier passes can carry two identical tiles. They drop apart in the courier lane and show a pointer-transparent 5-second countdown. Clearing a pair during the warning fades the dropped tiles. Pause freezes the countdown. The compact layout reserves a 35-pixel lane above the tools.
- At expiry, [CourierDelivery](../game/courier_delivery.gd) checks random empty cells off the same row and column and rejects immediate taps on either tile. It commits the pair only after replaying a complete route with the current move rules. Receipts store the exact cells and route for save replay and Hint. A receipt is an Undo checkpoint. Failed searches fade the pair.
- The gardener, baker, and winter scout add 24 frames in a 98,734-byte shared atlas, with six [animated previews](../reference/art/marmota-courier/README.md#additional-couriers). The original courier stays in the rotation.
- Godot 4.7.2 passed `COURIER_OK checks=20 failures=0` and proved sample post-drop routes at Stages 1, 20, and 166. Drag preview, offline flow, and rewarded-tool regressions passed. Desktop Mobile/D3D12 rendered the carry and countdown at 432 × 769. Android device testing and packaging remain open.

## Expert campaign opening · 2026-12-07

- Campaign revision 26 raises the early guard-depth floor and grades four deterministic layouts. It checks the authored route before preferring greedy dead ends and then deeper group-drag dependencies. Stage 1 adds exactly one pair each of plum, persimmon, pomegranate, chestnut, pine sprig, and ginkgo leaf in the existing 120 cells. The six new faces occupy dependent pair slots.
- Same-seed Stage 1 replay at seeds 0 and 49127 increased pairs carried at least twice from 23 to 44. Pairs carried at least five times changed from 7 to 21 and 7 to 7. Stage 2 still showed 23 pairs carried at least twice and later samples can plateau. These are authored-route measurements. Tenfold player difficulty, a measured 40% increase per stage, and more dead ends across all seeds remain unverified.
- The campaign verifier cleared 10 stages and 10 alternate layouts. The prior revision remains selectable for saved attempts. Android timing, packaging, and player testing remain open.

## Android 1.28 Closed testing candidate · 2026-12-07

- The [signed Closed testing AAB](../builds/android/IHaveAMarmota-1.28-Closed-32.aab) and [signed APK](../builds/android/IHaveAMarmota-1.28-32.apk) use `com.sinproject.ihaveamarmota`, version `1.28` and code `32`. Both certificates match 1.27. Bundletool, APK v2/v3, API 24–36, 16 KB alignment, R8 mapping, Play update and backup metadata checks passed. Ads remain disabled.
- Both archives contain the same compiled campaign scripts and eight verified soundtrack resources. The three new arrangements match the clean-import resources byte for byte. The 69 runtime images passed the image budget. Reference artwork stayed outside the export snapshot.
- Android 15 installed the signed APK over version 1.27, retained its original installation timestamp, and reached Home offline. The QA profile requested a connection on Stage 1 entry. Android stage playback, phone listening and Play upload remain open.

## Softer campaign arrangements · 2026-12-07

- Replaced the three most recent campaign arrangements with Café Window (4/4 lounge jazz), Meadow Waltz (3/4 acoustic folk), and Paper Boats (6/8 ambient piano). They keep the three existing resource paths and playlist positions. The [current score renderer](../tools/render_campaign_arrangements.py) uses FluidSynth 2.6.3 and [GeneralUser GS 2.0.3](https://www.schristiancollins.com/generaluser.php). The app includes the rendered Ogg files.
- The three tracks total 1,135,869 bytes. Decoded RMS is within 0.01 dB across the set, with peaks between −6.11 and −4.80 dBFS and short end tapers. `ARRANGED_SOUNDTRACK checks=27 failures=0` verified that all three arrangements played through normal campaign entry and automatic progression. It also verified ten six-track shuffle rounds, saved order, gain overlap, mute, pause and the victory cue. Included in [Android 1.28](#android-128-closed-testing-candidate--2026-12-07). Android listening remains open.

## Chinese-instrument campaign soundtrack · 2026-12-07

- Added Spring Thunder (guzheng, tanggu and gong), Cloud Gate (erhu, sheng and bells), and Bamboo Current (dizi, pipa and clappers). The [original synthesis and score](../tools/generate_chinese_campaign_music.py) renders 1,311,601 bytes of stereo Ogg Vorbis for the three tracks. Timbre references are the Met's [zheng](https://www.metmuseum.org/art/collection/search/500623), [erhu](https://www.metmuseum.org/art/collection/search/500616), and [dizi](https://www.metmuseum.org/art/collection/search/505691).
- [Campaign music](../game/campaign_music.gd) deals one track from each six-song shuffled round. Revisiting a stage or reaching a track's ending deals the next song. A new round avoids repeating the previous round's last song. The remaining order and last track persist with local audio preferences. Existing crossfades, pause and victory routing still apply.
- Godot 4.7.2 imported the updated resources. `SHUFFLED_SOUNDTRACK checks=24 failures=0` verified ten complete randomized rounds, a saved partial round, corrupt preference recovery, continuous play inside one stage, and the earlier audio transitions. `CAMPAIGN_TOOL_ADS_OK` passed. Android listening and packaging remain open.

## Campaign soundtrack · 2026-12-07

- Added three original looping campaign tracks, Maple Dash, Shadow Trail, and Lantern Run, and the five-second Summit Clear cue. The [score renderer](../tools/generate_campaign_music.py) produces 1,144,857 bytes of stereo Ogg Vorbis across the four tracks.
- [Campaign music](../game/campaign_music.gd) chooses a different track from the previous campaign entry. Home and Training use Marmot Morning. The crossfade lasts 1.35 seconds for screen changes and 0.48 seconds into Stage Clear. The background music slider controls the full mix. Pause, application suspension, and fullscreen ads pause the same music controller.
- Godot 4.7.2 imported the resources. `CAMPAIGN_MUSIC checks=19 failures=0` covered signal, gain overlap, mute, pause and resume, compressed loop wrap, the final-pair result, a one-shot victory, entry into the next stage, restart, and track selection. `CAMPAIGN_TOOL_ADS_OK` passed. Android listening and packaging remain open.

## Diagonal pickup glaze · 2026-12-07

- The selected tile plays one 0.34-second diagonal glaze sweep beneath its symbol on pickup. It follows the dragged tile and stops on release or cancellation. This implements preview 01.
- Mouse and touch checks passed in `DRAG_RELEASE_PREVIEW_CHECK`, and `CAMPAIGN_TOOL_ADS_OK` passed. Godot rendered 13 desktop frames of the actual pickup. The existing Android release predates this effect.

## Opened-pair impact feedback · 2026-12-07

- A manual campaign slide can expose a pair of surviving tiles by removing a blocker. Matching that exact pair on the next committed manual move adds eight gold sparks at impact and reuses the soft two-note menu cue at the player's effects level. The effect is transient and does not affect rules, charges, or saved moves.
- `DRAG_RELEASE_PREVIEW_CHECK failures=0` covers mouse and touch opening the path, consuming it once, and expiring it after an unrelated clear. `CAMPAIGN_TOOL_ADS_OK` passed. Desktop rendering verified the burst. The signed 1.27 artifacts predate this change.

## Android 1.27 Closed testing candidate · 2026-12-07

- Built the [archived signed Play AAB](../../.marmota-cleanup-2026-12-08/archive/builds/android/IHaveAMarmota-1.27-Closed-31.aab) and [archived signed APK](../../.marmota-cleanup-2026-12-08/archive/builds/android/IHaveAMarmota-1.27-31.apk) for `com.sinproject.ihaveamarmota`, version 1.27, code 31. Both signatures match their 1.26 counterparts. Bundletool, APK v2/v3, 16 KB alignment, R8 mapping, and the Play update bridge passed.
- Both artifacts contain the updated drag behavior and black unavailable-ad notice. `ADMOB_APK_OK mode=disabled` confirmed the release ad configuration. Android 15 accepted the APK over code 30, preserved the original install timestamp, and showed Continue Stage 1 offline. Selecting Continue on this QA install without a cached signed-in identity prompted for a connection, so this run did not verify offline stage entry for a cached account.
- The owner will upload the AAB to Closed testing. Play processing and device delivery remain unverified.

## Drag release assist and preview consistency · 2026-12-05

- Campaign drag checks the nearest reachable stop, then reachable stops one and two cells away on both sides of the locked axis. Each candidate uses the existing four-direction scan. The last previewed partner is committed on lift. Lifting inside the pickup cell still cancels.
- `DRAG_RELEASE_PREVIEW_CHECK failures=0` covered mouse and touch, all four drag directions, both sides of a half-cell release, blockers, pickup cancellation, guided Training, and saved move replay. `CAMPAIGN_TOOL_ADS_OK` also passed. Included in Android 1.27.

## Black text for the unavailable-ad notice · 2026-12-05

- The toast label uses black text in English and Simplified Chinese. Godot validated both locales and passed `CAMPAIGN_TOOL_ADS_OK`. Existing 1.26 artifacts predate this UI change.

## Android 1.26 Closed testing candidate · 2026-12-05

- Prepared the [archived signed Play AAB](../../.marmota-cleanup-2026-12-08/archive/builds/android/IHaveAMarmota-1.26-Closed-30.aab) and [archived signed direct-install APK](../../.marmota-cleanup-2026-12-08/archive/builds/android/IHaveAMarmota-1.26-30.apk) for `com.sinproject.ihaveamarmota`, version 1.26, code 30. The upload and APK certificates match their 1.25 counterparts. Bundletool validation, APK v2/v3, API 24–36, 16 KB alignment, R8 mapping and the Play update bridge passed. The archives contain identical updated account and game code. Ads remain disabled.
- On Android 15, the exact release APK replaced code 29 offline, preserved the original install timestamp and showed **Continue Stage 1** without the connection modal. The owner will upload the AAB to Closed testing. Play processing remains unverified.

## Offline campaign and scoped connection notices · 2026-12-05

- Returning players can enter and resume locally saved campaign stages and use the stage picker with a cached signed-in account. Passive account polling no longer blocks Home or pauses an active board. First-time account verification and explicit sign-in report their own request failures.
- Stage Clear shows a pending rank sync after a failed Sheets request, with Next Stage still available. Reset All Stages writes the local reset before requesting the leaderboard reset. Continue offline starts training, and the saved reset retries until acknowledged without interrupting the next stage.
- `OFFLINE_CAMPAIGN_OK checks=17` verified isolated account, board, failure, and reset workflows. The existing Play update, sign-out and account deletion checks also passed. Android 15 QA with a cached test identity and networking disabled opened Stage 1, cleared a pair from 120 to 118 tiles, and resumed the same board from Pause. No production Sheets data was changed.

## Play update prompt, Android Back and narrow-board check · 2026-12-05

- The signed 1.25 code-29 AAB registers `MarmotaPlayUpdates`. `PLAY_UPDATE_PROMPT_OK` verified the centered Home prompt on an eligible response, deferral, duplicate suppression, and Back dismissal. End-to-end Play delivery awaits a higher version available to the account with the app installed from Play.
- Android Back now counts two presses within two seconds when the Home connection dialog is blocking the screen. A dismissible Home prompt handles Back first. Android 15 debug QA confirmed that one press stays open and two fast presses exit from the connection dialog. The signed 1.25 artifacts predate this patch.
- The 13-column probe replayed 18 openings at Stages 30, 50, 75, 165, 2000 and 10001. With 18 rows and the existing tile ratio, the rendered grid measured 407.45 px versus 438.79 px for 14 columns on a 480 × 854 viewport. Kept the current size table and difficulty revision to preserve the existing width and row count.

## Android 1.25 · Deeper campaign routes and rewarded-ad QA · 2026-12-05

- Campaign revision 25 triples the requested guard depth within the available route. Same-seed comparisons across 15 layouts at Stages 1, 6, 20, 75 and 10,001 reduced unintended matches between planned pairs from 468 to 34 in the first 45 moves. This measures shortcut counts along the tested routes. `ENDLESS_OK stages=100 moves=11146 alternate_layouts=100` confirmed legal clearing routes. `CHAIN_SHUFFLE_OK layouts=704` verified the final Shuffle implementation. An isolated save check recovered exact post-Shuffle tile IDs and remaining charges on revisions 23–25.
- [Signed Closed testing AAB](../builds/android/IHaveAMarmota-1.25-Closed-29.aab) and [signed install APK](../builds/android/IHaveAMarmota-1.25-29.apk) use `com.sinproject.ihaveamarmota`, version 1.25 and code 29. Local checks verified signer continuity, AAB and APK script parity, R8 mapping, 16 KB alignment, Play Updates and backup resources. Android 15 upgraded code 28 in place and resumed Training 2 offline. Both release artifacts have ads disabled. Play upload remains open.
- The [separate AdMob test APK](../builds/android/IHaveAMarmota-1.25-AdMob-Test.apk) passed the sample-only archive inspection. Android 15 displayed Google's **Test Ad**, returned all three toolbar badges from 0 to 1 and left spent Hint gray with no repeat popup. `CAMPAIGN_TOOL_ADS_OK` covered loading and playback failures, no reward, repeated callbacks and reset eligibility. The test build uses a different Android package and an empty leaderboard endpoint.

## Plan your slide devlog · 2026-12-05

- Prepared the [English devlog](../builds/Marmota-Tester-Campaign/marmota-devlog-plan-your-slide-2026-12-05.md) with two earlier-build gameplay captures and the closed-test signup steps. The 100-stage replay result refers to the current development build. Verified the original JPEG assets and Play link behavior without signing in.
- Added campaign `marmota-devlog-plan-your-slide-2026-12-05` as the next fresh story in Codex automation `daily-task`. Read-back confirmed the existing active five-hour schedule and task thread. Publication awaits the scheduled run.
- The run must report each verified public permalink, uploaded image versus link preview, tester-group URL, and Google Play download URL. The posting ledger did not yet contain this campaign at the 20:19 Malaysia time check.

## Guarded campaign routes · 2026-12-04

- Campaign revision 24 grades up to four seeded layouts for first-match dead ends. It follows actually shifted tiles during the guarded prefix and keeps every fresh opening full with one adjacent pair. Shuffle uses the guarded generator for revision 24 saves. Generation runs in a worker during the maple transition.
- Across seven checkpoints and 16 same-seed first-match trials each, completions fell from 46/112 in revision 23 to 5/112 in revision 24. Stage 1 fell from 3 to 1, Stage 6 from 9 to 1, Stage 20 from 3 to 0, and Stage 75 from 8 to 1. The independent randomized Stage 1 trials completed 18/32 before and 15/32 after. These measurements describe the tested policies.
- `ENDLESS_OK stages=100 moves=11146 alternate_layouts=100` verified the first 100 consecutive stages and a distinct layout for each. `CAMPAIGN_SHORTCUTS_OK` found 4,327 to zero cross-pair shortcuts in the first 18 moves across 84 layouts and 14 checkpoints. `CHAIN_SHUFFLE_OK` verified 704 shuffle layouts. `CAMPAIGN_TRANSITION_OK` verified Stage 75 opening, replay of a revision 24 move, exact revision 23 shuffle resume, and restart on a new layout.
- A desktop timing sample at Stages 1, 20, 75, and 10,001 with seed `44321` measured 696–3,316 ms per opening. Android runtime and human difficulty remain unmeasured. [Campaign rules](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation)

## Rewarded tool unavailable notice · 2026-12-04

- At zero uses, each campaign tool can offer its one rewarded refill for the attempt. When that refill has been earned and spent, the button is disabled at zero with no alert. Missing providers and load or show failures fade a non-blocking notice near the toolbar and preserve eligibility.
- Godot 4.7.2 clean import and [campaign tool regression](../tools/admob_demo/verify_campaign_tool_ads.gd) passed with an isolated save profile and fake provider. Checks covered the toast fade, all three disabled buttons, failure retry, persisted eligibility and reset. Android verification of this change remains open. Live ads remain disabled.

## Android double-Back exit · 2026-12-04

- Replaced the previous three-press exit with two Android Back presses within two seconds on unobstructed Home. Settings and the sign-out prompt still handle Back before the exit sequence. The isolated Godot settings and restart checks both passed. Android device verification remains open.

## Android 1.24 closed-test candidate · 2026-12-04

- Built the [signed Play AAB](../builds/android/IHaveAMarmota-1.24-Closed-28.aab) and [signed universal APK](../builds/android/IHaveAMarmota-1.24-28.apk), version `1.24`, code `28`. Both match their respective 1.23 signers and contain identical gameplay code. Bundletool, APK v2/v3, 16 KB alignment, API 24–36, R8 mapping, Play update bridge, recovery allowlist, and disabled-ads checks passed. Play upload is pending owner action.
- A clean import rebuilt `campaign-progression-symbols.png` and the exported archives contain its compiled texture. Startup and Main scene checks completed without script errors. An in-progress revision 22 save also exposed a numeric move replay error, which the parser now handles. The resume check restored the Stage 15 move and tool charges and restarted on a full grid.
- Android 15 touch tests showed all three tool flashes and verified charges and board states. Shuffle disabled Undo. A subsequent Hint enabled Undo and one undo returned to the exact shuffled state. A further tap could not undo across Shuffle. Confirming Settings logout closed the app, and relaunch displayed **Sign in**.
- Revision 23 opens on a full board with one adjacent pair and preserves a verified clearance route. Seeded replays covered Stages 1–10,001. The Stage 1 difficulty sample measured 13/16 greedy and 14/32 randomized dead ends, compared with 9/16 and 18/32 in the 1.23 sample. See [the campaign rules](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation).

## Tool button click sparkle · 2026-12-04

- Hint, Undo, and Shuffle each play a 0.40-second gold sparkle burst on `pressed`. The overlay ignores input and uses the existing button geometry. [Effect renderer](../game/tool_click_sparkle.gd)
- `TOOL_CLICK_SPARKLE_OK` passed in Godot 4.7.2 headless and at 432 × 769 in the desktop Mobile renderer. Pointer input ran all three tool actions, and the checks covered disabled input, fade completion, restarting the effect, and stable button rectangles. Android visual verification and packaging are pending.

## Closed testing and rewarded ads QA · 2026-12-04

- Play Console showed **Closed testing – Alpha** active with release 1.23 available to selected testers and 1 opted-in tester at inspection. AdMob confirmed **I Have a Marmota** was added as an unpublished Android app. Store linking and app readiness verification are pending. [Publishing runbook](GOOGLE_PLAY_AND_ADMOB.md#account-readiness)
- The [standalone 1.23 test APK](../builds/android/IHaveAMarmota-1.23-AdMob-Test.apk) passed `campaign-consent` inspection and uses Google sample ads and a separate Android package. On Android 15, Stage 1 displayed Google's Test Ad and Reward granted for Hint, Undo, and Shuffle. After dismissal, the three exhausted counts were restored to 1 each. `CAMPAIGN_TOOL_ADS_OK` verified cancel, no reward, stale and repeated callbacks, and one refill per tool per attempt. Play 1.23 passed the `disabled` ads check.

## Android 1.23 closed-test candidate · 2026-12-04

- Built the [signed Play AAB](../builds/android/IHaveAMarmota-1.23-Closed-27.aab) and [signed universal APK](../builds/android/IHaveAMarmota-1.23-27.apk) for `com.sinproject.ihaveamarmota`, version `1.23`, code `27`. The Play upload certificate matches code 24 and code 26. Bundletool validated the AAB, API 24–36, 16 KB alignment, R8 mapping, and the Play update bridge. The APK passed signature v2/v3, ZIP alignment, 16 KB native library alignment, recovery allowlist, and disabled-ads checks.
- The AAB and APK contain identical compiled campaign code. Stage 1, 20, and 75 verified revision 22, the correct progression faces, and valid clearance routes before and after Shuffle. Android 15 upgraded the signed code-26 APK offline without changing its first-install time, resumed Training 3 at six tiles, and cleared a pair by touch. The files are ready for the owner's manual upload to Closed testing. Play acceptance and Play-delivered installation remain pending.

## Settings sign-out and Android Back

- Added **Log out** below **Terms & Conditions** and made the Settings controls vertically scrollable on shorter viewports. Sign-out is confirmed, persists across restart, and keeps the local board and saved online identity. Sign in on Home explicitly resumes that identity.
- On unobstructed Home, the third Android Back press within two seconds requests exit. Back from the sign-out prompt cancels it, and Back from Settings returns to Home before the press count starts. The isolated Godot checks reported `ACCOUNT_SIGN_OUT_OK settings`, `ACCOUNT_SIGN_OUT_OK restart`, and `ACCOUNT_DELETION_CLIENT_OK`.
- The isolated Android debug build passed real emulator Back inputs after Home loaded. Two presses kept the app in the foreground. A separate sequence of three presses at 300 ms intervals exited it. The Play release was not updated.

## Android 1.22 closed-test candidate · 2026-12-03

- Built [Play AAB code 26](../builds/android/IHaveAMarmota-1.22-Closed-26.aab) and its [signed universal APK](../builds/android/IHaveAMarmota-1.22-26.apk) for `com.sinproject.ihaveamarmota`. Both contain campaign revision 20 and one-tap line matching. The AAB matches the code-24 upload certificate and passed bundletool, API 24–36, Play update bridge, R8 mapping, 16 KB ELF alignment, archive, and no-ads checks. The APK passed v2/v3, ZIP alignment, and recovery allowlist checks.
- Android 15 upgraded the locally signed code-25 APK to code 26 with the same first-install time and resumed Training 3. Play Console showed Alpha code 24 available and a draft release. Code 26 was prepared locally. Play upload, review, and Play-distributed handset installation remain pending.

## Alpha financial declaration correction · 2026-12-03

- In Play Console, Financial features had **Mobile payments and digital wallets** and **Rewards, points, frequent flier miles, and other incentives** checked. Cleared both and saved **My app doesn't provide any financial features**. Console confirmed **Change saved** and queued the corrected declaration. The rejection listed Developer Account without naming a specific checkbox. The inaccurate finance declaration is a verified mismatch.
- Store category was **Game → Casual** and Government apps was set to **No**. Publishing overview showed 17 pending changes including Alpha 1.20, the corrected financial declaration, and existing store, privacy and app-content changes. There was no Production rollout in the queue at inspection.
- The owner authorized submitting all 17 changes. After submission, Publishing overview showed **Changes in review**, including **Closed testing - Alpha** and **Financial features declaration updated**. Play was running automated checks before reviewer processing. Approval remains pending.

## Public Marmota privacy site · 2026-12-03

- The dedicated Cloudflare Worker serves the [public privacy policy](https://ihaveamarmota.freelesson.workers.dev/policy). Unauthenticated verification returned HTTP 200 for the page and artwork and 308 from `/privacy-policy` to `/policy`. All support and deletion-request links use the publisher-confirmed public mailbox. The policy documents the absence of a fixed retention period for Sheets revision history and backups.
- `MARMOTA_PRIVACY_SITE_OK` verified the local preview, 2,336 English words, page anchors, mail links and route behavior. Play Console did not save the URL because authenticated browser control was unavailable. See [privacy policy deployment](PLAY_APP_CONTENT.md#privacy-policy-deployment).

## Google Play internal release 24 · 2026-12-03

- [Play Console release](https://play.google.com/console/u/0/developers/8549029553709351824/app/4974653346483441776/tracks/4701413638230889664/releases/2/details) confirmed **Available to internal testers** for `I Have a Marmota 1.20 (24) - Internal Test`. The same [opt-in link](https://play.google.com/apps/internaltest/4701413638230889664) applies. Play reports **High** DEX optimization, **81%** obfuscation, **570 KB** uncompressed DEX and a ReTrace mapping file. The sole release warning concerns missing native debug symbols. Estimated Play downloads were 39.8 MB for a fresh install and 1.89 MB for an update.
- The [signed 1.20 AAB](../builds/android/IHaveAMarmota-1.20-SinProject-Internal-24.aab) passed bundle inspection, upload certificate continuity, 16 KB checks and the no-ads check. An emulator installed the derived signed APK and opened Home with saved training progress. Play-delivered handset upgrade remains unverified. Internal test only.

## Android R8 comparison · 2026-12-03

- [Signed local R8 bundle](../builds/android/IHaveAMarmota-1.19-SinProject-R8-QA-24.aab) uses version `1.19`, code `24`, the existing upload certificate, and the code-23 game source snapshot. Uncompressed DEX fell from 5,136,296 to 570,400 bytes (88.9%). The AAB fell from 65,850,477 to 64,534,312 bytes (2.0%). R8 renamed 489 of 667 mapped classes and embedded the mapping. Native-library archive CRCs and sizes matched. Reimport regenerated scene and pack artifacts.
- Bundletool validation, SHA-256 signer continuity, 16 KB bundle configuration and APK alignment, and `ADMOB_APK_OK mode=disabled` passed. A locally signed APK derived from the AAB upgraded code 23 on the Android emulator offline, resumed Training 2 and reached Training 3 by tap and drag. Physical handset, Play-delivered install, cloud recovery and Play Console diagnostic scores remain unverified. The bundle has not been uploaded. See [R8 export preparation](GODOT_RUNBOOK.md#play-dex-optimization).

## Play Console store and application content draft · 2026-12-03

- The Dashboard marked Ads complete after saving **No, my app does not contain ads** for the verified no-ads release. The English default listing saved the app name, both descriptions, 512 × 512 icon, 1024 × 500 feature graphic and three 1080 × 1920 screenshots. Play Console showed the saved asset draft and accepted it into Review. The asset-specific AI declaration remains pending.
- Data safety saved a draft with data collection, encrypted transit and installation-bound account creation. The live privacy and deletion URLs, actual retention and remaining disclosures are pending. Content ratings requires the owner's IARC contact email and Terms of Use acceptance. Target audience requires the owner's intended age groups. No submission for review was made.

## Google Play internal release 23 · 2026-12-03

- Play Console confirmed **Active** and **Available to internal testers** for `com.sinproject.ihaveamarmota` release `23 (1.19)`. The track has two enabled single-account lists. The owner reported successfully installing from Google Play on an Android phone through the [opt-in link](https://play.google.com/apps/internaltest/4701413638230889664) and completing their internal playtest. Detailed handset results, account recovery, and Play distribution certificate verification remain unconfirmed.
- The [signed AAB](../builds/android/IHaveAMarmota-1.19-SinProject-Internal-23.aab) contains campaign revision 19 and passed bundle, signature, 16 KB alignment, no-ads and emulator launch checks. The [Drive copy](https://drive.google.com/file/d/1wenzXzW3v_Oo9CHJaZVkaX8DyOaakxQW/view) matched SHA-256 and had one owner permission. Play reported optional R8 mapping and native debug symbol warnings.

## Play signing continuity checkpoint · 2026-12-03

- `apksigner` verified private Android 1.19 with APK Signature Scheme v2 and v3. The private APK and local code-22 AAB use the same RSA 3072 public signing certificate, which meets Google's developer-supplied RSA key size requirement. See [certificate and acceptance check](PLAY_APP_CONTENT.md#play-signing-acceptance-check).
- No signing key was exported to Google. This chat's authenticated browser connection was unavailable. Owner approval of the distribution key, Play Console readback and an actual internal-track update remain pending.

## Rewarded ad cancellation and callback ownership · 2026-12-03

- Each opt-in now carries the same unique ticket through UMP, load, ready, show, reward and close. Canceling invalidates its pending or loaded ad. Android discards late results and Godot rejects any empty or mismatched ticket. The standalone retry fixture uses the same bridge contract.
- `CAMPAIGN_TOOL_ADS_OK` covered cancelling Hint, retrying with Undo, rejecting old and empty load callbacks, rejecting stale reward and close, and preserving per-tool rewards across save reload. `REWARDED_RETRY_FIXTURE_OK` passed in a separate profile.
- On Android 15, the [request-safe QA APK](../builds/android/IHaveAMarmota-AdMob-Request-QA.apk) loaded a Hint ad, returned to the board after cancellation, then showed a Google **Test Ad** on explicit Shuffle confirmation. Closing restored [Shuffle 0 → 1](../builds/android/Marmota-AdMob-Request-QA-Shuffle-Restored.png) with Hint at 0. The APK passed `campaign-consent`; private 1.19 still passed `disabled`. The isolated editor process remained open after the export reported done and was stopped after APK verification.

## First Play internal test prerequisites · 2026-12-03

- Google Play's [internal testing documentation](https://support.google.com/googleplay/android-developer/answer/9845334) allows a first internal release before app setup is complete. Its [Data safety documentation](https://support.google.com/googleplay/android-developer/answer/10787469) exempts apps exclusively active on that track. The [release runbook](GOOGLE_PLAY_AND_ADMOB.md#google-play-first-release) and portable Codex workflow 1.2 now put the internal test before the closed-track and production declarations.
- Confirmed local package `com.georgexin01.ihaveamarmota`. Current chat could not access the authenticated browser tab to check package availability or prepare the form. No Play app record or upload was created in this run. Owner decisions still include app creation declarations, signing custody and tester access.

## Android 16 with 16 KB pages · 2026-12-03

- Google APIs x86_64 Android 16 emulator `Marmota_16KB_QA` reported API `36` and `PAGE_SIZE=16384`. The signed universal APK from the local no-ads Play bundle, version code `22`, installed and [advanced from Training 1 to Training 2](../builds/android/Marmota-16KB-API36-Training.png) with no default network. The separate campaign QA APK also installed and entered Stage 1.
- In campaign QA, requesting Hint restoration offline produced `load_failed:consent` with zero rewards. After reconnecting, UMP permitted the request before `loading`. The [Google Test Ad](../builds/android/Marmota-16KB-API36-Test-Ad.png) reported one `earned` and `closed`, and the [board showed one Hint restored](../builds/android/Marmota-16KB-API36-Hint-Restored.png). Both APKs passed 16 KB ZIP alignment. The campaign APK's four native ELF libraries also passed the segment alignment check across ARM64 and x86_64.
- This verifies execution on the x86_64 16 KB emulator. An ARM64 physical-device run and a Play-delivered install remain open. Only official Google sample ads were requested. The release bundle was not uploaded and live serving remained disabled.

## Store listing and test-device safety · 2026-12-03

- The [listing draft](PLAY_STORE_LISTING.md) contains two languages, three 1080 × 1920 emulator captures, the 512 × 512 Maple icon and a 1024 × 500 original feature graphic. `PLAY_LISTING_ASSETS_OK` verified dimensions, color format, size and metadata length. No listing asset was uploaded.
- An owner-provided screenshot shows an Android registration saved in AdMob **Test devices**. No physical handset was connected for request-level verification. Re-inspection passed `campaign-consent` for the standalone Google sample campaign and `disabled` for private Android 1.19. See the [test traffic gate](GOOGLE_PLAY_AND_ADMOB.md#priority-zero--testing-without-live-traffic).

## Release handoff and app-ads.txt · 2026-12-03

- The signed-in Play Console showed **Create your first app** and the blank creation form. AdMob showed **Add your first app**. The signed code-22 AAB remains local and has no Play track, review or publication status. The owner steps are tracked in the [Play runbook](GOOGLE_PLAY_AND_ADMOB.md#google-play-first-release).
- The Worker serves the publisher-specific line from `/app-ads.txt` only with explicit configuration for the developer website. `WEB_ACCOUNT_DELETION_OK` verified the plain-text response, HEAD, incorrect method and origin, missing config, malformed input and rejection of the sample seller ID. The route has not been deployed. [AdMob verification steps](GOOGLE_PLAY_AND_ADMOB.md#developer-website-and-app-adstxt)

## Web privacy policy preflight · 2026-12-03

- The existing deletion Worker now serves a bilingual `/privacy-policy` with data-use, leaderboard, Android backup, no-ads and deletion disclosures. Missing effective date or retention configuration prevents the policy from serving. The [deployment instructions](PLAY_APP_CONTENT.md#privacy-policy-deployment) describe the review and same-origin launch checks.
- `WEB_ACCOUNT_DELETION_OK` verified both languages, escaping, links, missing configuration and preservation of existing deletion behavior. A local browser followed the English link and opened the deletion form. `PRIVACY_POLICY_SETTINGS_OK` verified the Settings link's initial visibility, HTTPS configuration, order and Chinese glyph coverage.
- Public origin, verified support mailbox, actual retention policy and the approved effective date remain pending. The Worker, their public URLs and the in-app release URL have not been deployed.

## Current no-ads Play bundle · 2026-12-03

- [Current AAB](../builds/android/IHaveAMarmota-1.19-Play-Current-QA.aab) uses the current game source, package `com.georgexin01.ihaveamarmota`, version `1.19` and local-only version code `22`. SHA-256 `5F1BA4140A5D55D83792024A6B4F4BBFC6DFBAB87482BECCAF64AE189937445C`.
- Bundletool validated the archive and confirmed target API 36, minimum API 24 and `PAGE_ALIGNMENT_16K`. Four ARM64 and x86_64 ELF libraries and the derived APK passed alignment checks. The AAB and derived APK certificates match the existing private 1.19 APK. The derived APK passed the disabled-ads check and both recovery XML variants allow only `marmota_recovery_v1.key`.
- The Android 15 x86_64 emulator at 4 KB page size installed code `21` offline, completed Training 1 and [resumed Training 2](../builds/android/Marmota-Play-AAB-22-Training-Resume.png) after a same-signer in-place update to code `22`. The separate [16 KB emulator check](#android-16-with-16-kb-pages--2026-12-03) also passed. Play-delivered installation and online App content acceptance remain open. The bundle has not been uploaded.

## Campaign consent gate · 2026-12-03

- The [campaign consent QA APK](../builds/android/IHaveAMarmota-AdMob-Consent-Campaign-QA.apk) passed `campaign-consent` inspection. The earlier QA APK failed that same check as expected. Private Android 1.19 still passes the disabled check.
- On Android 15, a Stage 1 Hint request returned `load_failed:consent` offline. Retrying online produced `consent:checked` before `loading`; the visible **Test Ad** completed and returned exactly one Hint. The project-specific distributed consent message and privacy options form remain unverified.
- The desktop tool-reward check passed using a temporary profile. The fixture rejects launches without an explicit QA user-data root. An initial run wrote desktop progress/preferences before the guard was added. No verified backup of the prior desktop profile was located.

## AdMob consent preflight · 2026-12-03

- The [local consent QA APK](../builds/android/IHaveAMarmota-AdMob-Consent-QA.apk) uses Google UMP 4.0.0 and the Google sample application ID. APK inspection found UMP and confirmed the rewarded SDK class and sample rewarded unit were absent.
- Android 15 reported `refresh_error:2 permitted=false options=false` offline and `checked permitted=true options=false` after connectivity was restored. The sample app did not require a form in that run. The consent probe never requests ads. An owner-configured message and integrated production ad gate still require verification. See the [preflight procedure](GOOGLE_PLAY_AND_ADMOB.md#android-consent-preflight).

## Web account deletion QA · 2026-12-03

- Added the bilingual [deletion page and relay](../tools/leaderboard/account-deletion-worker.mjs) and the corresponding Apps Script recovery-code action. The page requires explicit confirmation and has a support-mail fallback. Apps Script verifies the relay token and existing recovery digest under the same lock used by app account writes.
- `WEB_ACCOUNT_DELETION_OK` covered configuration failure, invalid and duplicate credentials, canceled confirmation, origin checks, rate limit, redirect handling, authorized deletion, retry and preservation of the other row. The Chinese page rendered at 360 × 800 with no horizontal scroll. Testing used local fixtures.
- [Deployment inputs](PLAY_APP_CONTENT.md#web-deployment-bindings) remain pending. No production account rows, Apps Script deployment, Worker or Play Console record changed.

## Account settings placement and deletion QA · 2026-12-03

- Registered players with an enrolled recovery key find **Back up account** in top-right Settings immediately above **Terms & Conditions**. Returning from the backup dialog keeps Settings open. **Find old account** remains on Home for eligible guest installations.
- The local deletion action asks for confirmation, preserves a pending request across failure, and clears online-linked progress and old recovery credentials only after a positive server response. The isolated server probe covered rejection, account migration, authorized deletion, retry and unrelated row preservation.
- Godot checked Settings order, navigation, cancellation, pending deletion, save cleanup and guest recovery visibility. The backend has not been redeployed and neither account-settings change has been packaged. The public deletion request page is pending.

## Play App content readiness · 2026-12-03

- The signed-in Play Console create-app form showed app details and Play App Signing terms. The app record has not been created. The local no-ads preflight manifest targets API 36 and declares Internet permission and recovery-only backup.
- [App content inventory](PLAY_APP_CONTENT.md) records the no-ads, account, leaderboard, Android backup and consent differences. An isolated Apps Script probe reported `ACCOUNT_DELETE_ISOLATED_OK` for wrong credentials, authorized row removal and retry. The in-app deletion action and public request page remain open.
- Settings now distinguishes local board saves from reinstall recovery. The current Chinese font covers all 318 CJK characters in the settings source.

## Campaign tool ad refills · 2026-12-03

- [Campaign QA APK](../builds/android/IHaveAMarmota-AdMob-Campaign-QA.apk) has the real campaign and separate Android package with Google's sample ad IDs and no production leaderboard endpoint. Private Android 1.19 has no AdMob SDK.
- `CAMPAIGN_TOOL_ADS_OK` covered independent Hint, Undo and Shuffle charges, close without credit, stale and duplicate callbacks, modal input lock, save reload and fresh-attempt reset. The Chinese font preserves the original 686 characters and adds the 16 missing glyphs from the current translations.
- Stage 1 on Android 15 displayed the exhausted gray buttons and [opt-in dialog](../builds/android/Marmota-AdMob-Campaign-Offer.png). Google **Test Ad** playback earned one Hint charge and one Shuffle charge independently. The final build restored the board directly after close, and consuming Shuffle brought back the gray color and [used-chance dialog](../builds/android/Marmota-AdMob-Campaign-Used.png). Production campaign ads remain on hold.

## Google Play AAB preflight · 2026-12-03

- The [local preflight bundle](../builds/android/IHaveAMarmota-1.19-Play-Preflight.aab) uses version 1.19, code 21, API 24–36, ARM64 and x86_64, and the existing recovery-only backup rules. It was built before the campaign ad refill changes, with no AdMob dependency. The version code applies only to this local snapshot.
- Bundletool 1.18.3 validation and JAR signature verification passed. Bundle configuration requested 16 KB alignment, all four 64-bit native libraries passed ELF segment checks, and the locally generated universal APK passed 16 KB ZIP alignment and the disabled-ads check.
- Play App Signing enrollment, signed-on-Play upgrade verification, app content declarations and the first Play Console upload remain pending.

## Android rewarded deadlock rescue · 2026-12-03

- [Retry QA APK](../builds/android/IHaveAMarmota-AdMob-Retry-QA.apk) uses the official sample ad and a fixed unranked deadlock evaluated by `puzzle_rules.gd`. Its save and Android package are isolated from Marmota's campaign and leaderboard.
- Godot reported `REWARDED_RETRY_FIXTURE_OK` for no legal move, close without reward, stale and duplicate callbacks, once-only undo, save reload and free restart.
- On Android 15, the creative displayed **Test Ad** and one earned callback restored the previous board. The restored board and used reward survived process restart. The free restart reset the fixture without requesting an ad. See [before](../builds/android/Marmota-AdMob-Retry-Before.png) and [after](../builds/android/Marmota-AdMob-Retry-Restored.png).

## Android rewarded demo · 2026-12-03

- Built the [standalone demo APK](../builds/android/IHaveAMarmota-AdMob-Demo.apk) for ARM64 and x86_64 with Godot 4.7.2 and Google Mobile Ads 25.5.0. APK inspection found the official Google sample IDs and the separate `com.georgexin01.ihaveamarmota.adsdemo` package.
- Android 15 with Google APIs played the rewarded creative with a visible [Test Ad badge](../builds/android/Marmota-AdMob-Test-Ad.png). The bridge reported `loading → ready → shown → earned → closed`, and the Godot screen displayed the reward result. With Wi-Fi and mobile data disabled, loading failed and the reward count stayed unchanged. The private 1.19 APK passed the disabled-mode check. The same check rejected the demo APK.
- Play Console showed no Marmota app record. AdMob showed no app entries, test devices, test apps or active publisher restrictions. Real ads remain on hold. See the [release and test procedure](GOOGLE_PLAY_AND_ADMOB.md).

## Android 1.13 campaign update · 2026-12-03

- Exported [1.13 Campaign](../builds/android/IHaveAMarmota-1.13-Campaign.apk), code 14, by applying revision 19 to the archived 1.12 source. The main 1.19 project settings and the earlier 1.13 ARM64 build were preserved. The 1.12 package ID and certificate match, APK signatures v2/v3 passed, and the only changed game entries are `packed_campaign.gdc` and `stages.gdc`.
- Android 15 installed the signed 1.13 APK over the signed 1.12 APK with the original install time and resumed Training 2. The 1.13 source passed the desktop campaign-save migration probe covering unlocked stages, tools, and replay. [Private Drive copy](https://drive.google.com/file/d/1Meib2umO0ratfeb1vvaVckL7hvVWj5_N/view) matched the local size of 70,273,855 bytes and had a single owner permission. Physical handset testing is pending.

## Android 1.19 private release · 2026-12-03

- The existing production Apps Script returned `recovery_supported: true`, `not_registered` for an unknown installation, and `invalid_recovery` for an unknown key. These probes did not write any account rows. The 1.18 deployment remains active.
- Exported [1.19 ARM64](../builds/android/IHaveAMarmota-1.19-arm64.apk), version code 20, with the 1.18 signer and v2/v3 signatures. Godot import and Main launch, package integrity, API 24–36 manifest settings, scoped backup rules, and identical recovery, online-account and board bytecode passed. All 68 runtime images passed the size check.
- [Private Drive APK](https://drive.google.com/file/d/1oJhVAPAUbhjnwDro3hYDQ4x7aH99ubvK/view?usp=drivesdk) had one owner permission. Its 39,973,701 bytes and SHA-256 matched the local file. Real Google cloud restore on the owner's handset is pending.

## Android 1.18 private release · 2026-12-03

- Deployed recovery to the existing Apps Script web app URL and wrote only `User Account!K1` in the restricted live workbook. Readback matched the three pre-release account rows in A:C and E:I. The live API advertises recovery, preserves the legacy resume request contract, and rejected an unknown recovery key. Positive recovery was exercised on isolated Android and server fixtures. Real Google cloud restore is pending.
- Exported [1.18 ARM64](../builds/android/IHaveAMarmota-1.18-arm64.apk), Android version code 19, at 39,973,701 bytes. Godot import and Main launch, APK integrity, API 24 minimum, API 36 target, v2/v3 signatures, and the 1.17 signer matched. The backup rules include only the dedicated recovery key, and the gameplay board bytecode matches 1.17.
- [Private Drive APK](https://drive.google.com/file/d/1whFpNo27Mawakwvbspn3A72B0O7R6wH8/view?usp=drivesdk) returned the matching file size and a single owner permission. Cover-install and cloud restore on the owner's handset remain open.

## Android reinstall recovery

- Godot desktop fixture passed existing-install resume, enrollment, interrupted-request retry, restored nickname and next stage, and preservation of an existing move trace. The Apps Script fixture preserved the original account row, rejected an invalid key and cross-account collision, and accepted a retry with the same replacement credentials.
- Android 15 on an isolated AVD restored only the allowlisted key after reinstall through the local test backup transport. An unrelated canary file stayed absent. The fixture reported `NATIVE_AUTO_RESTORE_OK` with the expected player and Stage 6 clear. The packaged manifest points to both scoped backup rules.
- This fixture run preceded the [1.18 deployment](#android-118-private-release--2026-12-03). Google cloud transport and a real handset remain unverified.

## Android 1.17 launcher restoration

- Built [1.17 ARM64](../builds/android/IHaveAMarmota-1.17-arm64.apk) locally with Android version code 18 and the 1.16 signing certificate. Godot import, Main launch, APK metadata and archive verification passed. All 15 launcher images match 1.15 byte for byte. The packaged board script matches 1.16. Phone installation remains open.

## Android 1.16 private release · 2026-12-03

- Exported [1.16 ARM64](../builds/android/IHaveAMarmota-1.16-arm64.apk), Android version code 17, at 39,096,461 bytes. Godot 4.7.2 clean import, Main launch, APK archive integrity, ARM64 ABI and v2/v3 signatures passed. The 1.15 signing certificate matched. The three Android launcher images changed and the packaged board script matched 1.15.
- [Orchard Mahjong](../reference/art/app-icon/orchard-mahjong/README.md) supplies the verified 512 × 512 RGBA store PNG. The [private APK](https://drive.google.com/file/d/1rkv7xPF5uJDulzJ7Kep2CvpaOLv5H58P/view?usp=drivesdk) returned the matching size and one owner permission. No Android device was connected for installed launcher or save checks.

## Play release and AdMob research · 2026-12-02

- [Play and AdMob runbook](GOOGLE_PLAY_AND_ADMOB.md) records current publishing requirements, signing continuity, release automation, device test-traffic checks and a proposed unranked Stage 8 rescue. The supplied Play Console screenshot shows identity review pending. Account readiness and test-device coverage still need verification before integration or live use.

## Android 1.15 private release · 2026-12-02

- Exported [1.15 ARM64](../builds/android/IHaveAMarmota-1.15-arm64.apk), Android version code 16, at 39,902,641 bytes. The build includes the adjacent release assist and faster impact. Godot 4.7.2 clean import and Main launch passed. APK archive integrity, ARM64 ABI, v2/v3 signatures, and signer continuity with 1.14 passed. The 64 runtime images passed the size check. Android installation and save resume await a device.
- [Private Drive APK](https://drive.google.com/file/d/1wX6M4KNwyRqtNVUz4M3PVg-3jKXHP8CI/view?usp=drivesdk) returned the matching size and one owner permission.

## Adjacent release assist and faster impact

- Godot 4.7.2 desktop input probes checked the extra stop with touch and mouse in all four directions, ordinary and midpoint priority, blockers, reversal, pickup cancellation, companion retention, saved move replay and guided Training. Single and double tap regression checks passed.
- Assisted settling takes 75 ms. The probe confirmed that the two-cell example began cracking within 220 ms of release. Android handset timing remains open.

## Android 1.14 private release · 2026-12-02

- Exported [1.14 ARM64](../builds/android/IHaveAMarmota-1.14-arm64.apk), Android version code 15, at 39,902,641 bytes. Godot 4.7.2 clean import and Main scene launch passed. The archive passed integrity, asset and ABI checks. APK signature v2/v3 and signer continuity with 1.13 passed. No Android device was connected for installation.
- [Private Drive APK](https://drive.google.com/file/d/1BjG2ziEzUwSFazHu9aEZBlWhqBywT5CJ/view) returned the matching size and one owner permission. The [APK Releases tab](https://docs.google.com/spreadsheets/d/143TD2rLo62-eYSxwJSB_M-adycalY2paWZlaGtxPaHk/edit#gid=173014) records the version, Android code, architecture, size, download link and date. The Sheets readback confirmed the link.

## Training side margins and compact campaign layout

- The training instruction card has 14 logical px of horizontal padding outside the card. Godot 4.7.2 verified both margins in all three lessons at 360 × 800 and 432 × 769.

- Training leaves at least 40 logical px on each side. Campaign layouts use a 5 px minimum and reclaim the courier strip plus vertical padding when short. Godot 4.7.2 checked all three lessons and Stages 1 and 166 across 360 × 800, 432 × 769 and 480 × 891. Stage 1 used 5 logical px at all three sizes. Both campaign boards passed the 432 × 769 touch probe. Stage 166 still needs wider side margins when height limits its fixed ratio.

## Whole-board view and double-tap matches

- Campaign line matching now triggers on one tap. Godot 4.7.2 passed 27 input and replay checks covering mouse and touch in all four directions, nearest matches, ties, blockers, empty cells, drag recovery, pause, and guided Training. Android verification is pending.
- Removed board scrolling and its controls. Godot 4.7.2 verified whole-board fit, stationary wheel behavior, bottom-row access and 48 injected touch cases in Stages 1 and 166 at 360 × 800, 432 × 769 and 480 × 891.
- Campaign double-tap clears the nearest visible matching tile in a straight direction. Godot verified four directions, an adjacent single tap, blockers, timeout, different tiles, tie priority, and replay at 360 × 800 and 432 × 769. Android handset review is pending.

## Full-width board with fixed proportions

- Campaign boards use 470 of 480 logical px and a fixed 0.82 tile ratio. Short viewports provide row buttons and edge scrolling during vertical drags. Godot 4.7.2 verified both side gutters, bottom-row access, held drag scrolling and 48 injected touches across Stages 1 and 166 at 360 × 800, 432 × 769 and 480 × 891. Android handset review is pending.

## Fixed tile aspect ratio

- Tile cells and bodies use a fixed width-to-height ratio of 0.82. The board fills the available width when vertical space permits and fits proportionally on shorter screens. Godot 4.7.2 verified both ratios and 48 injected touch gestures in Stages 1 and 166 at 360 × 800, 432 × 769 and 480 × 891. The 360 × 800 preview used 97.9% of its width.

## Full-width campaign board

- Campaign boards now use 470 of 480 logical px within the portrait safe area, with 5 px on each side. The height fits between the HUD and tools. Godot 4.7.2 Mobile/D3D12 verified both edge columns, the empty margin and 48 injected touch cases across Stages 1 and 166 at 360 × 800, 432 × 769 and 480 × 891. ARM64 handset review is pending.

## Quiet menu sounds

- [MenuAudio](../game/menu_audio.gd) plays a soft touch, descending back cue, or rising confirmation cue on accepted buttons in Main, including dynamic dialogs. The existing sound effects slider controls all three. The mono WAVs last 64–111 ms and peak 10.6 dB below the ceramic crack before playback gain. Godot 4.7.2 verified routing, dynamic buttons, volume, mute and disabled buttons in an isolated profile. Phone listening remains open.

## ARM64 size and wallpaper refresh · 2026-12-02

- The signed [1.13 ARM64 candidate](../builds/android/IHaveAMarmota-1.13-arm64.apk) is 39,889,578 bytes, down from 70,269,759 bytes for the dual-architecture 1.12 APK. The 1.12 release signer matched and signatures v2/v3 verified. The universal Android preset remains available for emulator builds.
- All ten title wallpapers decoded in Godot 4.7.2 at 450 × 800. Their APK entries total 1,143,092 bytes, down from 5,688,520. The [wallpaper refresh record](../reference/art/wallpapers-portrait/refresh-1.13/README.md) links both new designs, their archived originals and the generation direction. All 64 export snapshot images passed the runtime budget. ARM64 handset installation and visual QA are pending.

## System companions

- On 2026-12-02, deployed Web App version 9. The authenticated client confirmed the summary rank and the highlighted row both returned 80 for the test account in an 87-row mixed leaderboard.
- On 2026-12-02, deployed Web App version 8 and verified both client versions against it. The live list showed Stages 10–0, consecutive row numbers 1–87, and real users first in all three mixed-stage ties. The local check also passed with 100 rows.
- On 2026-12-02, deployed Web App version 7. Authenticated headless checks of the current and 1.11 clients returned 84 companions mixed with three real accounts in ascending stage order from 0 to 10. Real ranks 1–3 stayed at Stages 6, 2 and 0. The local clock and ranking checks passed.
- On 2026-12-02, deployed Web App version 6 with plain nicknames. The 99 shuffled aliases span 6–26 characters and initial stages 0–10 were assigned at random, nine per stage. Verified all workbook rows and the live 1.11 and updated clients. Real ranks stayed 1–3 at Stages 6, 2 and 0. Both clients showed 84 companions without a prefix, capped at Stage 5. Version 1.11 accepted up to 24 characters and the updated client accepted 26.
- The live workbook now has 99 explicitly labeled system companions at Stage 0 in `Trail Companions!A2:F100`. Verified all rows and the 84 active states by readback. `User Account!I:J` labels the original three rows as real accounts and provides the authenticated activity column.
- The Apps Script passed checks for single-stage advances, leader resets, protecting visible entries, weekly activity targets, and eliminating companion slots when 100 real entries qualify. The desktop client uses an NPC prefix and a Chinese translation. The 630-character font subset covers all 99 nicknames and the label.
- On 2026-12-01 at 23:28 UTC+08, updated the existing Web App to version 5. The trigger list showed a single Head `tickCompanions` with an hourly timer. Both installation and a manual tick completed. The first tick left the 84 active companions at Stage 0 because no advance was due.
- Compared live real-account stages, creation and update timestamps, and status before and after deployment. All matched. The authenticated Godot client read ranks 1–3 at Stages 6, 2 and 0, with 84 explicitly labeled companions after them. The first naturally scheduled advance is pending. [Rules and rollout](LEADERBOARD_SHEETS.md#system-companions)

## Local and leaderboard security

- New saves authenticate their profile and validate the installation identity. The isolated Godot check read an original-format account save, wrote and reopened the new format, and rejected tampering, cross-profile access, malformed credentials, a response under another player ID, and malformed rankings.
- The client restricts its initial HTTPS request to an Apps Script deployment URL and permits one credential-free Content Service redirect. The existing live health endpoint completed from the updated desktop client. Mock Apps Script checks passed registration limits, hashed credentials, access checks before full ranking reads, and stage-write pacing for both old and new clients. The local server changes are pending deployment.
- APK 1.10 had backup disabled. Its archive had no bundled save, local database, Apps Script source, signing-file formats, or recognizable cloud keys in the scanned text assets. Live Drive permission metadata showed an owner and a directly shared editor. This audit did not change access permissions, publish a new APK, or mutate live player rows.

## Campaign difficulty progression

- Revision 22 grows the verified group-drag core from 8 × 10 to 12 × 16. At Stages 1, 6, 20 and 75, sampled boards have one opening pair and at least 23, 43, 50 and 66 pairs that start blocked and have a tile carried twice on the verified route. Stage 1 uses 118 tiles and 36 symbols. The twenty new 64 px faces debut one pair per stage through Stage 20.
- Godot 4.7.2 replayed 10,001 distinct campaign layouts to empty with 1,248,676 clears, 140 alternate seeds, and 120 odd-grid layouts. The first 20 stages passed the new-face count, opening, and carry checks across 80 layouts. A fixed first-match policy ended in a Stage 1 dead end in 9 of 16 runs versus 3 of 16 in revision 20. Randomized trials ended in 18 of 32 versus 9 of 32. These counts measure the test policies.
- Chain Shuffle passed 704 layouts, including exact tile preservation, repeatability, and a route to empty. A fixed first-match policy reached a dead end in 15 of 24 shuffled Stage 1 openings and 11 of 24 Stage 1 shuffles with 49 pairs left. Stage 20 reached 14 of 24 with 103 pairs and 15 of 24 with 93 pairs. These rates vary with remaining tiles and choice policy.
- The 432 × 769 desktop fixture verified the new faces, a planned drag, background Shuffle, an exact saved resume, duplicate-request protection, and discarding a late result after a stage change without spending a charge. A previous active attempt starts a revision 22 board with its unlocks and tool charges retained. Android playtesting and packaging remain open.

- Revision 20 adds diagonal core pairs. The planned first 17 clears use actual drags, and single taps still clear legal four-direction matches when they appear. Stage 1 has 29 kinds, and the grid reaches 14 × 18 at Stage 75.
- Across 14 checkpoints, 32 matched seeds each showed at least threefold fewer straight-line match opportunities during the first 17 solution states than revision 19. Stage 1 fell from 1,051 to 274 opportunities across 544 states. The normal-cache difficulty probe found zero opening taps across 672 layouts. A 24-seed tap-first greedy player used 54 versus 535 total drags at Stage 1 and completed 20 versus 16 attempts. These are automation measurements.
- Godot 4.7.2 replayed 10,001 layouts to empty with 1,248,676 clears, checked 140 alternate seeds and 120 odd-grid layouts, and verified actual drag resolution for each witness step. The full checker used a larger disposable recipe cache. A desktop gesture test cleared and resumed a revision 20 board while keeping a revision 19 save's unlocks and tool balances. Single-tap input passed its 27 regression checks. Android and human playtesting remain open.

- Revision 19 triples or exceeds the revision 18 guarded opening window. Stage 1 has 27 kinds. Stage 4 grows to 11 × 14, and Stage 80 reaches the 14 × 18 cap. Across the first 18 solution states, same-seed mean extra playable pairs fell from 7.17 to 0.99 at Stage 1, 2.92 to 1.07 at Stage 20, and 2.04 to 1.03 at Stage 80. These measurements exclude the one required playable pair.
- Godot 4.7.2 replayed 10,001 distinct revision 19 layouts to empty with 1,248,557 clears and checked 140 alternate seeds. The full replay used a larger recipe cache in the disposable verifier. The normal-cache difficulty probe passed 14 checkpoints, and a guarded grid matrix passed 280 layouts across all 35 dimensions. A desktop save probe retained unlocks and tools when starting a new board from a revision 18 save, then restored the exact revision 19 board after the first clear. Android and human playtesting remain open.

- Revision 18 links opening matches through previously cleared cells. The generator prevents incidental straight-line matches on the planned route and limits early shifted-group shortcuts. The guarded window grows from 6 to 15 states and the number of required pair clears grows from 59 to 125.
- In a 16-seed Stage 1 comparison with revision 17, distinct legal pairs across all drag stops averaged 6.875 to 1.000 at the opening and 13.422 to 2.164 over the first eight states. A separate 48-seed Stage 1 sample measured 3.981 to 2.128 straight-line matches per state over the first twenty. These are move-availability metrics. Human completion times and Android performance remain unmeasured.
- The isolated desktop scene at 432 × 769 verified that a revision 17 attempt opens a revision 18 board, unlocks and tool charges persist, the first planned drag clears, and Continue reconstructs the new layout and saved move.
- Godot 4.7.2 replayed 10,001 distinct campaign layouts to empty with 1,248,486 clears and checked 140 alternate layouts, 3,920 grid recipes, 120 odd-grid layouts and 1,440 single-pair shuffles. The difficulty probe confirmed nondecreasing tile counts and guarded states across all 10,001 stages. The revision 17 generator failed the same Stage 1 opening check.

## Animated special pairs

- Campaign revision 17 reserves one cat, dog and honey jar pair on each generated board. Stage 1 opens with 118 tiles and 25 symbols. Their shared 576 × 192 transparent atlas is 168,823 bytes. Each pair clears with the existing ceramic impact, center portrait, gold aura and fireworks. Each of the seven animated kinds has its own [one-shot sound](VISUAL_EFFECTS.md).
- Godot 4.7.2 verified 10,001 campaign layouts, 1,248,486 clears, 140 alternate layouts, 3,920 grid recipes and 1,440 single-pair shuffles. Desktop renders at 432 × 769 showed all three new celebrations. The isolated scene probe passed 105 checks across all seven kinds, including drag, audio selection, volume, pause, resume and effect completion. Android playback remains unverified.

## Leaderboard reset sync · 2026-12-01

- Confirm Reset now restarts training and queues an authenticated Stage 0 reset for the same account. The pending reset survives a relaunch and prevents prior cloud progress from unlocking stages. Replay refreshes the leaderboard and retains the highest completed stage.
- Apps Script version 4 is active on the existing deployment. Its live health check passed. A mock Sheets probe checked authorization, repeated reset, replay and the first clear after reset. Isolated Godot 4.7.2 checked saved pending state, stale responses, offline retry and Stage 0 acknowledgement. Live player-row mutation remains unverified.

## Interleaved campaign boards

- Campaign revision 16 crosses and offsets outer-band routes before assigning seeded faces. The game checks the complete route before displaying the board. Godot verified 10,001 stages, 1,248,486 clears, 140 alternate layouts, and 3,920 grid recipes. The desktop scene test cleared a planned pair by drag, restored the move, and checked that revision 15 restarts the attempt while retaining unlocks and tool charges.
- Across 384 boards at 12 checkpoints, matching symbols in horizontal or vertical mirror positions fell from 23,514 to 7,518. The Stage 1 sample fell from 1,548 to 448. This measures symmetry cues. Human difficulty and Android performance remain unverified.
- Each alternate face rolls independently at 20%. A 50,000-seed test measured individual appearance from 19.89% to 20.25%, and 32.50% of attempts used no alternate faces.

## Campaign tool rewards · 2026-12-01

- Every campaign clear, including a replay, now saves +1 each for Hint, Undo and Shuffle. The Stage Clear card lists all three awards and each badge pulses. An isolated Godot 4.7.2 run verified no reward on a non-final pair, saved balances after a win and a replay, all three badge counts, the result card, and the Hint cost on a final pair.

## Compact tile faces

- Resized all 62 ordinary faces to 64 px or less per cell. The 16 source resources fell from 1,288,491 to 410,600 bytes. Three mascot outfits use 224 px cells. The original mascot retains its celebration resolution and crop. The alternate atlas adds five generated faces in 26,548 bytes.
- Godot 4.7.2 passed 403 checks each at 360 × 800 and 432 × 769. It resolved all faces, verified atlas regions, sampled all 18 eligible Stage 1 symbols, preserved seeded appearances on Continue, and completed a reskinned Hint and impact. Verified Stage 1 and the 14 × 18 board in rendered captures. Archived five superseded references totaling 1,886,586 bytes outside the project. Android and APK size checks remain pending.

## Autumn courier animation · 2026-12-01

- [StageCourier.tscn](../game/StageCourier.tscn) reserves a 60 px strip above the tools. The courier is 40% larger. A prank scatters three small leaves, and the sprint leaves faint dust. The courier appears after 16 seconds and returns from the opposite side after 38 seconds. Dialogs and training suspend it. The isolated Godot 4.7.2 probe passed clipping configuration, input passthrough, scale, 16/8/4 frames, timing, movement and dialog suspension. Android visual and touch review is pending.
- [Courier animation assets](../reference/art/marmota-courier/README.md) contain the ImageGen sources, the Godot resources and three 358 × 358 transparent GIF previews with verified frame counts and delays.

## Stage Clear result card

- The illustrated result card opens after the last ceramic impact without waiting for the tool pulse or Google Sheets. The top banner shows sync state until the rank read completes. Background failure leaves the actions available. [Victory artwork](../game/art/stage-clear-marmota.jpg) is a 760 × 304, 59,355-byte JPEG generated for this card. The prompt depicts the teal-scarfed marmot raising a gold acorn trophy among maple leaves on warm parchment, with no lettering.
- Godot 4.7.2 passed 19 checks each at 360 × 800 in English and 432 × 769 in Simplified Chinese. The checks used an isolated save and simulated network replies. They covered stage submission order, offline status, rank retry, early navigation, and late replies. APK and live authenticated write checks remain pending.

## Early campaign difficulty

- Stage 1 now opens with 22 symbols on its 10 × 12 board. Stages 2 and 3 grow to 10 × 13 and 10 × 14. Stage 4 retains the new height. Stage 5 grows to 11 × 14, and Stage 8 onward retains the previous layout settings. The campaign verifier passed 10,001 stages, 1,248,486 pair clears, 140 alternate layouts, and 3,920 grid recipes. The scene check confirmed the opening counts, a Stage 1 revision migration that preserved unlocks and charges, and Stage 8 replay from the existing revision. Android and human difficulty checks remain pending.

## Marmot Morning background music · 2026-12-01

- Godot desktop verified that the background track holds its playback position during Pause, stays silent through restart confirmation and app focus changes, and continues on Resume. Restart and Home restore playback. Android playback remains unverified.

- The main scene now plays [Marmot Morning](../game/audio/marmot-morning.ogg), an original 9:05 stereo loop with light plucks, soft mallets and bass. The [render script](../tools/generate_marmota_morning.py) produces the Ogg Vorbis asset. The decoded file is 545 seconds and 2,402,651 bytes, with a peak of −3.81 dBFS. Godot 4.7.2 imported the audio with looping enabled and loaded the main scene in an isolated copy. In-game listening and Android playback remain open.

## Ten-step audio settings · 2026-12-01

- Music and effects each offer levels 1–10 and mute at 0, with a 5/10 default. Older saved levels map to the same gain. Godot 4.7.2 passed script parsing and a headless launch of the Settings scene. Interactive audio and Android checks remain open.

## Online registration and leaderboard pilot

- The bilingual leaderboard uses generated wordmarks, a trophy entry, round player avatars, and hidden scroll chrome. Godot checks at 360 × 800 and 432 × 769 verified cached opening, wheel scroll, preserved offset, stage 0 display, and refresh failure. Apps Script version 3 passed the deployed health check. Stage 0, ties and the cutoff passed a local script read test with simulated accounts.
- The registration request shows three bouncing dots with a clear backdrop. Desktop Godot at 360 × 800 verified the animation, successful dismissal and form restoration with the same nickname after a simulated connection failure.
- Verified the eight Apps Script headers in the private Sheet's `User Account!A1:H1`. The [pilot script](../tools/leaderboard/Code.gs) provides registration, resume, progress, Top 100 and authenticated deletion. The deployed health request succeeded from Godot.
- The [Godot client](../game/online_account.gd) handles tutorial registration, authenticated campaign entry, progress sync and reconnect. The [leaderboard screen](../game/leaderboard_view.gd) shares the Settings artwork and transition. Desktop checks used isolated profiles and simulated players. Live writes, Android testing and trusted public scores are pending. See the [implementation plan](LEADERBOARD_SHEETS.md#registration-and-sync-implementation-plan).

## Adjacent swipe contact

- Releasing toward a matching tile already touching the picked tile at its final stop starts both ceramic cracks and the crack sound immediately. Training accepts a forward swipe for the guided tap pair when it produces the same board. Godot 4.7.2 passed seven isolated release cases covering the Training 2 layout, all four directions, return cancellation and the delayed approach across a gap.

- Releasing a drag inside the pickup cell now cancels the preview. A plain tap still clears an adjacent pair, and a drag released outside the pickup cell still uses its matching target. Godot 4.7.2 passed 87 input and replay checks at each of 360 × 800 and 432 × 769, including returns to the center and edge of the pickup cell, an outside-edge release, and a fresh tap after cancellation. Android verification remains pending.

- A held campaign drag highlights one partner. The pointer's side relative to the stop cell can switch the target without changing the movement axis. The saved move records the chosen direction for replay. Godot 4.7.2 passed 78 checks at each of 360 × 800 and 432 × 769, including left and right steering, perpendicular steering, a sole match, blocked lines, midpoints and replay. Shipped in Android 1.09. Handset verification remains pending.

- Drag release now scans through open cells in the last swipe direction, its reverse, and then the perpendicular directions. The first tile blocks each scan. Near a midpoint, a second reachable stop can supply the match. The moving tile crosses the gap before the ceramic impact. Godot 4.7.2 passed 65 mouse and touch checks at each of 360 × 800 and 432 × 769, including blockers, reversed priority, midpoint fallback, and replay. The authored campaign verifier passed 250 stages and 29,583 clears. Android testing is pending.

- A released drag checks the four edge-sharing cells at its nearest reachable stop. A match settles the group and plays a short approach and ceramic impact. A miss restores the group. A moving forward partner saves a `shifted_pair` action, and earlier actions replay with their original rules. Godot 4.7.2 passed 42 mouse and touch checks at each of 360 × 800 and 432 × 769. The campaign verifier replayed 250 stages and 29,583 clears. Android testing is pending.

- A held swipe toward an identical tile that started immediately ahead now clears that original pair on release if the shifted preview has no legal match. Both tiles use the existing ceramic impact animation. Godot 4.7.2 at 360 × 800 and 432 × 769 checked Training 2 with injected touch, the following guided slide, four-direction mouse releases, and a nonmatching release. Android handset review remains open.

## Home settings and deadlock backdrop · 2026-12-01

- On 2026-12-02, assigned `MarmotaSansSC.ttf` to the shared theme for both locales. The 1.11 snapshot reproduced the missing English-mode font. The updated desktop build rendered the Settings language button and all 99 companion names plus a mixed Chinese/English nickname across `en → zh_CN → en`. Android 1.12 rendered the language button in English Settings on the emulator.

- The Home menu icon shrinks and fades during the Settings reveal. On return it fades up from a smaller size, overshoots, and settles before input resumes. Godot desktop checked fade, overshoot and normal size at 360 × 800 and 432 × 769.

- Home and Settings transition using the Settings illustration itself. A curved soft edge reveals or retracts the artwork over 0.68 seconds, with a separate fade for the controls. Godot 4.7.2 Mobile/D3D12 at 360 × 800 and 432 × 769 verified opening, Back, keyboard return, and the independent gameplay curtain. Android timing remains open.

- Polished Home spacing and the settings controls, added a readable scrolling terms card, and rebuilt the Chinese font subset to cover all 15 sections. Corrected scene groups so the five-step sliders control the music, tile crack and chime. Desktop Godot 4.7.2 Mobile/D3D12 at 360 × 800 and 432 × 769 accepted injected menu clicks and slider drags, wrote the selected steps, switched to Chinese inside Settings, and consumed backdrop clicks on both deadlock dialogs. Preview captures show [Home](../reference/art/interface/settings-polish-432x769-home.jpg), [Settings](../reference/art/interface/settings-polish-360x800-settings.jpg), and [Terms](../reference/art/interface/settings-polish-432x769-terms-zh.jpg). Physical Android touch, safe area and audio listening checks remain open.

- Lowered the Home title, hid its language button, and added an AI-generated top-right menu icon that opens a short-fade Settings page with matching warm-white illustrated artwork. The page moves the English/Simplified Chinese switch, adds five-step background-music and sound-effect sliders (both default to the middle; music is louder), and includes a bilingual scrollable 15-section Terms & Conditions draft. Volume choices persist locally. Runtime art is 52,920-byte 480 × 854 JPEG and 21,951-byte 128 × 128 PNG; generated sources and prompts are retained in the reference library.
- No Pairs Left and Stage Lost dialogs now ignore backdrop taps and offer an explicit Home action so accidental taps cannot exit to Home. A disposable Godot 4.7.2 project imported assets and loaded Main.tscn with no parse or runtime errors. Git diff whitespace check passed. Touch, visual layout and physical Android review remain pending. The Terms text is a draft: publisher identity, support contact, jurisdiction and a separate public privacy policy require review before store release.

## Drag release · 2026-12-01

- Captured drags now resolve at the tile's clamped stop when released beyond the board. A valid edge-sharing pair clears there, while a miss or cancelled touch restores the board. Returning to the pickup cell still checks for a zero-step match. Godot 4.7.2 passed 27 checks at each of 432 × 769 and 360 × 800 with injected touch and mouse, including overshoot in all four directions. Android verification is pending.

## Gameplay layout · 2026-12-01

- Reduced each gameplay side margin from 13 to 8 logical px and tightened tile and slot gaps with a 1.5 px minimum. At 360 × 800, the [Stage 1 preview](../reference/art/gameplay/stage1-wide-360.jpg) showed its tile bodies widen from 41.40 to 44.32 logical px with a 1.68 px gap. Godot Mobile/D3D12 passed outer-column pickup and a planned matching drag in Stages 1 and 165 at 360 × 800 and 432 × 769. The Android 15 emulator confirmed the wider Stage 1 board in version 1.06. Physical device verification is pending.

## Android release · 2026-12-02

- Released [Android 1.12](../builds/android/IHaveAMarmota-1.12.apk) with version code 13, the 1.11 package ID and certificate, and verified v2/v3 signatures. The export includes the shared bilingual font. Android 15 installed it over 1.11, displayed the English Settings language button, and resumed Training 2. The release snapshot passed the 99-name font check and all 64 packaged images met the size budget. [Private Drive copy](https://drive.google.com/file/d/1c6kZGq8yjRLDv9w0HEU_YH6jKutzfwN3/view) matched the local size of 70,269,759 bytes and had a single owner permission. Physical handset verification remains pending.

## Android release · 2026-12-01

- Exported [Android 1.11](../builds/android/IHaveAMarmota-1.11.apk) with version code 12, the 1.10 package ID and signing certificate, and APK v2/v3 signatures. The APK contains profile-bound saves, network hardening, and the localized NPC label and expanded font. The release snapshot passed security and companion UI probes. An Android 15 emulator covered 1.10 with 1.11 and resumed the existing Training 2 save. [Private Google Drive copy](https://drive.google.com/file/d/1QL0zIxHHiaAbhA4Z0k6-C-tbXqqcA8tK/view) matched the local 70,261,567-byte file and had one owner permission. Physical handset testing remains pending.
- Exported [Android 1.10](../builds/android/IHaveAMarmota-1.10.apk) with version code 11, campaign revision 18, and the new animated pair sounds. APK v2/v3, the 1.09 signing certificate, clean archive contents, and all 64 packaged images passed verification. An Android 15 emulator upgraded the signed 1.09 build, launched Home, and cleared a training pair by touch. Physical handset and campaign save resume remain unverified in the APK. [Private Google Drive copy](https://drive.google.com/file/d/1_JtGzro1RxQuS6shCNPEcK2K71M0yXMT/view) matched the local 70,236,991-byte file and had one owner permission.
- Rebuilt [Android 1.09](../builds/android/IHaveAMarmota-1.09.apk) with version code 10 after the drag steering and return-to-pickup changes. Godot imported and launched the release snapshot. APK v2/v3, package ID, 1.08 signer continuity, archive integrity and an updated board script against the superseded 1.09 candidate passed. Google Drive confirmed the 70,286,938-byte file with owner-only access. Android handset acceptance remains pending.
- Exported [Android 1.08](../builds/android/IHaveAMarmota-1.08.apk) with version code 9, the 1.07 package ID and the same release certificate. APK v2/v3 signatures and archive checks passed. The package contains online account code, the bilingual leaderboard assets and Android internet permission. Google Drive readback confirmed owner-only access and the matching 68,242,812-byte size. Android handset acceptance remains pending.
- Exported `IHaveAMarmota-1.07.apk` with Android version code 8 from a clean snapshot of the current project, using the existing release signing identity. Godot export and APK Signature Scheme v2/v3 verification passed; package ID and version metadata match the project. The game payload differs from 1.06. Uploaded to the private My Drive root and confirmed the listed size matches the local 67,626,269-byte APK. No Android device was connected for runtime verification. [APK](../builds/android/IHaveAMarmota-1.07.apk) · [Google Drive](https://drive.google.com/file/d/1pl-6eloyeWrxwNnMbKbdJqGSMsO9tNoo/view?usp=drivesdk)
- Exported [IHaveAMarmota 1.06](../builds/android/IHaveAMarmota-1.06.apk) with Android version code 7 and the same signing identity as 1.05. An offline Android 15 emulator at 480 × 1066 upgraded from 1.05, reopened the same saved Stage 1 board with 118 tiles and the same tool balances, and cleared a coffee pair by swipe.
- Exported [IHaveAMarmota 1.05](../builds/android/IHaveAMarmota-1.05.apk) with Android version code 6 and new ImageGen launcher art. The package has classic and adaptive icon resources. Signature v2/v3, signer continuity from 1.04 and installation over 1.04 passed. [Android 15 App info](../reference/art/app-icon/installed-icon.png) displayed the masked mascot and woodland. The export snapshot passed its image budget. Google Drive recorded owner-only access and a matching 67,626,269 bytes. [Private APK](https://drive.google.com/file/d/19GdtLjrkxc65oH49hXVKvEk-mzs2zGJP/view).
- Added the [development handoff](PROJECT_HANDOFF.md), mapping every project Markdown file and summarizing the original requests, superseded mechanics, implemented work, tools and open services. The [updated workflow](WORKFLOW.md#work-from-the-latest-decision) links rules, art, verification and release. The shared Codex Godot skill and workflow catalog link the reusable portrait puzzle procedure.

- Exported [IHaveAMarmota 1.04](../builds/android/IHaveAMarmota-1.04.apk) with Android version code 5. APK v2/v3 checks passed with the same signer as 1.03. The Android 15 emulator installed it over 1.03 and reached Home and Stage 1. Google Drive reported a matching size of 65,806,908 bytes and owner-only access. [Private APK](https://drive.google.com/file/d/19keHxJ0st_W1tnGhoUGy9T2byZCI4NGp/view).

## Historical foundations · 2026-11-29

- `project.godot` identifies `IHaveAMarmota`. The project has an icon and starter settings. Inspection found no main scene, gameplay scripts or export presets. Git is not initialized in this folder.
- Current settings name Godot feature version `4.7`, Mobile renderer, D3D12 on Windows, `canvas_items` stretching with `expand`, and Jolt for optional 3D physics. The folder named `D:\Program Files\Godot_v4.7.2-stable_win64.exe` contains editor and console binaries. Console `--version` reported `4.7.2.stable.official.ed1daf0bf` and the Windows editor process title matched the project.
- A disposable copy of the starter config and SVG passed Godot console `--import`, `--check-only --script` and a headless `Node2D` scene run (all exit 0). The scene loaded its imported 128 × 128 texture and printed `MARMOTA_2D_PROBE_OK`. This proves the local CLI, GDScript and 2D resource loading path. Visual and device checks are still open.
- A fresh `codex debug prompt-input` from the project root included the root instructions and links to the knowledge index and project progress. The project directs Codex to read those links on startup.

## Current milestone · 2026-11-30

- Releasing a dragged tile at its origin can clear an edge-sharing match in zero steps. Training accepts a tap or a zero-step drag for the guided pair and still requires the planned landing for a slide lesson. Godot verified the Training 1 acorns after both a blocked drag and a return to origin, plus a campaign clear and diagonal and two-cell rejection, at 432 × 769 and 360 × 800.

- Matching now requires an edge-sharing equal tile, while the held tile highlights equal tiles in all eight neighboring cells. Checked all eight near and two-cell directions, diagonal release, cardinal group clear and auto-Hint in Godot. The three tutorial routes, 10,001 campaign layouts and 1,440 Shuffle layouts replayed successfully. Revision 14 restarts older active boards and preserves unlocks and charges. Android verification is pending. See [drag cases](GROUP_DRAG_CASES.md).

- A held tile restores its group and can switch axes after entering the enlarged return zone. Godot Mobile/D3D12 checked both axis transitions, blocking, final-lane replay, off-center release and ordinary mouse taps at 432 × 769 and 360 × 800. See [drag cases](GROUP_DRAG_CASES.md#press-preview-and-release).

- Stage 1 now starts with [118 tiles and 20 symbol kinds](../reference/art/gameplay/stage1-20-symbols-432.jpg). Bow and pear replace the starting berries and pine cone, and toy wagon and hedgehog add two kinds. Berries and pine cone return at Stages 4 and 6. The [progression](PAIR_SLIDE_GAMEPLAY.md#symbol-progression) adds one kind per stage through Stage 37 and retains the Stage 42 increase with blueberry. Godot replayed 10,001 stages and 140 alternate layouts. Desktop rendering, 33 compatible save layouts and 30 unchanged later layouts passed. Android verification is pending.

- Added 17 ImageGen tile faces to the [campaign progression](PAIR_SLIDE_GAMEPLAY.md#symbol-progression), including the five requested debuts at Stages 2, 3, 5, 7 and 9. The active palette reaches 65 at Stage 165. Godot Mobile/D3D12 rendered all new faces, verified Hint and Undo, and checked save restoration and grid migration at 432 × 769 and 360 × 800. The current campaign verifier replayed 10,001 stages, 1,248,458 pair clears and 140 alternate layouts. Shuffle passed 1,440 layouts. A 304-layout difficulty sample measured early, middle and late opening choices. The 24 tested compatible revision 10 layouts matched the earlier version exactly. See [Stage 9](../reference/art/gameplay/stage-9-new-palette-432.jpg), [Stage 165](../reference/art/gameplay/stage-165-new-palette-360.jpg) and the [atlas record](PANTRY_IMAGE_ASSETS.md#mobile-image-budget). Both new PNGs are under 200 KB. The image audit still flags the existing match-guide reference source. Android verification is pending.

- Increased [early grid growth](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation) to every three stages from 2 through 20, then spaced the next increases to Stages 35, 55 and 80. Godot verified 3,920 recipes, 10,001 seeded stages and 1,248,458 pair clears. The revised Stage 57 symbol debut passed 96 seeded layouts across Stages 55–57. At 432 × 769 and 360 × 800, touch cleared a pair on Stage 5's 11 × 13 board. Older attempts resumed on Stages 1 and 80 and restarted on the resized Stages 5 and 79 with unlocks and charges retained.

- Added a [ceramic crack](../game/audio/tile-crack.wav) at tile contact and [Pantry at Dusk](../../.marmota-cleanup-2026-12-08/archive/game/audio/pantry-at-dusk.ogg), a quiet 50.53-second original loop. Godot 4.7.2 Mobile/D3D12 passed at 432 × 769 and 360 × 800. Tap, drag and Hint each played one crack at impact. Rejected input stayed silent and pause held the approach. The music looped, kept its position into Stage 1 and resumed on focus return. The recorded mix had headroom at both sizes. Headless startup and shutdown passed with music disabled for headless runs. Android audio verification is pending.

- New campaign openings use a persisted random seed, with zero orthogonally adjacent matching tiles and a verified route to empty. Stage 1 starts with 118 tiles. The [first opening](../reference/art/gameplay/stage1-opening-first-432.jpg) and [restart](../reference/art/gameplay/stage1-opening-restarted-432.jpg) show different tile and gap positions. Godot replayed 10,001 stages, 1,247,271 pair clears, 140 alternate seeds and 3,920 grid recipes. Both 432 × 769 and 360 × 800 passed stage entry, Pause Restart, Stage Clear Replay, relaunch, legacy save resume, and Reset All followed by Training Ground. The Shuffle verifier passed 1,080 layouts. Android verification is pending.

- Capped the campaign at 14 × 18 from Stage 80 and added [ten-stage grid growth](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation). Godot replayed 3,920 grid recipes across 35 sizes and both opening formats. It cleared 120 separate 13 × 17 boards with 218 tiles each in the current format and confirmed that the parity-only format can clear 220. The current campaign replay passed 10,001 stages and 1,247,271 pair clears. Shuffle passed 1,080 seeded cases at nine stage checkpoints. At 432 × 769 and 360 × 800, the game rendered the new sizes, accepted touch on odd-area Stage 30, and checked legacy and seeded save restoration. Compatible attempts resumed, resized attempts restarted, and unlocks and charges carried forward. See the [portrait captures](../reference/art/gameplay/stage-grid-growth.jpg).

- Added a short [animated match arrow](../reference/art/gameplay/match-guide-arrow-preview.jpg) for Training and campaign Hint. Tap guidance runs directly between the matched tiles. Drag guidance shows the landing cell first, then the matching tile. Godot 4.7.2 Mobile/D3D12 checked both legs with rendered pixel measurements at 432 × 769 and 360 × 800. Campaign Hint spent one charge, cleared one pair and restored board input at both sizes. A fresh 360 × 800 run cleared all three lessons with simulated touch and persisted Stage 1 entry. Android verification for this arrow is pending.

- The [maple transition](../game/leaf_transition.gd) now keeps foreground leaves descending through full cover and the reveal while their opacity decreases to zero. Godot 4.7.2 Mobile/D3D12 checked rendered leaf positions and brightness at 432 × 769 and 360 × 800. The opaque hold matched pixel for pixel above cyan and magenta screens, with a single scene swap behind it.

- Added the [Training Ground](PLAYER_FLOW_AND_RETRIES.md#training-ground) with 2 × 2, 3 × 3 and 4 × 4 boards and two Marmota tiles per lesson. Godot Desktop verified first play, legacy campaign bypass, confirmed reset, saved lesson checkpoints and automatic Stage 1 entry in English and Simplified Chinese. An offline Android 15 test build at 480 × 1066 cleared Lessons 1 and 2, retained the Training 3 checkpoint during an in-place update, completed the group slide and two remaining matches, and entered Stage 1 through the maple transition after the congratulations popup. [Training preview](../reference/art/gameplay/training-preview.jpg).

- Added [rounded tile highlights](../reference/art/gameplay/tile-rounded-halo.jpg) with a wider soft halo and a 1.2-second pulse for the held tile and its matching partner. Godot Mobile/D3D12 verified the animation, cancellation, Hint and dense-board selection at 432 × 769 and 360 × 800. Pixel samples confirmed visible changes between the bright and soft phases in both highlight colours.

- New campaigns start with three charges each for Hint, Undo and Shuffle. Each campaign clear saves one random tool charge and shows a [gold +1 on the awarded button](../reference/art/gameplay/stage1-tool-reward-432.jpg) before Stage Clear. Godot Mobile/D3D12 passed all three reward outcomes, replay, loss, restart, relaunch, older saves and reset at 432 × 769 and 360 × 800. A full Stage 1 replay applied all 60 matches and used Next Stage to carry the reward into Stage 2. Android verification is pending.

- A valid drag release that misses both snap candidates now checks the picked tile's starting cell in all four directions. A matching pair clears there while the other dragged tiles return to their starting cells. Godot Mobile/D3D12 passed 26 injected touch checks at each of 432 × 769 and 360 × 800, including blockers, cancellation, snap priority, return motion and saved replay.

- Hint now [zooms in on the pair](../reference/art/gameplay/camera-hint-close-432.jpg), follows the automatic move and holds through the [shatter](../reference/art/gameplay/camera-hint-shatter-360.jpg). The view resets before input or Stage Clear. Godot Mobile/D3D12 verified 432 × 769 and 360 × 800, including a five-cell slide, a far-edge pair, pause and resume, restart, manual matching and the Training Ground scene. Fixed the two in-progress tutorial parse errors that blocked Main from loading. The 250-stage replay passed 37,432 clears. Android verification remains open.

- Removed the separate tile icon strip below the Home language button. Godot Mobile/D3D12 checked all ten wallpapers, the language switch, the stage picker, and entry into Stage 1 at 432 × 769 and 360 × 800. See the [updated Home screen](../reference/art/interface/home-no-tile-strip-432.jpg).

- Updated the [three board tools](PAIR_SLIDE_GAMEPLAY.md#gameplay-tools). Godot 4.7.2 Mobile/D3D12 verified automatic Hint, a two-step group slide, 48 total shards, pause, the final mascot celebration, animated Undo, and all three saved shuffle formats at 432 × 769 and 360 × 800. The [shuffle verifier](../tools/verify_single_pair_shuffle.gd) checked 840 seeded layouts for exactly one orthogonally adjacent pair, preserved tile IDs, and a route to empty. A separate probe generated 24 solvable layouts from a deadlock and checked manual tap, rejected drop and Undo after Shuffle. The campaign replay passed 10,001 stages and 1,689,908 clears. See [Hint](../reference/art/gameplay/board-tools-hint-arrow-432.png), [impact](../reference/art/gameplay/board-tools-hint-shards-432.png) and [Undo](../reference/art/gameplay/board-tools-undo-highlight-432.png). Android verification for this change is pending.

- Applied the [mobile image budget](PANTRY_IMAGE_ASSETS.md#mobile-image-budget) to the initial inventory of 226 images. Resized or re-encoded 46 and removed 101 obsolete images after verifying the external recovery archive. Godot project image files fell from 50,663,741 to 5,389,827 bytes. The Mobile/D3D12 build checked both portrait sizes, all tile faces, stage selection, both wordmarks, the 12-frame mascot animation and the 16 × 22 board. The headless replay passed 250 stages and 37,432 clears.
- Measured the current 20-sprite maple trail against the 1,242-sprite curtain on Windows Mobile/D3D12 at 432 × 769. The transition's draw CPU p95 fell from 3.544 ms to 0.094 ms. Five measured cycles per version excluded the warm-up cycle. Full cover matched on contrasting backgrounds over eight runs at each of 432 × 769, 360 × 800 and 960 × 540. Handset frame timing remains open.
- The isolated Android debug APK fell from 96,124,372 to 70,020,926 bytes. APK v2/v3 signing and archive checks passed. An offline Android 15 emulator at 480 × 1066 used touch to open stage selection and then enter Stage 1 through the maple trail on Mobile Vulkan.

- The [campaign symbol ramp](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation) keeps the five Stage 1 objects on every board and adds one new object per stage through Stage 31, reaching 48 symbol kinds. The [Stage 2 capture](../reference/art/gameplay/stage2-19-symbols-432.png) shows 120 tiles and 19 kinds. Godot replayed 10,001 full boards and 1,689,908 pair clears. A 432 × 769 desktop probe checked nine stage milestones, retained an existing Stage 1 attempt, and reset earlier Stage 2 and Stage 121 layouts with their unlocks intact. This ramp has desktop verification.

- Added the generated [maple trail stage transition](../reference/art/transitions/maple-trail-preview.jpg). It combines one 450 × 800 landscape with twenty foreground sprites. Godot 4.7.2 Mobile/D3D12 passed at actual window sizes 432 × 769, 360 × 800 and 480 × 891. Pixel comparisons over contrasting backgrounds proved full cover before the scene swap. The test entered Stage 1, advanced to Stage 2 and returned Home with input restored after each reveal. The extended fall was timed at 1.88 seconds and the full transition at 3.07 seconds on both 432 × 769 and 360 × 800. Handset performance remains open.

- Fixed [Hint, Undo and Shuffle](PAIR_SLIDE_GAMEPLAY.md#gameplay-tools). Desktop Godot verified a fallback Hint on a board with a legal match and no proven win, no extra charge for repeating a visible hint, and exact Undo after a match and a shuffle. Both new and legacy saved shuffle records replayed to their expected cells.

- The [signed Android 1.03 APK](../builds/android/IHaveAMarmota-1.03.apk) keeps the 1.02 campaign data and signer for existing saves. Its 240 seeded tests cover six full and half-cleared boards through Stage 10,000. All layouts moved every tile and replayed to empty. Identical adjacent neighbors fell from 21,054 to 11,694. An Android 15 offline upgrade resumed Stage 1 at 116 tiles, showed an actual pair when Hint was tapped, shuffled and restored the previous board with Undo. The APK passed v2/v3 signing and archive checks.

- [Stage 1](../reference/art/gameplay/stage1-18-symbols-432.png) now has 120 tiles and 18 symbols. It includes five new object faces and pairs of all four animated Marmota variants. Godot Mobile/D3D12 verified the 432 × 769 board, all 25 new-object match combinations, and the correct surprise portrait and chime for each mascot via tap and swipe. The 250-stage replay passed all ten winning Stage 1 starts and the Stage 2–250 layout and replay checksum matched the earlier snapshot. Layout revision 8 applies to Stage 1.
- Added [tap-to-match](PAIR_SLIDE_GAMEPLAY.md#tap-to-match) for touch and mouse. The selected tile clears its closest visible identical partner along a row or column using a zero-step move. Godot Mobile/D3D12 verified four directions, gaps, blockers, ties, drag, Undo and save replay at 432 × 769 and 360 × 800. The matching 1.02 campaign verifier replayed 250 stages and 37,432 clears.

- The [signed 1.02 APK](../builds/android/IHaveAMarmota-1.02.apk) uses the same signer and stage revisions as 1.01 for save compatibility. Android 15 upgraded offline, resumed Stage 1 at 118 tiles, then a single tap reduced the count to 116. The APK passed v2/v3 signature and archive checks. Drive reported owner-only permissions and a matching 90,348,004-byte size.

- Exported [signed Android APK 1.01](../builds/android/IHaveAMarmota-1.01.apk) with Godot 4.7.2. APK v2/v3 signatures, `arm64-v8a` and `x86_64`, Android API 24 minimum and API 36 target, portrait orientation and disabled backup passed inspection. The clean archive passed the application resource allowlist. The Android 15 emulator rejected debug access, opened without network access, cleared one pair in Stage 1, then resumed at 118 tiles after relaunch and reinstall with the same signer. Drive reported owner-only permission and a matching 90,348,004-byte file size for the private copy.

- Added [authenticated offline saves](TECHNICAL_DESIGN.md#offline-progress-protection). A same-signer Android upgrade migrated the older installation to the protected files. Thirteen isolated Godot checks covered migration, exact move replay and charges, rejection of changed bytes, recovery from the previous save, and confirmed reset after both copies fail.

- [Packed campaign](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation) fills every slot before play. Godot verified 10,001 layouts and 1,689,908 pair clears. Stage 1 has 120 tiles in a 10 × 12 grid. Each of its ten opening pairs individually replays to a win, and Hint works after each. Stage 109 onward starts with one winning pair. Swapping later moves 4 and 5 on Stage 109 still clears it, so a unique complete winning sequence remains open. A legacy-save check preserved unlocks when an active layout reset. See [Stage 1](../reference/art/gameplay/stage-1-packed.png) and [Stage 109](../reference/art/gameplay/stage-109-packed.png).
- The [mascot celebration](../reference/art/gameplay/mascot-portrait-aura.png) fades the lower portrait into the board and expands a gold ring past the viewport before it dissolves. A 432 × 769 Godot Mobile/D3D12 run checked the live effect, sampled the lower portrait pixel with and without the fade, and confirmed the overlay disappears at the end.
- The gameplay screen uses quieter empty slots, slightly larger tile symbols, aligned stage info and Pause, and larger tool targets. Compare the same [Stage 3 midgame board](../reference/art/gameplay/board-polish-comparison.jpg) at 432 × 769 and the [16 × 22 Stage 101 board](../reference/art/gameplay/board-polish-stage101.png) at 360 × 800. [Visual review sources](VISUAL_EFFECTS.md) cover contrast, clarity and handheld layout.

- Fractional drags can settle at a nearby matching cell, including a downward drop with a banana to either side. Godot Mobile/D3D12 passed 24 injected touch and replay checks at both 432 × 769 and 360 × 800. The current campaign verifier replayed 250 stages and 37,432 clears. The debug build passed APK v2/v3 signature checks and a Stage 2 swipe cleared two tiles on the [Android 15 emulator at 480 × 1066](../reference/art/gameplay/board-polish-android.png). See [release cases](GROUP_DRAG_CASES.md).

- Home uses separate generated wordmarks for [English](../reference/art/interface/home-en-432x769.png) and [Simplified Chinese](../reference/art/interface/home-zh-432x769.png). The language control switches both the image and exact accessible title immediately. Godot verified both directions and portrait fit at 432 × 769 and 360 × 800. The Android debug build passed v2/v3 signing and the emulator switched to [the Chinese title](../reference/art/interface/android-title-switch.png) by touch.

- Wallpaper loading opens Home directly. Stage changes keep the leaf curtain, which now uses staggered arrival, eased fading and curved wind paths in roughly 2.13 seconds. Godot verified full cover before switching at 432 × 769 and 360 × 800. See the [entry](../reference/art/interface/maple-arrive-432x769.png) and [reveal](../reference/art/interface/maple-reveal-432x769.png).
- Home, stage selection, the board controls, pause, reset and results use a shared porcelain and spruce theme. The 5 × 4 stage grid uses 24 logical pixels of panel inset, 10-pixel gutters and 60-pixel cards. Godot checked English and Chinese, paging, locked states, outside-tap dismissal, reset cancellation and a 16 × 22 board. See the [Chinese stage picker](../reference/art/interface/stages-zh-432x769.png) and [gameplay](../reference/art/interface/game-432x769.png).
- The Godot checks reached every rim color on its first stage and the return to mint at Stage 46. For each body, the upper-face pixels are identical in all ten colors. See [honey Stage 24](../reference/art/interface/finish-24-432x769.png) and [aqua Stage 42](../reference/art/interface/finish-42-432x769.png).
- The current debug APK passed v2/v3 signing and the Android 15 emulator opened [Home](../reference/art/interface/android-ui-home.png), the [stage picker](../reference/art/interface/android-ui-stages.png), [Stage 2](../reference/art/interface/android-ui-board.png) and [Pause](../reference/art/interface/android-ui-pause.png) by touch at 480 × 1066. The campaign smoke check passed 250 stages, 25,773 clears and 10 single-pair checkpoints.

- Added four [Marmota tile symbols](PAIR_SLIDE_GAMEPLAY.md#marmota-tile-symbols) across Stages 1, 5, 10 and 20, with one outfit variant rotating out every fourth stage from 24. At 432 × 769, Godot Mobile/D3D12 checked 11 stage milestones, all 16 same-variant and cross-variant match cases, four motion loops and pause. The campaign verifier passed 10,001 layouts, 1,183,866 clears and 760 forced-pair checkpoints. A legacy-save probe preserved unlocks and restarted the active attempt for both earlier layout revisions. See [Stage 1](../reference/art/gameplay/marmota-symbols-stage01.png) and [Stage 20](../reference/art/gameplay/marmota-symbols-stage20.png).
- [Marmota match celebration](../reference/art/gameplay/marmota-ceramic-celebration.png) appears over the board as the matching outfit's tiles break. Headless and 432 × 769 Windows Mobile/D3D12 runs checked all four portraits, the chime playing, pause, regular and mismatched pairs, and Stage Clear following a final mascot pair.
- The [Orchard Storm wallpaper](../game/art/title-orchard-storm.jpg) replaces Orchard Picnic in the startup rotation. A clean Windows Mobile/D3D12 run at 432 × 769 forced that slot and confirmed the same texture reached Home. See the [startup capture](../reference/art/wallpapers-portrait/orchard-storm-startup-432.png).
- Startup and Home now share one of ten native portrait wallpapers with wider illustrated environments, varied marmot actions and alpine animal companions. The ten playable JPEGs total 1,890,379 bytes. Godot Mobile/D3D12 exercised 80 random selections and all ten occurred with no consecutive repeats. At 432 × 769, 360 × 800 and a 960 × 540 window, startup and Home rendered portrait and reused the same texture. See the [wallpaper gallery](../reference/art/wallpapers-portrait/portrait-wallpaper-gallery.jpg).
- The clustered maple curtain uses 1,242 sprites, down from 1,800. Its coverage leaves are about 29% smaller at the design size. The scene switches after complete leaf coverage, then the sprites tumble outward and fade. A cyan/magenta contrast probe found identical covered frames at all three sizes. See the [covered view](../reference/art/finishes/maple-cover-432.png).
- Three newly generated upright porcelain bodies have rounder corners and deeper bevels. The atlas carries [ten rim finishes](../reference/art/interface/ten-tile-finishes.jpg), with each stage taking a single color for alternating blocks of five and four stages. Mint returns at Stage 46. Empty board slots use rounded warm-neutral shapes.
- The rebuilt debug APK passed v2/v3 signing checks and declares portrait orientation. Android 15 at 480 × 1066 showed the portrait [loading screen](../reference/art/finishes/android-portrait-loading.png), reached Home and opened the saved [Stage 2](../reference/art/finishes/android-finish-board.png) through the leaf transition. The emulator showed several seconds of black before the first game frame. Physical handset frame timing remains open.

- Investigated the red texture preload and type-inference errors in [puzzle_board.gd](../game/puzzle_board.gd). A copy with a fresh import cache reproduced preload failures for both fruit atlases and the hint arrow before import. After import, the script parsed cleanly. A Windows Mobile/D3D12 run reached Home and Stage 1, checked all 40 tile faces and used Hint with zero errors or warnings. The 250-stage verifier passed 25,773 clears and 10 forced-pair checkpoints. See [error triage](GODOT_RUNBOOK.md#triage-red-editor-output).
- The [startup scene](../game/Startup.tscn) draws the selected wallpaper before starting the background game load. It shows a small `1.00` version in the top-right safe area and the animated gold progress bar at the bottom. The bar finishes after the game scene loads and the three-second minimum passes. The display version comes from [project.godot](../project.godot).
- The picked tile alone matches. Godot Mobile/D3D12 checked all four approach directions, nearest-match selection, a companion-only miss, fractional touch drag, the ceramic collision and save replay at 432 × 769 and 360 × 800. The new gold hint arrow kept repeating until a move committed.
- Two columns and two rows were added to every grid tier. Stage 1 starts with 68 tiles and nine face types, including cherries, orange, banana and fig. Stage 79 reaches 40 face types. The maximum grid is 16 × 22. The Godot campaign verifier passed 10,001 distinct layouts, 1,183,866 clears and 760 single-pair halfway checkpoints. Older active attempts restart on the updated layout with prior unlocks retained.
- Thirty-two seeded shuffles produced different layouts with mixed pair orientations, moved every tile and replayed to an empty board. The animation launches quickly and settles over about 3.4 seconds.

## Previous gameplay and visual milestone · 2026-11-30

- Verified the wind-driven maple curtain on Windows Mobile/D3D12 at 432 × 769 and 360 × 800. The visual probe counted 300 leaves, including 19 lime, 19 sage, 19 sugar maple and 18 trident maple. Every two consecutive rows include all four green designs. The stage swapped after full cover and the full effect took 1.30–1.32 seconds. The original captures are in the recovery archive.
- The shuffle settled in 1.60–1.63 seconds with three full turns per tile and an eased landing. The same render checks captured the [drag outline](../reference/art/gameplay/pantry-drag-glow-432.png) and [pair-clear motes](../reference/art/gameplay/pantry-match-motes-432.png). The [visual effects guide](VISUAL_EFFECTS.md) records ambient light, shadows, borders, glow, gradients and particles, with repeat checks at each visual milestone.
- The updated Godot verifier replayed 10,001 layouts, 929,645 clears and 760 forced-pair checkpoints through both the resolver and the free-drag replay path. The [request tracker](REQUEST_TRACKER.md) records the latest decisions and the earlier requests they supersede.
- English and Simplified Chinese switch from Home and persist in a separate preference file. A narrow portrait playthrough cleared Stage 1, unlocked Stage 2 and advanced the 12-frame mascot loop inside Stage Clear. See [Chinese Home](../reference/art/gameplay/pantry-home-zh-360.png) and [Stage Clear](../reference/art/gameplay/pantry-stage-clear-zh-360.png).
- A disposable copy of Git-visible sources imported and exported with Godot 4.7.2. `builds/android/IHaveAMarmota-debug.apk` passes APK Signature Scheme v2 and v3 verification and packages `arm64-v8a` and `x86_64`. The [runbook](GODOT_RUNBOOK.md) records the installed toolchain and the debug-only workaround for Godot's emulator presentation bug.
- The offline Android 15 emulator ran the Mobile Vulkan renderer at 480 × 1066 with a 128 px top cutout. The HUD was below that cutout. Native touch spent a Hint, cleared a pair, shuffled and saved the tool charges. Returning from Android Home displayed [Pause](../reference/art/gameplay/marmota-android-resume-pause.png). Restart restored the opening. All 23 touch matches cleared Stage 1 and unlocked Stage 2. [Stage Clear](../reference/art/gameplay/marmota-android-stage-clear.png), [maple cover](../reference/art/gameplay/marmota-android-maple.png), [Stage 2](../reference/art/gameplay/marmota-android-stage2.png)
- A second full campaign check replayed all 10,001 layouts and confirmed 929,645 pair clears and 760 forced-pair checkpoints. Physical handset timing and release sign-off remain separate from emulator QA. Google Sheets/Apps Script and rewarded retries are reserved integrations.
- Added tap-to-dismiss backdrops to the stage picker and game dialogs. Godot's mouse input check passed picker paging, reset cancellation, restart cancellation, pause, results, and no click-through. Android 15 touch confirmed the picker closes, an outside tap cancels reset with progress intact, and an outside tap over Hint resumes play without spending the charge.
- The first drag direction now locks the row or column. Reversing through the press point restores the original group and previews the opposite group. Only exact matching drops commit. Godot verified gap boundaries, horizontal and vertical locking, reversal, rollback, retained companions and both save formats. The full campaign replay passed 10,001 layouts, 929,645 clears and 760 forced-pair checkpoints with the new evaluator. Android 15 verified unmatched rollback, axis locking, a committed Stage 1 match, and Undo.
- Reviewed all 15 player screenshots and added the [ceramic impact](PAIR_SLIDE_GAMEPLAY.md#pair-clear-animation). Windows Godot 4.7.2 verified 432 × 769 and 360 × 800, including one-pointer ownership, the eased return without a save, approach on all four match directions, and fixed surviving companions. See the [approach](../reference/art/gameplay/ceramic-approach-432.png), [cracked tiles](../reference/art/gameplay/ceramic-crack-432.png), and [fragments](../reference/art/gameplay/ceramic-shards-432.png). The signed Android 15 emulator build saved a native matching swipe and saved no move for the unmatched swipe.
- Reworked the board tools with centered gold enamel icons on pale-gold buttons, neutral disabled buttons and compact charge counts. Render checks at 432 × 769 and 360 × 800 passed centered alpha bounds, equal touch targets, Hint consumption and Undo state changes. [Toolbar](../reference/art/gameplay/marmota-gold-toolbar-432.png)

## Endless campaign milestone · 2026-11-30

The offline campaign keeps its existing 120 stages and creates later boards on demand. Seeded shape variants and pair-preserving symbol splits increase variety to 22 symbols and keep the 14 × 20 maximum. The winning route is available at every state along the witness. Stage 10,000 is a milestone and the player can continue afterward.

- Godot 4.7.2 verified 10,001 distinct layouts and 929,645 pair clears. Each opening passed the four-direction clear-line check. All 760 challenge checkpoints checked had exactly one distinct legal pair at the halfway state of their recorded solutions.
- A 22-check UI probe verified continuous drag past a potential match, soft highlight, route-guided Hint, persistence of tool charges, shuffle/undo behavior and loss/restart. Fresh attempts use 3 Hint, 1 Undo and 1 Shuffle.
- The Windows Mobile/D3D12 renderer showed the 22-symbol [Stage 10,000](../reference/art/gameplay/endless-stage10000-360.png), [drag glow](../reference/art/gameplay/endless-drag-glow-432.png), [exhausted tools](../reference/art/gameplay/endless-exhausted-432.png) and [faster shuffle launch](../reference/art/gameplay/endless-shuffle-flight-432.png) at 432 × 769 and 360 × 800. Shuffle settled in about 3.4 seconds.
- At this milestone, handset checks and multilingual UI were still open. See the current milestone for the localization result.

## Foundation release · 2026-11-30

The offline build has 120 original stages from 8 × 10 through 14 × 20. It climbs six tiers, with repeat drops of one or two tiers and one-tier recovery per stage. The white board has warm-white cells and 20% opacity grass and clover. Group sliding, across-gap matches, Hint, Undo, animated Shuffle, local progress and the 5 × 4 image stage picker run from [Main.tscn](../game/Main.tscn) in Godot 4.7.2. See the [gameplay rules](PAIR_SLIDE_GAMEPLAY.md) and [Godot workflow](GODOT_PAIR_SLIDE_WORKFLOW.md).

- A clean import and startup in the active project reported zero errors. The isolated resolver replay cleared all 120 boards, 8,108 pairs and 3,265 group pushes. Every opening had zero visible same-symbol pairs. Four-direction probes covered gaps, blockers and overshoot. The gesture path passed simulated touch on Stages 1 and 120.
- The isolated UI check passed 20-tile picker navigation, disabled future stages, reset cancellation and confirmed reset. Shuffling displaced every tile across 120 tested seeds and kept the same IDs. Saved shuffle replay and Undo after a shuffle or a match passed.
- Windows Mobile/D3D12 verified 432 × 769 and 360 × 800 renders. Shuffle settled in about 3.39 seconds. At 360 × 800, the Stage 120 tile body is about 22 × 28 screen pixels. Review [Stage 1](../reference/art/gameplay/campaign-stage01-432.png), [Stage 120](../reference/art/gameplay/campaign-stage120-360.png), [stage picker](../reference/art/gameplay/campaign-stage-picker-432.png), [reset dialog](../reference/art/gameplay/campaign-reset-confirm-432.png) and [shuffle in progress](../reference/art/gameplay/campaign-shuffle-432.png).
- The updated campaign uses revision 3. Earlier attempts restart on the revised layout while retaining unlocks. The [generated resources and prompts](PANTRY_IMAGE_ASSETS.md) include new tile faces, the clover, stage squares, lock and board tools.
- The [gameplay research](GAMEPLAY_RESEARCH.md) records externally observed rules, source links and missing reference evidence. The [earlier eight-tile slide and tray fixtures](../reference/README.md) are independent experiments.
- Android touch, safe areas, native lifecycle and export still need device verification. [Google rewarded retries](PLAYER_FLOW_AND_RETRIES.md) and the [Sheets and Apps Script ladder](LEADERBOARD_SHEETS.md) remain integration designs.

## Art and motion verified · 2026-11-30

- The user selected [anime marmota v2](../reference/art/marmota-mascot-anime-v2.png) as the main art reference. The [art direction](ART_DIRECTION.md) now owns the palette, tile geometry and animation rules. The game assets contain the taller ivory and teal tile body and four separate 512 × 512 symbol textures.
- Godot 4.7.2 loaded both transparent mascot sprite sheets through their `SpriteFrames` resources in a disposable copy. Each has twelve 128 × 128 or 256 × 256 frames, 10 fps and looping enabled. GIF previews have the same frame counts and transparent corners. The earlier smaller versions were removed at the user's request.
- The user chose static mahjong tile art at exactly 0°. Godot verified the [tile preview](../assets/art/tiles/mahjong-tile-preview.tscn) at zero rotation and skew, with no animation player. The revised v3 source has richer ceramic shading at the same original resolution. The Mobile renderer produced and validated a [1024 × 1024 lossless PNG](../reference/art/mahjong-tile-upright-v3-preview.png). The playable scene falls back to v2 when v3 is absent.

## Version control · 2026-11-30

The [GitHub repository](https://github.com/georgexin01/i-have-a-marmota) is the destination for the Markdown backup. The local `.gitignore` allows project Markdown and the policy file itself. Game source, art under `assets/` and `reference/art/`, and builds are kept locally. Git verified the ignore rules and staged five formerly tracked non-Markdown files for removal from the index. Their local copies are intact. Publishing the backup remains pending. Links to local game files and screenshots require the full worktree.

## Open decisions

Brand title, drag threshold, difficulty playtests, additional languages and release targets need product review. The Android debug preset uses the provisional package ID `com.georgexin01.ihaveamarmota`. Confirm it before release, then verify portrait safe areas, touch, pause and resume, frame timing and APK acceptance on the target handset.
