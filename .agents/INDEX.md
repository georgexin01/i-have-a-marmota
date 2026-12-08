# Project knowledge

Choose the row for the current task. Open the relevant section and follow further links when the issue crosses into another area. Check [Project progress](PROJECT_PROGRESS.md) by heading or exact keyword when you need prior evidence, a regression baseline, or the latest release status.

| Task | Read |
|---|---|
| Product, rules, portrait layout or screenshot references | [Game brief](GAME_BRIEF.md) |
| Reference gameplay evidence, engine choice, touch/drag, and WeChat options | [Gameplay and engine research](GAMEPLAY_RESEARCH.md) |
| Tile matching, drag, Hint, Undo, or Shuffle | [Pair slide gameplay](PAIR_SLIDE_GAMEPLAY.md). For drag regressions start with [release cases](GROUP_DRAG_CASES.md#press-preview-and-release) and `game/puzzle_board.gd`, then follow calls into `game/puzzle_drag.gd` or `game/puzzle_rules.gd`. Campaign drag scans first occupied cells across gaps. Releasing inside the pickup cell cancels. |
| Stage creation, reset, or guaranteed solutions | [Seeded generation](PAIR_SLIDE_GAMEPLAY.md#starting-campaign-and-seeded-generation), `game/stages.gd`, `tools/verify_campaign.gd`. For current Shuffle layouts, use `tools/verify_chain_shuffle.gd` |
| First-play training, pause, stage-clear screens, offline play, and Google rewarded retries | [Player flow and retries](PLAYER_FLOW_AND_RETRIES.md) |
| Home settings, language/audio controls, Terms & Conditions, or popup backdrop behavior | [Player flow and retries](PLAYER_FLOW_AND_RETRIES.md), `game/SettingsMenu.tscn`, `game/settings_menu.gd` |
| Online registration, ladder pilot, Google Sheets schema, or Apps Script connection | [Leaderboard integration](LEADERBOARD_SHEETS.md#registration-and-sync-implementation-plan) and [pilot evidence](PROJECT_PROGRESS.md#online-registration-and-leaderboard-pilot) |
| Plan or build a complete milestone | [Development workflow](WORKFLOW.md) |
| Review the full project history, tools and Markdown map | [Development handoff](PROJECT_HANDOFF.md) |
| Review all requested features, evidence and remaining work | [Request tracker](REQUEST_TRACKER.md) |
| Edit, run or test Godot | [Project skill](skills/marmota-godot-2d/SKILL.md). Open the [runbook](GODOT_RUNBOOK.md) for engine commands or the [pair slide workflow](GODOT_PAIR_SLIDE_WORKFLOW.md) for gameplay implementation steps |
| Red editor output, missing imports, parse errors or runtime warnings | [Error triage](GODOT_RUNBOOK.md#triage-red-editor-output) |
| APK, app version, or private Google Drive delivery | [Private Android publish](GODOT_RUNBOOK.md#private-android-publish) and the matching Android release entry in [Project progress](PROJECT_PROGRESS.md) |
| Explicit Google Play release, AAB automation, AdMob, test devices, or AdSense | [Google Play and AdMob runbook](GOOGLE_PLAY_AND_ADMOB.md). Apply the [test traffic gate](GOOGLE_PLAY_AND_ADMOB.md#priority-zero--testing-without-live-traffic) before any ad test |
| Puzzle data, stacking, taps, tray, saves or localization | [Technical design](TECHNICAL_DESIGN.md) |
| Original board data and repeatable first playable scenarios | [Playable stages](../game/stages.gd), [early slide fixture](../reference/design/slide-board-v1.json), [tray fixture](../reference/design/teaching-board-v1.json) |
| Mascot, tile texture, ImageGen prompt or optional Blender asset | [Art pipeline](ART_PIPELINE.md) |
| Main anime standard, mahjong proportions, animation look and palette | [Visual direction](ART_DIRECTION.md) |
| Generated portrait backdrop, UI skins, board, effects and prompt set | [Pantry image assets](PANTRY_IMAGE_ASSETS.md) |
| Lighting, borders, glow, gradients, particles and transition reviews | [Visual effects](VISUAL_EFFECTS.md) |
| Choose free tutorials, assets, skills, test tools or editor integrations | [Research catalog](RESEARCH_CATALOG.md) |
| Reuse a SinProject process or establish evidence for a handoff | [SinProject transfer](SINPROJECT_TRANSFER.md) |

## Execute a verification

From the project root, set `$godot` to the console executable in the [runbook](GODOT_RUNBOOK.md#control-and-verification).

| Change | Command | Pass |
|---|---|---|
| Campaign generator or replay | `& $godot --headless --path . --script res://tools/verify_campaign.gd -- 250` | Exit 0 and `ENDLESS_OK`; omit `-- 250` for the full 10,001-stage verifier |
| Shuffle layout | `& $godot --headless --path . --script res://tools/verify_chain_shuffle.gd` | Exit 0 and `CHAIN_SHUFFLE_OK` |
| Portrait input or drag | Exercise [release cases](GROUP_DRAG_CASES.md#press-preview-and-release) in a disposable profile | Record input method, viewport, expected state and observed state |

## Diagnose a repeat issue

1. Capture the first relevant error or one reproducible player action. Identify the entry point using `rg -n` in the owning folder.
2. Read the owning function, the affected caller and the applicable rule. Reuse evidence already in the chat. Recheck mutable facts such as the working file or installed build when they matter.
3. Use the closest existing check for the fix and one adjacent failure case. Read test summaries and relevant error lines first. If results disagree with expectations, inspect the next caller, related rule or runtime log.
4. Hand off the symptom, file or symbol, change, exact verification and open gap. Use a fresh chat for an unrelated task and carry over those facts when the work continues.

Global Codex entry point on this host is `C:/Users/user/.codex/skills/godot-game-development/SKILL.md`. Project startup works through [AGENTS.md](../AGENTS.md) without that host path.
