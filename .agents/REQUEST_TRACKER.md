# Marmota request tracker

## 2026-12-16 — Campaign victory design

[Implemented the selected layout](PROJECT_PROGRESS.md#2026-12-16--campaign-victory-animation) with staggered stars, gold particles, rank movement and localized Hint or Shuffle reward flight. No new scoring rules.

## 2026-12-16 — Cached rank and reconnect

[Client and server checks](PROJECT_PROGRESS.md#2026-12-16--offline-rank-snapshots) passed locally. Existing online eligibility rules remain. Deploy Code.gs only with owner approval. Rebuild Android for client changes.

## 2026-12-16 — Two tools and seasonal home

Implemented direct labeled rewarded ads, removal of Undo, one random victory reward, popup readability and seasonal music. See [source checks](PROJECT_PROGRESS.md#2026-12-16--post-142-source-changes). Existing 1.42 binaries predate these changes.

## 2026-12-16 — 1.42 (46)

Prepare a signed universal APK and Closed Testing AAB with Google sample ads only. Owner handles upload. See [verification](PROJECT_PROGRESS.md#2026-12-16--142-46-closed-testing).

## 2026-12-16 — Milestone ads and tool glow

Source and desktop checks complete. Include the updated MarmotaDemoAds.java and tool_reward_glow.gd on next clean build. Validate Google sample playback on Android before distribution.

## 2026-12-16 — Godot timing substituted by request

Desktop timing and release files complete for 1.41 (45). Physical timing, installed APK and ad playback remain unverified. User handles Closed Testing upload.

## 2026-12-16 — Android timing gate and stages 1–200

Tail retry threshold now nine. Rebuild isolated stageqa fixtures for revision 53 and test 60/70/75/80/90 on a physical handset. Require playable by curtain and within 3000 ms. Only then prepare local APK and closed-test AAB. No upload.

## 2026-12-16 — Reduce repeated campaign endgames

Revision 54 rewires the tail and retries striped routes from one third and 53% when more than 18 aligned clears remain. Fresh and restored boards share opening hint commands. See [paired replay results](PROJECT_PROGRESS.md#2026-12-16--mixed-campaign-routes-revision-54). Growth is a selection target, not a guaranteed change in human difficulty. Android latency remains unmeasured.

## 2026-12-14 — Physical QA pending

1.39 isolated device APK at %LOCALAPPDATA%/MarmotaToolchain/mar139-device/device.apk passed campaign-consent, sample ID scan and backup disabled. Only use com.georgexin01.ihaveamarmota.adsqa after checking target device and package absence. Test home then QA button and verify all three earned/closed events, single grants, repeat rejection and next-stage reset. Never install the 1.40 distribution build for isolated QA. No upload.

## 2026-12-14 — 1.39 startup and ads

Fresh startup succeeded. Original Activity destruction trigger remains unknown. Isolated sample videos passed for all three tools and duplicate prevention. See [progress](PROJECT_PROGRESS.md). No runtime change or publication.

## 2026-12-14 — Developer site

Cloudflare policy and seller file verified. Play Store contact website was empty. Saving this field publishes immediately. Confirm separately before publication. AdMob verification pending.

## 2026-12-14 — Rewarded placement

Created the shared +1 unit in AdMob. No Play match for the closed track. Verify public developer site, app-ads.txt, approval and disclosures before switching builds. No live ad requests enabled.

## 2026-12-13 — 1.39 closed build

15 seconds is the unique rarest outcome at 1% throughout. Other timers remain 17–23 and 25 seconds. Verified every second through 900 seconds and tested cancellation and single-pair delivery. Owner uploads the AAB.

## 2026-12-13 — Courier timing

Added five seconds to appearance, repeat bounds/default, per-match delay, tool restart and all eight countdown outcomes in game/stage_courier.gd. Pressure schedule and animation durations unchanged.

## 2026-12-13 — Sample rewarded ads for closed testers

1.38 (42) signed APK/AAB prepared for owner upload. CAMPAIGN_TOOL_ADS_OK covers Hint, Undo and Shuffle once per tool per attempt, restart, cancellation, duplicate callbacks and the existing unavailable-ad fallback. Verify video delivery on Play-installed phones separately.

## 2026-12-13 · Android 1.37

Signed APK and Closed testing AAB delivered locally. See PROJECT_PROGRESS.md for verification. Owner uploads to Play Console.

## 2026-12-13 · Reduce mirrored layouts

Revision 53 staggers eligible edges while retaining opening taps, pressure targets and old attempts. Isolated mirror matches and direct follow-up clears remain possible. See PROJECT_PROGRESS.md for measured results.

## 2026-12-13 · Lower campaign pressure again

Revision 52 targets 30% below revision 51 on fresh attempts. Preserve progression parameters and existing attempts. See PROJECT_PROGRESS.md for measured variation.

## 2026-12-13 · Courier timing

game/stage_courier.gd uses 30s first, 40s repeat (30–40s), +2s per match, 20s tool delay. Countdown draws 12–18 or 20 seconds with probability curves at 0, 6 and 10 minutes.

## 2026-12-12 · Easier campaign starts

Revision 51 supersedes the single adjacent pair requirement on new attempts. See PROJECT_PROGRESS.md for seeded checks and limits. Existing saves retain their layout.

## 2026-12-12 · Training once

Only new guests take the course. Preserve unfinished guest lessons and suppress repeated introductions. Registered accounts and Reset All Stages skip training. See PLAYER_FLOW_AND_RETRIES.md.

## 2026-12-12 · Full boards without clusters

Revision 50 applies to new campaign starts and replay. The single adjacent pair is required to create sliding space. Continue preserves existing attempts. See PAIR_SLIDE_GAMEPLAY.md for the changed late-game geometry and verification.

## 2026-12-12 · Ambient Home and stage browser

Home animation ignores input. Align LIGHTS to the uncropped 140 × 240 reference for each Startup wallpaper. StagePicker retains six map stops. More Stage opens 20 stages per page with arrow navigation only. Selection still passes through Main's save and unlock checks.

## 2026-12-12 · Reusable stage map

Six nodes per page. Campaign wins animate the courier and sparks before the existing victory choices. The world repeats across pages and progression continues beyond milestone 10000. No change to saves or stage generation.

## 2026-12-12 · Christmas theme and planet preview

Startup and Home share Marmota Sleigh year-round. Original recording backed up in builds/marmot-morning-original.ogg. Stage selection unchanged pending map design feedback.

## 2026-12-12 · Ease campaign and preserve recovery stages

Revision 49 reduced greedy leftovers versus 48 on 298/300 sampled stages including all 46 previous regressions. All 30 recovery stages eased versus their preceding stage (mean 9.42%). Stages 20 and 50 exceeded their own older scores. Seven stages had more stuck greedy runs. Exact per-stage reductions and player win rates remain unverified. See [progress](PROJECT_PROGRESS.md).

- [Courtesy tool refill](PROJECT_PROGRESS.md#courtesy-tool-refill) shares the one-use allowance per tool per attempt with rewarded ads.

- [Pause actions](PROJECT_PROGRESS.md#pause-actions) share round controls and a borderless maple and misty hills background with recovery and loss dialogs. Recovery shows available Shuffle and Undo actions.

- [Revision 48](PROJECT_PROGRESS.md#revision-48) adds a recovery stage every ten levels and a capacity-limited rebound.

- [Revision 47](PROJECT_PROGRESS.md#revision-47) eases campaign entry and varies new layouts. Existing attempts keep their saved revision.

Record each user-facing change here or link to its owning project note. Use [project progress](PROJECT_PROGRESS.md) for the latest check and environment. Reopen an item when new evidence or a corrected specification changes it.

| Request | Current state | Evidence or remaining work |
|---|---|---|
| Prepare Android 1.36 APK and Closed testing AAB | Both signed packages verified at code 40, including byte-identical game content and the honey-jar fix | [Android 1.36 Closed testing candidate](PROJECT_PROGRESS.md#android-136-closed-testing-candidate--2026-12-11). Owner Play upload pending |
| Package all inherited stage updates for Android 1.34 and confirm upgrade from 1.33 | Signed APK and Closed testing AAB include all 83 catalogs. Android 15 in-place upgrade preserved the save and resumed Training 2 | [Android 1.34 Closed testing candidate](PROJECT_PROGRESS.md#android-134-closed-testing-candidate--2026-12-11). Owner Play upload pending |
| Fix the Stage 1 honey-jar countdown ending without a delivery | Reproduced 96→96. Godot and Android 15 verified 96→98 and both highlights on the reconstructed board. Signed 1.35 APK passed emulator upgrade | [Courier delivery after off-route moves](PROJECT_PROGRESS.md#courier-delivery-after-off-route-moves--2026-12-11) |
| Add one matching pair after the courier countdown and expire its green highlights | Godot and Android 15 passed delivery, timed glow expiry, normal Shuffle and exact save reload. Signed 1.34 APK passed the emulator update check | [Android 1.34 courier fix](PROJECT_PROGRESS.md#android-134-courier-fix--2026-12-11). Physical handset verification pending |
| Apply Stage 1 templates to the remaining 83 campaigns and measure picker-to-playable time on Android | Revision 46 covers all 83 stages. All 15 follow-up stages passed their paired comparison, independent replay and Android emulator timing | [Final inherited stage coverage](PROJECT_PROGRESS.md#final-inherited-stage-coverage--2026-12-11). Physical handset timing is open |
| Expand Stage 1 past 100 routes and cover the remaining stages within the entry budget | Stage 1 has 111 verified routes. Revision 45 adds diverse catalogs on 78 more stages and caches existing routes on the remaining 83. Stage 10 and Stage 28 demonstrate offline prefix inheritance on larger boards | [Expanded openings and entry budget](PROJECT_PROGRESS.md#expanded-openings-and-entry-budget--2026-12-11). All 33 desktop entry samples were under three seconds. Handset timing and additional route diversity on the 83 cached stages remain open |
| Replace reflected openings with genuinely different first-third routes across Stages 1–300 | Revision 44 stores 482 screened entries on 139 stages. Stage 1 has 15 routes and 13 opening positions. Restart skips the previous opening pair | [Rebuilt campaign openings](PROJECT_PROGRESS.md#rebuilt-campaign-openings--2026-12-11). The 100-per-stage target and the human difficulty multipliers remain unverified |
| Require installation when Play confirms an available update | Standalone overlay with Update now only. Godot verified focus and dismissal behavior and both store routes | [Required Play update overlay](PROJECT_PROGRESS.md#required-play-update-overlay--2026-12-11). Live Play delivery pending |
| Bump to 1.33 and prepare signed Android packages for Closed testing | APK and AAB verified and saved in `builds/android/`. An in-place 1.32 upgrade preserved all three save-file checksums and resumed Training 3 | [Android 1.33 candidate](PROJECT_PROGRESS.md#android-133-closed-testing-candidate--2026-12-11). User will upload the AAB |
| Diversify the first third of Stages 1–300 with similar difficulty and remember each stage's previous design | Revision 43 adds 190 screened options across 125 stages and saves the previous design per supported stage | [First-third routes](PROJECT_PROGRESS.md#distinct-routes-in-the-first-third--2026-12-11). Per-stage coverage is 2–6 for the updated stages. The 100-design target remains open |
| Keep stage difficulty after Shuffle and prevent expired courier glow from returning | Campaign shuffle screens every new layout for the current stage. Godot verified 30 paired layouts, an encrypted restore and courier glow expiry across Shuffle | [Campaign Shuffle spacing and courier highlight](PROJECT_PROGRESS.md#campaign-shuffle-spacing-and-courier-highlight--2026-12-11) |
| Restore 39-pair Shuffle difficulty on Stages 112, 146, 148, 204 and 219 | All five increased paired greedy stalls and retained multi-push depth. Old saves, the new receipt and the Undo boundary passed desktop tests | [39-pair Shuffle](PROJECT_PROGRESS.md#harder-shuffle-with-39-pairs--2026-12-11). 15 paired and 30 independent layouts cleared through player-visible moves |
| Move high-stage opening screening out of runtime for Stages 70, 80 and 90 | Four pre-screened templates per stage in revision 42. All 12 preserved source metrics and proof. Windows and Android 15 emulator passed fresh entry at curtain end | [Pre-screened Stages 70, 80 and 90](PROJECT_PROGRESS.md#pre-screened-stages-70-80-and-90--2026-12-11). Physical handset timing pending |
| Reduce direct matches on Stages 112, 146, 148, 204 and 219 and preserve push depth | Revision 41 reduces direct opportunities on all five. Stage 112 retains its prior greedy result, and the other four trade a lower simulated remaining-tile rate for shorter direct runs | [Shorter direct-match runs](PROJECT_PROGRESS.md#shorter-direct-match-runs-on-five-stages--2026-12-11). Five paired and ten independent opening replays passed |
| Vary the displayed tile positions across campaign attempts without rerunning difficulty search | Four orientations are available. Replaying the active stage changes its orientation and Continue retains the saved view | [Campaign board orientation on replay](PROJECT_PROGRESS.md#campaign-board-orientation-on-replay--2026-12-11) |
| Revisit the nine remaining stages against 1.32, prioritizing Stage 37 | Revision 40 improves Stages 37, 128, 139 and 168. Five stages retain the 1.32 layout | [Difficulty follow-up](PROJECT_PROGRESS.md#difficulty-follow-up-against-132--2026-12-11). Nine paired replays and 18 independent opening replays passed |
| Insert the delivered pair after countdown expiry and cancel it when the player clears a pair first | Verified two-slot insertion, cancellation, and encrypted receipt replay | [Courier placement after countdown](PROJECT_PROGRESS.md#courier-placement-after-countdown--2026-12-11) |
| Package the verified campaign as 1.32 (36) and test upgrade from 1.31 | Signed APK and Closed testing AAB are in `builds/android/`. Android 15 resumed Training 2 after an in-place upgrade with identical saved files | [Android 1.32 candidate](PROJECT_PROGRESS.md#android-132-closed-testing-candidate--2026-12-10). User will upload the AAB. Nine difficulty targets remain deferred |
| Improve the remaining 61 stages, keep 40 Stage 1 faces, and lower cold opening work | Revision 39 moves route screening offline on 53 stages. It improves 52 of 61 targets, including 17 of 18 through Stage 100 | [Offline opening screening](PROJECT_PROGRESS.md#offline-opening-screening--2026-12-10). All 300 stages had an independently seeded clear route. Nine targets remain at revision 38 difficulty on the matched seed |
| Improve the 148 previously unchanged stages and verify randomized openings through Stage 300 | Revision 38 uses measured route, reflection and face candidates. Same-seed tests improved 87 of the 148, including Stages 70, 80 and 100 | [Balanced pressure and random replays](PROJECT_PROGRESS.md#balanced-pressure-and-independent-random-replays--2026-12-10). All 300 independent random openings cleared. The requested human difficulty multipliers remain unverified |
| Repair the Stage 2 and Stage 9 difficulty regressions and compare harder boards stage by stage | Revision 37 screens extra routes and uses selected repeated-face groups for the early boards | [Matched-seed difficulty comparison](PROJECT_PROGRESS.md#matched-seed-difficulty-comparison--2026-12-10). Human difficulty multipliers remain unverified |
| Start Stage 1 with 40 faces, increase early face counts and keep the campaign challenging | Revision 36 has a guarded 40-face opening, restores one face per stage through Stage 11 and rejoins revision 35 growth at Stage 12 | [Forty-face opening](PROJECT_PROGRESS.md#forty-face-opening-and-early-growth--2026-12-10). Stage 1 alternatives fell from three to two. Exact human difficulty multipliers remain unverified |
| Add two more original Christmas tracks and raise the default background music volume by about 20% | The Christmas pool now has four seasonal songs. Music defaults to 6/10 with the existing preference scale | [Christmas soundtrack expansion](PROJECT_PROGRESS.md#expanded-christmas-soundtrack-and-music-default--2026-12-10). Godot passed 112 checks. Android listening remains open |
| Verify fresh and first-upgrade loading on an Android handset for Stages 70, 80 and 90 | Two signed APKs use an isolated package and encrypted legacy fixtures. Android 15 emulator passed save integrity and fresh playability | [Android stage loading QA](PROJECT_PROGRESS.md#android-stage-loading-qa--2026-12-10). Waiting for an authorized physical device |
| Increase Stage 1 difficulty, deepen later group-push dependencies, spread face growth to Stage 300, and reduce repeated generation work | Guarded opening proofs, dead-end screening, 50–100 active faces, and a reused Hint index | [Guarded campaign progression](PROJECT_PROGRESS.md#guarded-campaign-progression-through-stage-300--2026-12-10). All first 300 stages and Godot round-trip checks passed. Human difficulty multipliers and Android timing remain open |
| Finish new-stage preparation and tile entrance by the end of the maple transition | Installs prepared boards during the reveal, runs opening retries in the background and fits the tile wave inside the reveal budget | [New stage readiness](PROJECT_PROGRESS.md#new-stage-readiness-during-the-maple-reveal--2026-12-10). Fourteen Windows samples under two seconds. Android timing pending |
| Speed up first Continue after an upgrade across legacy stages and preserve the same saved attempt | Splash starts exact recovery for the active stage. Revision 33 fixtures for Stages 1, 2, 3, 70, 80 and 90 continued in about 1.8 seconds with three saved moves | [Legacy campaign save recovery](PROJECT_PROGRESS.md#legacy-campaign-save-recovery--2026-12-10). Android timing pending |
| Grow the campaign to 13 × 17 by Stage 75 and bring the board close to the screen edges | Revision 34 adds one row or column every 9–10 stages, keeps one corner cell empty at maximum size and verifies a clearance route before play | [Compact campaign board growth](PROJECT_PROGRESS.md#compact-campaign-board-growth--2026-12-10). Stages 1–75, later samples, desktop layout, Shuffle and legacy resume passed. Android device testing is pending |
| Generate and save only the active stage, and speed up the first Continue of older saves | Windows verified Home, scene reload, clearing and fresh replay. Android 15 emulator restored the same uncached Stage 70, 80 and 90 saves in under 2 seconds after Continue. Physical handset verification is pending | [Current-stage-only loading and legacy resume](PROJECT_PROGRESS.md#current-stage-only-loading-and-legacy-resume--2026-12-11) |
| Add two original Christmas and two original Lunar New Year tracks to the game | Four tracks join the stage shuffle during their holidays, with crossfade, pause and volume support | [Seasonal campaign music](PROJECT_PROGRESS.md#seasonal-campaign-music--2026-12-10). Godot and Android resource export passed. Signed packaging pending |
| Shorten the maple stage transition to about 1.5 seconds and under two seconds | The curtain uses a real-time clock and exits independently of board generation. Same-session Continue reuses the generated board data | [Faster maple stage transitions](PROJECT_PROGRESS.md#faster-maple-stage-transitions--2026-12-10). Android timing and packaging pending |
| Release signed 1.31 APK and Closed testing AAB with the latest timer, faces, name suggestions and holiday backgrounds | Both code 35 archives are verified. Android 15 upgraded 1.30 and resumed Training 2 of 3 with a matching saved-file hash | [Android 1.31 Closed testing candidate](PROJECT_PROGRESS.md#android-131-closed-testing-candidate--2026-12-08). User handles Play upload |
| Increase structural difficulty across the campaign and add two existing Stage 1 pairs | Revision 33 adds one kiwi and one watermelon pair and ranks openings by the number of immediate alternative clears | [Planning difficulty and returning faces](PROJECT_PROGRESS.md#planning-difficulty-and-returning-faces--2026-12-08). Threefold perceived difficulty remains unverified |
| Set the courier timer to 20 seconds initially, 30 seconds between appearances and a 10–16 second drop countdown | Campaign repeat waits adjust within 20–40 seconds. The drop draws from all seven integer durations | [Courier timing across campaign stages](PROJECT_PROGRESS.md#courier-timing-across-campaign-stages--2026-12-10) |
| Add six Stage 1 faces and twenty gradual debuts through Stage 20 using original themed art | Revision 32 includes 26 playable faces and two reserve designs. All 1–20 debuts and seven later stress stages passed proof replay | [Expanded campaign palette](PROJECT_PROGRESS.md#expanded-campaign-palette--2026-12-08). Included in 1.31 |
| Prefill the guest registration field with a random English name and number after the tutorial | Uses 100 name stems and a four-digit suffix. Players can confirm or edit the suggestion | [Guest registration name suggestions](PROJECT_PROGRESS.md#guest-registration-name-suggestions--2026-12-08). Godot checks passed. Included in 1.31 |
| Start couriers at 40 seconds, carry a 30–70 second repeat interval, and restart the wait at 20 seconds for tools | Verified with 27 Godot checks before the shorter wait update | [Courier wait carries between passes](PROJECT_PROGRESS.md#courier-wait-carries-between-passes--2026-12-08) |
| Apply the approved Christmas and Lunar New Year illustrations to the stage border and background | Replaced the standalone ornaments with full-stage artwork behind the tiles and controls | [Seasonal stage backgrounds](PROJECT_PROGRESS.md#seasonal-stage-backgrounds--2026-12-08). Two portrait sizes and 14 × 18 layout passed. Included in 1.31 |
| Update the version and save the signed APK and Closed testing AAB | 1.30 code 34 saved and verified. Android 15 upgraded 1.29 and preserved audio settings | [Android 1.30 Closed testing candidate](PROJECT_PROGRESS.md#android-130-closed-testing-candidate--2026-12-08). Play upload and online stage entry remain unverified |
| Add five date-gated Christmas and five Lunar New Year wallpapers plus matching stage ornaments | Both themes are packaged in 1.30. Date boundaries, weighted rotation and board clearance passed | [Christmas and Lunar New Year themes](PROJECT_PROGRESS.md#christmas-and-lunar-new-year-themes--2026-12-08). Android 15 showed the Christmas Home wallpaper |
| Clean unused assets and generated files, and reduce Android size while preserving quality and version | Removed 96 files from the workspace and saved 1.53 MB in matched universal APK test exports. Four changed images match their previous decoded pixels | [Lossless media cleanup and Android size audit](PROJECT_PROGRESS.md#lossless-media-cleanup-and-android-size-audit--2026-12-08). Existing signed releases preserved |
| Research and add mahjong tile collision, pickup and shuffle sounds | Three locally synthesized cues are integrated. Godot desktop passed 19 checks, including captured audio output | [Mahjong tile audio](PROJECT_PROGRESS.md#mahjong-tile-audio--2026-12-08). Included in 1.30. Android listening remains open |
| Double Hint animation speed and show the correct direction at turns with an added visual cue | Godot 4.7.2 passed 94 checks. Desktop captures verify the route and turn cue | [Faster Hint and turn guide](PROJECT_PROGRESS.md#faster-hint-and-turn-guide--2026-12-08). Included in 1.30. Android gameplay verification remains open |
| Add a scale-and-sound courier landing and a top-to-bottom tile wave at stage entry and Resume, under two seconds | Godot 4.7.2 passed 92 checks. Desktop renders show the wave and paired landing | [Stage entrance wave and courier landing](PROJECT_PROGRESS.md#stage-entrance-wave-and-courier-landing--2026-12-08). Included in 1.30. Android gameplay verification remains open |
| Set 80-second first wait and adaptive 120–60-second repeat waits, weight 10/15/20/25-second warnings after matches, and extend green glow to four seconds | Godot 4.7.2 passed 77 checks for 1.30. The later update replaces the appearance waits | [Adaptive courier waits in 1.30](PROJECT_PROGRESS.md#adaptive-courier-waits-in-130--2026-12-08) |
| Increase courier intervals, weight 10/15/20-second warnings, randomize drops, add green stars, and cancel pending delivery on clears and tool use | Godot 4.7.2 passed 63 checks. Desktop screenshots verify the placement effect | [Courier timing and placement effects](PROJECT_PROGRESS.md#courier-timing-and-placement-effects--2026-12-07). Android packaging and testing pending |
| Bump to 1.29, prepare signed APK and Closed testing AAB, and verify courier flow on Android | Both code 33 artifacts signed and verified. Android 15 upgrade and courier checks passed | [Android 1.29 Closed testing candidate](PROJECT_PROGRESS.md#android-129-closed-testing-candidate--2026-12-07). Physical-device testing and Play Console upload remain open |
| Add a red last-second alert and local burst, enlarge the courier and dropped tiles, and favor harder safe placements | Visuals verified at three portrait sizes and on Android 15. Placement proved at Stages 1, 20 and 166 | [Courier red alert](PROJECT_PROGRESS.md#courier-red-alert--2026-12-07). Included in 1.29 |
| Fit courier mascots on phone screens and redesign the five-second warning | Responsive sizing and compact progress badge verified at three portrait sizes | [Responsive courier and countdown](PROJECT_PROGRESS.md#responsive-courier-and-countdown--2026-12-07). Android device testing remains open |
| Add a quiet five-second courier pair drop and three new mascots with both gaits | Campaign delivery, proof replay, and six GIF previews verified | [Courier pair drop](PROJECT_PROGRESS.md#courier-pair-drop--2026-12-07). Android verification and packaging remain open |
| Raise difficulty from Stage 1 and suppress successive direct matches as players progress, especially at Stage 75 | Revision 31 targets the previous stage's profile and admits only verified clear routes. Six distinct opening symbols were added in revision 26 | [Adjacent-stage replay and save checks](PROJECT_PROGRESS.md#adjacent-stage-combo-curve--2026-12-08). The 10× and per-stage 40% difficulty targets remain open |
| Bump the version and prepare the new soundtrack for Google Play Closed testing | 1.28 code 32 signed APK and AAB verified, including Android 15 upgrade | [Android 1.28 Closed testing candidate](PROJECT_PROGRESS.md#android-128-closed-testing-candidate--2026-12-07). Play upload and Android stage listening remain open |
| Change the latest three campaign tracks to gentler, more distinct styles | Lounge jazz, acoustic waltz, and ambient piano play in the existing six-track rotation | [Softer campaign arrangements](PROJECT_PROGRESS.md#softer-campaign-arrangements--2026-12-07). Included in 1.28. Android listening remains open |
| Add three Chinese-instrument tracks and play all six stage songs before repeating | Original music and persistent shuffle order verified in Godot | [Chinese-instrument campaign soundtrack](PROJECT_PROGRESS.md#chinese-instrument-campaign-soundtrack--2026-12-07). Android packaging and listening remain open |
| Add energetic and suspenseful campaign music, randomize tracks, and play a victory cue | Four original tracks and crossfade playback verified in Godot | [Campaign soundtrack](PROJECT_PROGRESS.md#campaign-soundtrack--2026-12-07). Android packaging and listening remain open |
| Add preview 01, the diagonal glaze sweep on tile pickup | Implemented and verified in Godot | [Diagonal pickup glaze](PROJECT_PROGRESS.md#diagonal-pickup-glaze--2026-12-07). Android packaging remains open |
| Reward the next manually matched pair exposed by a slide with a small gold impact | Implemented and verified in Godot | [Opened-pair impact feedback](PROJECT_PROGRESS.md#opened-pair-impact-feedback--2026-12-07). Android packaging remains open |
| Check up to two stops on both sides of a drag and commit the highlighted pair | Godot mouse and touch regression passed | [Drag release assist and preview consistency](PROJECT_PROGRESS.md#drag-release-assist-and-preview-consistency--2026-12-05) |
| Use black text on the unavailable-ad toast | English and Simplified Chinese checked in Godot | [Black text for the unavailable-ad notice](PROJECT_PROGRESS.md#black-text-for-the-unavailable-ad-notice--2026-12-05) |
| Bump the version and prepare a signed APK and AAB for owner upload to Closed testing | 1.27 code 31 built and verified | [Android 1.27 Closed testing candidate](PROJECT_PROGRESS.md#android-127-closed-testing-candidate--2026-12-07). Owner upload remains open |
| Keep gameplay offline and show connection notices only at affected Sheets operations | Godot offline and account regressions passed. Android QA cleared a pair and resumed with networking disabled | [Offline campaign and scoped connection notices](PROJECT_PROGRESS.md#offline-campaign-and-scoped-connection-notices--2026-12-05) |
| Verify Play update prompt and Android double Back. Assess one fewer maximum board column | Confirmed Play bridge in 1.25 and fixed Back through the Home connection dialog. Kept the 14-column limit to preserve rendered width | [Play update, Back and board check](PROJECT_PROGRESS.md#play-update-prompt-android-back-and-narrow-board-check--2026-12-05). End-to-end Play delivery and release of the Back fix remain open |
| Deepen campaign and Shuffle difficulty, verify rewarded ads and prepare 1.25 for Closed testing | Android APK and signed AAB verified. Sample ads restored all three tools in the isolated QA app | [Android 1.25](PROJECT_PROGRESS.md#android-125--deeper-campaign-routes-and-rewarded-ad-qa--2026-12-05). Play upload and live ad rollout are pending |
| Prepare an illustrated Marmota development update for the social posting schedule | English copy and images ready. One-time promotion queued | [Plan your slide devlog](PROJECT_PROGRESS.md#plan-your-slide-devlog--2026-12-05). Publication awaits the scheduled run |
| Increase campaign difficulty starting at Stage 1 | Revision 24 adds dynamic slide constraints and two-policy layout screening | [Guarded campaign routes](PROJECT_PROGRESS.md#guarded-campaign-routes--2026-12-04). Human fourfold difficulty and Android performance remain unverified |
| Brief no-ad notice and silent disabled buttons after a rewarded refill is spent | Godot regression passed for Hint, Undo and Shuffle | [Rewarded tool unavailable notice](PROJECT_PROGRESS.md#rewarded-tool-unavailable-notice--2026-12-04). Android verification remains open |
| Close the Android app on double Back from Home | Godot navigation checks passed | [Android double-Back exit](PROJECT_PROGRESS.md#android-double-back-exit--2026-12-04). Device verification remains open |
| Package 1.24 for manual Closed testing upload and fix the progression atlas load error | Signed APK and AAB verified. Clean import rebuilt the atlas | [Android 1.24](PROJECT_PROGRESS.md#android-124-closed-test-candidate--2026-12-04). Owner upload remains open |
| Add a short glitter animation to tool button clicks | Hint, Undo, and Shuffle verified by Android touch input | [Android 1.24](PROJECT_PROGRESS.md#android-124-closed-test-candidate--2026-12-04) |
| Stop Undo at the last Shuffle and fill all cells on new campaign openings | Android Undo boundary and seeded Stages 1–10,001 verified | [Campaign rules](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation) and [Android 1.24](PROJECT_PROGRESS.md#android-124-closed-test-candidate--2026-12-04) |
| Close the app after confirming logout | Android 15 app closed and stayed signed out after relaunch | [Android 1.24](PROJECT_PROGRESS.md#android-124-closed-test-candidate--2026-12-04) |
| Package the current game update for manual Google Play upload | Signed 1.23 code 27 AAB and APK verified locally | [Android 1.23](PROJECT_PROGRESS.md#android-123-closed-test-candidate--2026-12-04). Owner upload and Play acceptance remain open |
| Increase campaign dead ends and group-drag dependency depth, and add twenty new pairs across Stages 1–20 | Revision 22 verified in Godot | [Campaign difficulty progression](PROJECT_PROGRESS.md#campaign-difficulty-progression). Android playtesting and packaging remain open |
| Keep Shuffle challenging and preserve a route to clear | 704 layouts and desktop background Shuffle verified | [Campaign difficulty progression](PROJECT_PROGRESS.md#campaign-difficulty-progression). Android device timing remains open |
| Add Log out beneath Terms & Conditions and require repeated Android Back presses to exit | Godot session and navigation checks passed | [Sign-out and Android Back](PROJECT_PROGRESS.md#settings-sign-out-and-android-back). Store update remains pending |
| Build the latest Play closed-testing bundle and direct-install APK | 1.22 code 26 built and verified locally | [Android 1.22](PROJECT_PROGRESS.md#android-122-closed-test-candidate--2026-12-03). Emulator upgrade preserved Training 3. Play upload remains pending |
| Cut campaign tap shortcuts while preserving one-tap matching | Revision 20 verified in Godot | [Campaign difficulty progression](PROJECT_PROGRESS.md#campaign-difficulty-progression). The 10,001-stage replay and input checks passed. Android playtesting is pending |
| Trigger campaign line matching on one tap | Verified in desktop Godot | [Tap rules](PAIR_SLIDE_GAMEPLAY.md#tap-to-match). Mouse and touch checks passed. Android verification is pending |
| Automatically recover nickname and highest cleared stage after Android reinstall, with a recovery-code fallback | Deployed in 1.18 and reverified for the private 1.19 release | [Android 1.19 private release](PROJECT_PROGRESS.md#android-119-private-release--2026-12-03). Real Google cloud restore remains open |
| Restore the pre-1.16 Maple launcher icon | Verified in local Android 1.17 APK | [Launcher restoration](PROJECT_PROGRESS.md#android-117-launcher-restoration). Phone installation remains open |
| Make the Garden Pair mascot a 3D mahjong face and deliver Android 1.16 privately | Signed and delivered | [Android 1.16 private release](PROJECT_PROGRESS.md#android-116-private-release--2026-12-03). Handset icon review remains open |
| Research Google Play publishing, AdMob rewards and test traffic safeguards | Play 1.23 active in closed testing. AdMob unpublished app registered. All three rewarded tools verified on an Android 15 emulator with Google test ads | [Closed testing and rewarded ads QA](PROJECT_PROGRESS.md#closed-testing-and-rewarded-ads-qa--2026-12-04) and [publishing runbook](GOOGLE_PLAY_AND_ADMOB.md). Public store linking, consent form verification and live monetization remain pending |
| Export Android 1.15 and upload it to private Google Drive | Signed and delivered | [Android 1.15 private release](PROJECT_PROGRESS.md#android-115-private-release--2026-12-02). Device installation remains open |
| Check one more reachable cell after a missed drag release and speed up impact | Verified with Godot desktop input | [Adjacent release assist and faster impact](PROJECT_PROGRESS.md#adjacent-release-assist-and-faster-impact). Android handset timing remains open |
| Export version 1.14 and record its private APK link in Google Sheets | Signed and delivered | [Android 1.14 private release](PROJECT_PROGRESS.md#android-114-private-release--2026-12-02). Physical Android installation remains open |
| Give training wider side margins and reduce campaign whitespace on short screens | Verified in desktop Godot | [Training side margins and compact campaign layout](PROJECT_PROGRESS.md#training-side-margins-and-compact-campaign-layout) |
| Whole board visible without scrolling and double-tap line matching | Verified in desktop Godot | [Whole-board view and double-tap matches](PROJECT_PROGRESS.md#whole-board-view-and-double-tap-matches). Android handset review is pending |
| Fit the safe width with 5 px side gaps and fixed tile proportions | Verified in desktop Godot | [Full-width board with fixed proportions](PROJECT_PROGRESS.md#full-width-board-with-fixed-proportions). Android handset review is pending |
| Preserve the original fixed mahjong tile proportions | Verified in desktop Godot | [Fixed tile aspect ratio](PROJECT_PROGRESS.md#fixed-tile-aspect-ratio). Shorter layouts allow wider side gaps |
| Fill the portrait safe width with tiny gameplay board margins | Verified in desktop Godot | [Full-width campaign board](PROJECT_PROGRESS.md#full-width-campaign-board). Android handset review is pending |
| Quiet distinct button and menu sounds | Verified in isolated Godot | [Quiet menu sounds](PROJECT_PROGRESS.md#quiet-menu-sounds). Phone listening remains open |
| Smaller Android build with current Marmota art | Signed ARM64 candidate verified | [APK and wallpaper refresh](PROJECT_PROGRESS.md#arm64-size-and-wallpaper-refresh--2026-12-02). ARM64 handset review is pending |
| Match the personal rank to the highlighted row in the combined leaderboard | Live Web App version 9 verified | [System companions](PROJECT_PROGRESS.md#system-companions) |
| Render Chinese nicknames and the language button in English mode | Released in Android 1.12 | [Android release](PROJECT_PROGRESS.md#android-release--2026-12-02). Desktop tested both screens and the emulator verified Settings |
| Sort the merged leaderboard by descending stage, with real players first on ties, and number rows consecutively | Live Web App version 8 verified | [System companions](PROJECT_PROGRESS.md#system-companions). Both client versions showed stored stages and consecutive row numbers. The local test verified the 100-row limit |
| Remove companion nickname prefixes and refresh the roster | Live version 6 and workbook verified | [System companions](PROJECT_PROGRESS.md#system-companions). Full 26-character display is in the updated app source |
| Publish Android 1.11 with security and companion labels | Signed APK verified in private Drive | [Android release](PROJECT_PROGRESS.md#android-release--2026-12-01). Android 15 upgraded 1.10 and resumed Training 2 |
| Add labeled system companions, weekly roster sizing and slow stage updates | Version 5 live, hourly timer enabled, real ranks verified | [System companions](LEADERBOARD_SHEETS.md#system-companions). The first scheduled stage advance is pending |
| Harden local storage, game networking, and the Sheets pilot | Client and local backend checks passed | [Security checks](PROJECT_PROGRESS.md#local-and-leaderboard-security). Test deployment, workbook editor review, and server-validated wins remain open |
| Publish Android 1.10 privately | Exported, upgrade-tested, and verified in Drive | [Android release](PROJECT_PROGRESS.md#android-release--2026-12-01). Physical handset test remains pending |
| Triple the guarded window and increase campaign difficulty | Released as 1.13 Campaign for 1.12 installs | [Campaign difficulty progression](PROJECT_PROGRESS.md#campaign-difficulty-progression) and [Android release](PROJECT_PROGRESS.md#android-113-campaign-update--2026-12-03). Emulator upgrade passed. Physical handset testing remains pending |
| Cat, dog and honey jar pairs with idle motion, center celebration and dedicated sounds for all seven animated kinds | Verified in Godot | [Animated special pairs](PROJECT_PROGRESS.md#animated-special-pairs). Android playback is pending |
| Refresh rankings on stage replay and sync Stage 0 on confirmed full reset | Implemented and deployed | [Leaderboard reset sync](PROJECT_PROGRESS.md#leaderboard-reset-sync--2026-12-01). Live health and isolated flow checks passed. Live account reset remains unverified |
| Crack a matching tile immediately when released in forward contact | Isolated Godot release probe passed | [Adjacent swipe contact](PROJECT_PROGRESS.md#adjacent-swipe-contact). Includes the Training 2 layout and four directions |
| Costumed marmot GIFs with walk, prank and run, and a timed stage cameo | Verified in isolated Godot | [Autumn courier animation](PROJECT_PROGRESS.md#autumn-courier-animation--2026-12-01). Android visual review is pending |
| Enlarge the courier by 40% and add decorative activity outside the board | Isolated Godot scene probe and GIF readback passed | [Courier assets](../reference/art/marmota-courier/README.md). Android layout and touch review are pending |
| Godot and GDScript for an original top-down mobile puzzle | Implemented | [Godot runbook](GODOT_RUNBOOK.md), [main scene](../game/Main.tscn), [production workflow](WORKFLOW.md) |
| Research WeChat reference mechanics, recording examples, layouts and stage progression | Documented | [Gameplay research](GAMEPLAY_RESEARCH.md). Reference board counts are scoped to observed clips and images. The game uses original layouts and artwork |
| Free Godot skills and GitHub resources | Documented and routed | [Research catalog](RESEARCH_CATALOG.md), [project skill](skills/marmota-godot-2d/SKILL.md). Native Godot handles current validation |
| Reuse important Unreal, Blender and asset lessons | Documented | [SinProject transfer](SINPROJECT_TRANSFER.md), including source inventory and scoped review, and [art pipeline](ART_PIPELINE.md) |
| Restart-time Codex routing and project knowledge | Configured | [Project AGENTS.md](../AGENTS.md), [knowledge index](INDEX.md), and the host Godot skill/workflow route |
| Home title position, hidden Home language button, top-right settings menu, bilingual terms, five-step audio volumes, and deadlock backdrop safety | Verified in desktop Godot at two portrait sizes | [Player flow](PLAYER_FLOW_AND_RETRIES.md) and [desktop evidence](PROJECT_PROGRESS.md#home-settings-and-deadlock-backdrop--2026-12-01). Screen reader and Android handset review remain pending. Publisher details need review before public release. |
| Ten audible volume levels plus mute, with both sliders defaulting to 5/10 | Settings scene launched in headless Godot | [Audio settings update](PROJECT_PROGRESS.md#ten-step-audio-settings--2026-12-01). Interactive audio and Android checks remain open. |
| Consolidated development history, chat requests, Markdown and reusable process | Verified | [Development handoff](PROJECT_HANDOFF.md), [updated workflow](WORKFLOW.md) and the shared Codex Godot skill and portrait puzzle workflow |
| Illustrated marmot and woodland Android app icon with private APK | Verified in release 1.07; handset runtime check pending | [Installed icon](../reference/art/app-icon/installed-icon.png), [asset sizes](PANTRY_IMAGE_ASSETS.md#mobile-image-budget) and [release evidence](PROJECT_PROGRESS.md#android-release--2026-12-01) |
| Cute anime marmot, tall mahjong tile, 0° artwork, and high-resolution raster | Implemented | [Art direction](ART_DIRECTION.md), [generated assets](PANTRY_IMAGE_ASSETS.md). Tiles stay upright in regular play and rotate transiently when shuffled |
| Mascot loop previews at 128 and 256 pixels | Implemented | [Animation workflow and sprite sheets](ART_DIRECTION.md). Stage Clear plays the 12-frame 256 px loop |
| White playfield, transparent grass and clover accents, readable symbol faces, limited text | Implemented | [Asset guide](PANTRY_IMAGE_ASSETS.md), [gameplay design](PAIR_SLIDE_GAMEPLAY.md) |
| Axis-locked touch and mouse drag, group push, same-axis reversal, and unmatched rollback | Verified on desktop | [Drag cases](GROUP_DRAG_CASES.md), [board view](../game/puzzle_board.gd). Drag release scans through gaps from the reachable stop and checks a second stop near a midpoint |
| Smooth return on a miss and ceramic collision on a match | Verified on desktop | [Drag cases](GROUP_DRAG_CASES.md). Both portrait sizes passed four-direction collision, fractional stops, rollback, and save replay |
| Steer the highlighted match before releasing a drag | Verified on desktop | [Drag cases](GROUP_DRAG_CASES.md). Verified one highlighted target, switching sides without moving to a new cell, single-candidate selection, release and replay |
| Click or tap a tile to clear its nearest visible identical partner | Verified in release 1.02 | [Tap rules](PAIR_SLIDE_GAMEPLAY.md#tap-to-match). Desktop checked four directions, blockers, ties, drag and Undo. Android 15 upgraded from 1.01 with progress intact and a single tap cleared two tiles |
| Four directions to clear and eight directions to highlight | Verified on desktop | [Current matching rules](PAIR_SLIDE_GAMEPLAY.md#tap-to-match). Godot verified diagonal highlight, four-direction clears, two-cell rejection, tutorial routes and the updated campaign and Shuffle routes |
| Tap-to-match and blocked drags released outside the pickup cell | Verified on desktop | [Drag cases](GROUP_DRAG_CASES.md#press-preview-and-release). Both gestures can still clear when the rules find a match |
| Release beyond the board after a valid clamped preview | Verified on desktop | [Drag cases](GROUP_DRAG_CASES.md#press-preview-and-release). Mouse and touch cleared at the stop in all four directions. Return to pickup, an unmatched stop and touch cancellation were checked separately |
| Wider mobile board and tighter tile spacing | Verified on desktop and in Android 1.06 emulator | [Stage 1 at 360 × 800](../reference/art/gameplay/stage1-wide-360.jpg). Each side margin fell by 5 logical px. Desktop checks confirmed a visible gap and outer-column pickup in Stages 1 and 165. Android 15 reopened the saved Stage 1 board and cleared a pair by swipe |
| Three guided training boards for first play and progress reset | Verified in desktop Godot and on Android emulator | [Training preview](../reference/art/gameplay/training-preview.jpg) and [onboarding flow](PLAYER_FLOW_AND_RETRIES.md#training-ground). Desktop passed English, Simplified Chinese, old saves and reset. Android 15 resumed Training 3, completed it by touch and entered Stage 1 automatically |
| Short animated arrow centered on the matching route | Verified in desktop Godot | [Training 3 preview](../reference/art/gameplay/match-guide-arrow-preview.jpg). Both portrait sizes showed movement toward the drop cell and then toward the matching tile. Campaign Hint used one charge and cleared one pair |
| Ceramic break sound and relaxing background music | Verified in desktop Godot | One [crack](../game/audio/tile-crack.wav) at contact for tap, drag and Hint. The [original music loop](../../.marmota-cleanup-2026-12-08/archive/game/audio/pantry-at-dusk.ogg) originally continued between screens and paused when the app lost focus |
| Cheerful, gentle background music around 9:05 | Ogg decoded and main scene loaded in headless Godot | [Marmot Morning](../game/audio/marmot-morning.ogg) is the active loop. In-game listening and Android playback remain open. |
| Sideways banana match after a downward drag | Verified in Godot touch simulation | [Drag cases](GROUP_DRAG_CASES.md). Tests covered all 16 drag and partner direction combinations, edge drift, group retention, replay and cancelled touch at two portrait sizes |
| Cancel a drag released inside its pickup cell | Verified in Godot | [Drag cases](GROUP_DRAG_CASES.md). Restores the group and leaves the save history unchanged |
| Rounded tile highlights with a wider animated glow | Verified on desktop | [Glow preview](../reference/art/gameplay/tile-rounded-halo.jpg). Held and matching tiles pulse in gold and mint at both portrait sizes. Godot checked touch cancellation, Hint and the 16 × 22 board |
| Clean gold tool buttons with centered icons | Verified | [Gold toolbar](../reference/art/gameplay/marmota-gold-toolbar-432.png). Godot checked both portrait sizes, Hint consumption and Undo state changes |
| Faster grid growth on Stages 2–20 with a 14 × 18 maximum | Verified | [Progression](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation). Godot cleared 3,920 grid recipes and 10,001 stages. The odd-area Stage 5 passed touch and save restoration at both portrait sizes |
| Stage 1 adds two symbols and Stages 2 and 3 each add a row | Verified in Godot | [Early campaign checks](PROJECT_PROGRESS.md#early-campaign-difficulty). Android and human difficulty checks remain pending |
| Five alternate tile faces, 64 px ordinary symbols, higher-definition mascots, and retired art cleanup | Verified in desktop Godot | [Asset checks](PROJECT_PROGRESS.md#compact-tile-faces). Android and APK size checks remain pending |
| More varied campaign routes and independent 20 percent alternate-face chances | Verified in Godot | [Campaign and probability checks](PROJECT_PROGRESS.md#interleaved-campaign-boards). Human difficulty and Android performance remain pending |
| Illustrated Stage Clear popup with background rank sync | Verified in desktop Godot | [Result card](PROJECT_PROGRESS.md#stage-clear-result-card). Android and authenticated live writes remain pending |
| Solvable route, some forced halfway pairs, live Hint, limited Undo/Shuffle, loss and restart | Implemented | [Gameplay tools and loss](PAIR_SLIDE_GAMEPLAY.md), [player flow](PLAYER_FLOW_AND_RETRIES.md), [solver](../game/puzzle_solver.gd) |
| Random shuffle, separation of repeating symbols and eased 3.4-second flight | Verified in release 1.03 | [Shuffle layout](../game/puzzle_shuffle.gd) moved all tiles and replayed 240 arrangements to empty. Adjacent identical neighbors fell by about 45% across the release test set |
| Hint on an off-route board and Undo of one action | Verified in release 1.03 | Hint shows a legal pair when a win cannot be proven. Desktop checked Undo after a pair and Shuffle. Android 15 checked the visible hint and exact board restoration after Shuffle |
| Automatic Hint, animated Undo and exactly one adjacent pair after Shuffle | Verified on desktop | [Tool behavior](PAIR_SLIDE_GAMEPLAY.md#gameplay-tools). Two portrait sizes passed auto-slide, pause, match save and Undo. All 840 verified shuffle layouts had one adjacent pair and replayed to empty. Android verification is pending |
| Three starting charges per tool and +1 for every tool per campaign clear | Verified in desktop Godot | A normal pair left charges unchanged. A stage clear updated all three badges and saved the balances. A replay finished by Hint consumed one Hint and awarded one charge to each tool |
| Hint zoom follows the pair through the shatter | Verified on desktop | [Close-up](../reference/art/gameplay/camera-hint-close-432.jpg) and [shatter](../reference/art/gameplay/camera-hint-shatter-360.jpg). Two portrait sizes passed the zoom, pause and reset checks. The board returns to its usual view before Stage Clear |
| Mobile image sizing and removal of obsolete artwork | Verified on desktop and Android emulator | [Image budget](PANTRY_IMAGE_ASSETS.md#mobile-image-budget). The largest regular Godot image is 468,289 bytes and the largest wallpaper is 224,544 bytes. Verified recovery archive, both portrait sizes, Android offline touch and 250 stage replays |
| Generated maple wallpaper and continuous leaf fall through the fade | Verified in desktop Godot | [Transition renderer](../game/leaf_transition.gd). Rendered leaf positions descend through the hold and reveal at 432 × 769 and 360 × 800. The sprites fade to zero and the full wallpaper hides the scene swap |
| Rounded 2.5D porcelain tile bodies and ten stage finishes | Verified on desktop | [Tile gallery](../reference/art/interface/ten-tile-finishes.jpg). All ten finishes and the return to mint at Stage 46 passed. White faces match across colors |
| Subtle rounded slots, an open board edge and a cleaner mobile HUD | Verified on desktop and Android emulator | [Stage 3 comparison](../reference/art/gameplay/board-polish-comparison.jpg), [narrow 16 × 22 board](../reference/art/gameplay/board-polish-stage101.png) and [Android 15 Stage 2](../reference/art/gameplay/board-polish-android.png). Lighter empty slots, larger symbols and more compact tool spacing |
| Four new Stage 1 fruit faces and a looping arrow | Verified on desktop | [Fruit atlases and hint arrow](PANTRY_IMAGE_ASSETS.md). Eighteen new faces extend the full palette. The small arrow repeats until a move commits |
| Ten portrait wallpapers with the marmot, animal companions and tile symbols | Verified on desktop | [Wallpaper gallery](../reference/art/wallpapers-portrait/portrait-wallpaper-gallery.jpg). All ten selections and a portrait canvas in a wide preview passed |
| Remove the separate Home tile icon strip | Verified on desktop | [Updated Home screen](../reference/art/interface/home-no-tile-strip-432.jpg). All ten wallpapers and the three Home buttons passed at both portrait sizes |
| Wallpaper loading opens Home directly | Verified on desktop | [Startup scene](../game/Startup.tscn) passed at 432 × 769 and 360 × 800. The existing loading screen leads directly into Home without triggering the stage curtain |
| Original Marmota and three animated outfit tiles | Verified on desktop | The initial rollout introduced variants at Stages 1, 5, 10 and 20. The [current schedule](PAIR_SLIDE_GAMEPLAY.md#marmota-tile-symbols) starts all four in Stage 1 and rotates one outfit out every fourth stage from Stage 24. The verifier confirmed matching by variant |
| Five new object symbols and all four mascots on Stage 1 | Verified on desktop | [Stage 1 capture](../reference/art/gameplay/stage1-18-symbols-432.png) shows 120 tiles and 18 symbols. All ten winning opening pairs passed. All four mascots played their matching celebration via tap and swipe |
| Retain all five objects and add one symbol per early stage | Verified on desktop | All five objects stay in the guaranteed pool. The earlier 48-kind ramp is extended by the [current symbol progression](PAIR_SLIDE_GAMEPLAY.md#symbol-progression) |
| Seventeen original tile faces with early, middle and 100+ debut stages | Verified on desktop | [Symbol progression](PAIR_SLIDE_GAMEPLAY.md#symbol-progression) covers the requested five early debuts and reaches 65 active kinds by Stage 165. [Stage 9](../reference/art/gameplay/stage-9-new-palette-432.jpg), [Stage 165](../reference/art/gameplay/stage-165-new-palette-360.jpg). Both portrait sizes rendered all new faces and passed Hint, Undo and save restoration |
| Stage 1 swaps two starter faces and grows to 20 kinds | Verified on desktop | [Stage 1 capture](../reference/art/gameplay/stage1-20-symbols-432.jpg). Bow and pear replace berries and pine cone in Stage 1. Toy wagon and hedgehog add two kinds. The [progression](PAIR_SLIDE_GAMEPLAY.md#symbol-progression) keeps the early debut milestones and restores the two original faces at Stages 4 and 6 |
| Center celebration for a cleared Marmota pair | Verified on desktop | [Winter Marmota capture](../reference/art/gameplay/marmota-ceramic-celebration.png). Real board swipes checked all four costume rewards, chime playback, pause, regular and mismatched pairs, and final-pair timing |
| Full opening boards and fewer winning choices as stages advance | Historical opening rule | [Packed Stage 1](../reference/art/gameplay/stage-1-packed.png) had ten verified winning first pairs. [Packed Stage 109](../reference/art/gameplay/stage-109-packed.png) had one winning first pair and supported a later branch |
| Random campaign openings with no adjacent matches and a route to clear | Verified in Godot | [Opening rules](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation). Replayed 10,001 stages, 140 alternate seeded boards and 3,920 grid recipes. Restart and Replay move the opening gaps. Continue restores the saved board |
| Transparent mascot base and screen-spanning aura | Verified on desktop | [Celebration capture](../reference/art/gameplay/mascot-portrait-aura.png). Pixel check verified the fade and the overlay clears at the end of the match animation |
| Fiercer Orchard Picnic wallpaper | Verified on desktop | [Orchard Storm](../game/art/title-orchard-storm.jpg) fills the Orchard slot. The [startup render](../reference/art/wallpapers-portrait/orchard-storm-startup-432.png) passed and the same texture loaded on Home |
| Red Godot errors and checks for future updates | Fresh run passed | Clean import resolved the reproduced texture preload failures. Stage 1, all 40 tile faces, Hint and the 250-stage verifier passed. Start future checks with [error triage](GODOT_RUNBOOK.md#triage-red-editor-output) |
| Subtle sunlight, shallow shadows, illuminated border, gradients and particles | Verified on desktop | [Visual effects research and review workflow](VISUAL_EFFECTS.md), including mobile performance checks |
| Refreshed menus with a padded 20-card stage grid, locked stages and confirmed reset | Verified on desktop | [Stage picker](../game/StagePicker.tscn), [shared theme](../game/marmota_theme.tres). Godot checked English and Chinese, paging, locked cards and reset cancellation |
| Dismiss popups by tapping the backdrop | Verified | Mouse checks covered picker, confirmations, pause and results. Android 15 touch checks confirmed dismissal, reset cancellation, and no taps reaching the background |
| Markdown backup on GitHub with local game assets and art | Local policy verified | The Git index contains Markdown and `.gitignore`. Game files and art remain in the worktree. The commit and push to [IHaveAMarmota](https://github.com/georgexin01/i-have-a-marmota) are pending |
| Android app and touch verification | Debug APK verified in emulator | [Android preset](../export_presets.cfg) and [toolchain setup](GODOT_RUNBOOK.md). Android 15 installed and launched offline, accepted 23 swipes through Stage 1 and started Stage 2. Physical handset timing and release acceptance remain open |
| Private Android install and local progress protection | Release 1.01 verified in emulator | [Signed APK](../builds/android/IHaveAMarmota-1.01.apk), [save format and recovery](TECHNICAL_DESIGN.md#offline-progress-protection). Offline play and resume passed. Physical handset testing remains open |
| Multiple game languages | Implemented | Home switches between English and Simplified Chinese. Verified menus, gameplay labels, tool descriptions, a real Stage Clear and local language persistence |
| Illustrated Home title in both languages | Verified on desktop | [English](../reference/art/interface/home-en-432x769.png) and [Chinese](../reference/art/interface/home-zh-432x769.png) assets switch with the language control and retain accessible localized text |
| Tutorial registration, Google Sheets progress and Top 100 | Pilot implemented and checked in desktop Godot | [Implementation and rollout plan](LEADERBOARD_SHEETS.md). Live writes and Android verification remain pending |
| Animated registration wait without a dimmed backdrop | Verified in desktop Godot | [Registration pilot checks](PROJECT_PROGRESS.md#online-registration-and-leaderboard-pilot) |
| Illustrated leaderboard, hidden scrollbar, stage 0 accounts, avatars, and startup prefetch | Godot checked and Apps Script version 3 deployed | [Leaderboard refresh and art](LEADERBOARD_SHEETS.md#leaderboard-presentation-and-refresh). Android touch and authenticated live rows remain pending |
| Android 1.08 APK and private Drive delivery | Signed, inspected, and verified in Drive | [Android release checks](PROJECT_PROGRESS.md#android-release--2026-12-01). Android handset acceptance remains pending |
| Android 1.09 with match steering and return-to-pickup cancellation | Signed, inspected, and verified in Drive | [Android release checks](PROJECT_PROGRESS.md#android-release--2026-12-01). Android handset acceptance remains pending |
| Google rewarded tool refill | Campaign QA implements one refill for each exhausted tool per attempt | [Tool refill](PLAYER_FLOW_AND_RETRIES.md#reserve-an-admob-rewarded-retry). Production depends on consent, AdMob readiness and the owner hold |

## Decisions updated by later requests

- Idle tile artwork is upright at 0°. Shuffle is the temporary exception. The 128 px and 256 px mascot loops supersede the earlier tiny pixel art sizes.
- The board stays white and borderless with 20% opacity botanical accents. Startup and Home share one of ten randomly selected portrait scenes.
- Returning a held tile to its pickup point restores the old group and allows either axis. The picked tile alone can initiate a clear. A companion-only alignment restores the entire group.
- The current shuffle takes about 3.4 seconds and uses three turns with a slow arrival. Restart restores the stage and progress reset retains the confirmation.
- The current transition uses a full-screen maple trail painting with sparse drifting leaves. The scene switches under full cover while the leaves keep falling and gradually fade.
- The stage picker displays 20 numbered slots at once. The original campaign continues past the 10,000-stage milestone. Online ladders and Google rewarded retries remain integration designs.

At handoff, update this tracker when an item's status or next check changes. The progress note records which version and checks support the status.
