---
workflow_id: marmota-godot-mobile-puzzle
description: Build and verify an original portrait Godot tile puzzle from product brief to device and release candidate.
triggers:
  - Marmota development workflow
  - Marmota first playable
  - end-to-end Marmota game development
not_for:
  - a single isolated Godot edit
  - other Godot projects
---

# Development workflow

Use the [project skill](skills/marmota-godot-2d/SKILL.md) during implementation and the [runbook](GODOT_RUNBOOK.md) for engine commands. Advance one milestone at a time and record results in [Project progress](PROJECT_PROGRESS.md).

| Step | Output | Gate |
|---|---|---|
| 1. Define the slice | One screen, exact win/loss rules, original theme and explicit nonessential features | [Brief](GAME_BRIEF.md) and [technical design](TECHNICAL_DESIGN.md) agree. Confirm engine, root, renderer and existing scene state |
| 2. Graybox | Portrait main scene, board, reusable tile and feedback using plain shapes | Run the main scene and clearly distinguish valid and invalid input |
| 3. Playable rules | Authored level resource, pure puzzle state, win and retry | Replay the selected prototype's documented legal and rejected moves. Check full-tray loss and last-slot match if testing the tray mode |
| 4. Content production | A teaching level, a harder level, original anime marmot mascot, tile faces, sound and UI theme | [Art pipeline](ART_PIPELINE.md) passes thumbnail, in-engine, localization and asset source checks. Keep graybox skins available for diagnosis |
| 5. Mobile UX and persistence | Safe area, responsive board, touch feedback, localized strings, resume, settings and accessible cues | Check at least two aspect ratios and real touch. Resume mid-level, retry and recover from missing/invalid saves. Verify target languages and glyphs |
| 6. Release candidate | Android debug APK, device sign-off and signed release package when requested. Evaluate iOS separately | Verify app ID, templates, build version, install, offline launch and performance on the actual target. Keep signing material out of the repository |
| 7. Handoff and iterate | Current milestone, decisions, next risk and compact evidence log | Record engine build, level ID/seed, device or host, exact launch and outcome. Recheck gates affected by changes |

When art feedback changes hit targets or occlusion, rerun the input and board checks. At each milestone with visual changes, compare the captures and repeat the [visual effects review](VISUAL_EFFECTS.md). For a new tool, compare native CLI and the candidate against the same small task before adopting it. A visible prototype, a headless pass and a device build each prove different parts of the workflow.

## Work from the latest decision

1. Start from the matching row in the [index](INDEX.md) and open the owning note for the slice. Search the [request tracker](REQUEST_TRACKER.md) for a prior request and open the [handoff](PROJECT_HANDOFF.md) section if the same decision has changed before. Record which earlier decision the new request supersedes. Use references to extract observable mechanics, layout needs and art qualities. Create original layouts, assets and branding.
2. Build one complete interaction before increasing the number of stages or assets. Keep legal moves and solution replay separate from pointer, animation and sprite code. For changes to generation, verify even symbols, legal openings, complete solutions, alternate seeds and save revisions. Compare the early, middle and maximum board sizes.
3. Generate or source original art with provenance. Save masters separately from runtime derivatives. Compare icons at launcher size, tile faces at maximum density, and screens in both locales. Verify transparent alpha and embedded references after a clean import. Keep audio and animated feedback tied to the committed impact, clear or transition.
4. Test the smallest relevant rule suite, then exercise the normal player path in a disposable project and save profile. Capture representative portrait sizes and test pause, interruption and restores when affected. Use an emulator or handset for platform evidence and keep claims specific to that environment.
5. For private Android delivery, build from a clean allowlist, increment both versions and retain the app ID and signer. Check the archive, manifest and installed behavior. Upload the verified APK as a new file, confirm owner-only access and compare its size or available checksum. Record the released link and checks in [progress](PROJECT_PROGRESS.md) and update the open request statuses.
6. For explicit Google Play release or ads work, follow the [Play and AdMob runbook](GOOGLE_PLAY_AND_ADMOB.md). Confirm the signing migration before onboarding and verify test traffic before requesting ads.

## First playable build order

The main game is on-board pair sliding. The tray remains a separate comparison fixture. Choose thresholds and tile sizes after a phone review.

### On-board slide

1. Open [Main.tscn](../game/Main.tscn) in the 2D editor and run the [endless campaign](../game/stages.gd). Follow the [four-direction input contract](PAIR_SLIDE_GAMEPLAY.md) and [Godot pair slide workflow](GODOT_PAIR_SLIDE_WORKFLOW.md).
2. Replay the [group drag cases](GROUP_DRAG_CASES.md) when changing rules, board geometry or input. Verify pause and app resume on Android. Playtest the 10 × 12 opening and measure finger targeting on the 14 × 18 maximum grid.
3. Continue the [offline menus and retries](PLAYER_FLOW_AND_RETRIES.md) work and review [generated artwork](PANTRY_IMAGE_ASSETS.md) at gameplay scale. Test the reserved AdMob adapter on a device once offline play is approved. Prototype the [Sheets and Apps Script ladder](LEADERBOARD_SHEETS.md) independently using a test workbook and test accounts when online work begins.

### Tray comparison

1. Use the [original teaching board](../reference/design/teaching-board-v1.json). On a portrait `Main.tscn`, show its two layers, a seven-slot tray, a visible retry button and text feedback. Each tile's location is a half-tile grid coordinate. Shared edges leave both tiles exposed, while positive-area overlap from a higher layer blocks the lower tile.
2. Let mouse and touch taps issue the same selection command. Commit the board and tray exactly once, clear any resulting triple, then evaluate win or loss. Exercise the fixture's blocked move, win, loss, and final-slot match. Retry should restore the exact opening state.
3. Add drag only after taps work. Give an exposed tile a temporary visual preview while one pointer owns the gesture. Commit through the same selection command when released over the tray. Release outside it, cancellation, or interrupted focus restores the tile without moving it in game state. Keep tapping available and test both paths on a phone.
4. Put the prototype on Android early. Test touch, narrow portrait layout, pause/resume, quick restart and offline launch while placeholder art is still easy to change. Add the mascot and tile skin through the [art pipeline](ART_PIPELINE.md) once hit areas are settled.
5. Author a second original board and replay its solution. Increase depth or variety one variable at a time. Track win, loss and confusion during playtests before deciding difficulty, boosters or a larger level set.

When a milestone changes the status of a request, record the evidence in the owning note and update the [request tracker](REQUEST_TRACKER.md). Link new permanent guidance from the [index](INDEX.md). Keep project-specific findings here. If a checked technique applies to other Godot projects, use the global Codex AI Growth route to review a small, source-backed change to the shared Godot skill.
