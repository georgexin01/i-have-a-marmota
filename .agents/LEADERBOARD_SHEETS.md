# Online ladder with Google Sheets and Apps Script

## Registration and sync implementation plan

The Godot pilot gates campaign entry on registration and connectivity. The tutorial and local save persist independently. An interrupted submission is retried from the locally saved clear.

1. **Account pilot.** Use [Code.gs](../tools/leaderboard/Code.gs) with a separate test deployment. Enable the advanced Google Sheets service. Set `SPREADSHEET_ID` in Script Properties and keep the workbook restricted to its owner. The `User Account` tab uses the exact eight headers declared by the script. The pilot returns only rank, alias, highest stage and a marker for the current player on the leaderboard.
2. **Device credentials and entry gate.** Generate a random installation UUID plus an independent 32-byte secret with a secure random generator. Store the secret before the first registration request so the same request can be retried. The server issues a separate player ID and stores a token hash. Keep credentials in Android app storage protected by Keystore, and keep the app's HTTPS endpoint in configuration. Avoid IP addresses, hardware identifiers and shared secrets in the APK. Startup continues independently of the online check. The Play button, stage picker and tutorial completion allow a cached signed-in player to use saved local unlocks offline. First-time entry and explicit sign-in can require account verification. A server-confirmed missing account opens registration. Show request failures only in the corresponding user action, and keep retry available.
3. **Progress and reconnect.** Read the server profile after a confirmed resume. Keep the local save and a persistent queue of committed clears. Reconnect with bounded backoff and send queued clears in order. If connectivity or the API fails during gameplay, pause the board while retaining progress and reopen play when an authenticated request succeeds. A lost registration response reuses the same installation ID and token. Existing local unlocks require an explicit migration policy. The pilot starts online progress at Stage 1.
4. **Leaderboard view.** Reuse the Settings illustration and soft sweep. Use a compact top-right row with a settings button and a leaderboard button visible for connected, registered users. Keep touch targets large. The homepage welcome label sits above Play. The leaderboard scrolls up to 100 rows, has a fixed header, distinct treatments for the top three and a separate current-player rank if outside the list. Use equal ranks for equal stages and a stable order within ties. Stage Clear can show the confirmed rank or a pending sync state.
5. **Public launch.** The pilot records client claims and does not prove wins. For verified public rankings, issue attempts and replay the submitted moves server-side against the approved board and rules. Add gateway rate limits, a cached leaderboard snapshot, username moderation, account deletion in the app and on the web, and recovery for reinstall or device change. Use a test workbook and Android device to check redirects, simultaneous registrations, replayed requests, disconnection at each screen and request, reserved characters in names, deletion, and the rank cutoff before switching to production exports.

## Reinstall recovery

1. Keep the existing installation ID and token for normal resume. Add the `recovery_hash` header to column K of **User Account** on a test workbook before deploying the recovery-capable Apps Script. Existing columns A–J and existing rows are preserved. The endpoint advertises `recovery_supported` only if K1 has this exact header.
2. An authenticated installation enrolls a 32-byte random recovery key. The server stores its purpose-specific SHA-256 digest in K through `enroll_recovery`. Once enrollment succeeds, **Settings → Back up account**, above **Terms & Conditions**, lets the player copy the code. Keep copied codes private. Store only the digest in Sheets.
3. A guest with a restored Android recovery key requests `recover` before exposing manual entry. If backup is absent or the key is rejected, the guest can use **Find old account**. A network failure retains the pending request. The server replaces only column B and D on the original row, revokes the previous installation credential, and returns the same player ID, nickname and highest cleared stage. Retry with the same new installation and token is idempotent.
4. In a recovery-enabled Android export, system backup includes only `marmota_recovery_v1.key`. Device-bound encrypted save slots, account tokens and move history remain local. Resume on the same install preserves the current attempt. After reinstall, the server restores confirmed progress and the game opens the next unlocked stage. It does not recreate a partially played board.
5. Verify that an existing player can upgrade without a data reset, enroll, complete Android backup, uninstall/reinstall in a test profile and resume with the same player ID. Test without backup, with a wrong code, after an interrupted restore, and with a second account trying to overwrite the first. Verify no extra spreadsheet rows and no production writes during QA. The owner must approve a live rollout and verify recovery before releasing it. Reinstall before enrollment cannot be recovered through this route.

## Leaderboard presentation and refresh

The first authenticated profile queues a leaderboard fetch. Opening the ladder uses the in-memory snapshot and asks for a background refresh. Duplicate requests coalesce. A failed refresh keeps the current rows, and a successful update preserves scroll position. Account changes and failed authorization clear the snapshot.

Apps Script deployment version 3 includes active accounts at stage 0. Equal stages share a rank, and the Top 100 cutoff remains. The response sends an avatar index derived from the player ID without exposing the ID.

Deployment version 4 adds authenticated `reset_progress`. The server resets the caller's `highest_cleared_stage` and clears their `stage_updated_at_utc` in one write. The account stays active. The client persists `online.reset_pending` before restarting training, blocks old unlock and score sync while the reset is pending, then fetches fresh rankings after the server confirms Stage 0. Replaying an earlier stage refreshes the rank after completion and keeps the highest clear. The deployed health check passed. A live account reset still needs verification when the player chooses Confirm Reset.

An active board, Pause → Resume, and Restart Stage use local data. The Stage Clear dialog reports pending leaderboard sync after a failed request and leaves Next Stage available. Reset All Stages saves the local reset first and offers Continue offline during a Sheets sync. Later requests retry the saved reset, without reopening its dialog after the player continues. Run [the isolated connection regression](../tools/leaderboard/verify_offline_campaign.gd) to verify these boundaries without contacting production.

The built-in image generator produced the evergreen and gold bilingual wordmarks and the cream enamel trophy button, using the existing Settings button as the icon reference. Runtime assets are [English wordmark](../game/art/leaderboard-wordmark-en.png), [Chinese wordmark](../game/art/leaderboard-wordmark-zh.png), and [trophy](../game/art/leaderboard-trophy.png). The [avatar atlas](../game/art/leaderboard-mascot-avatars.png) crops the original chef, gardener, and winter marmot artwork into circular badges.

## Future verified ladder design

Apps Script version 5 uses [Code.gs](../tools/leaderboard/Code.gs). It authenticates before a full ranking read, caches successful anonymous schema checks for 30 seconds, caps new registrations at 60 per UTC hour, and spaces new stage writes by at least three seconds per account. Old clients receive `busy` on an early stage retry. The updated client defers retries without pausing the game. These limits protect the pilot's quota. Ranking still uses client-reported clears.

Drive permission metadata for the live workbook showed an owner and a directly shared editor, with no public or link permission. Confirm the editor's need before proceeding with owner-only access. Version 5 passed a live authenticated leaderboard read. See [deployment evidence](PROJECT_PROGRESS.md#system-companions).

## System companions

The existing `User Account` tab uses column I to label real accounts and column J for the last authenticated activity. The separate `Trail Companions` tab holds the [99 system nicknames](../tools/leaderboard/companion_names.json), with stable IDs and an explicit account type. Companions have no player tokens and do not contribute to real player counts or scores.

| Rule | Behavior |
|---|---|
| Capacity and display order | Real accounts take available Top 100 slots first. Companions fill unused slots. Sort the merged rows by cleared stage descending, with real accounts first at equal stages. Number the displayed rows consecutively from 1. Personal rank matches the highlighted row. Outside the Top 100, all leaderboard slots belong to real accounts and personal rank continues beyond 100 |
| Activity | Count active real accounts with registration, stage progress or an authenticated resume in the last seven days. Aim for `max(50, 99 − 5 × weekly active accounts)` active companions |
| Retention | Hide companions only when they fall outside the available Top 100 and there are more active companions than the target. A displayed companion can remain active above the target until real entries displace it |
| Progress | The December 2 roster was seeded once with shuffled Stage 0–10 values. On each hourly check, advance at most five eligible companions by one stage. Each next update is scheduled 18–66 hours later. Each companion aims to trail the leader by a stable gap of 1–12 stages |
| Leader reset | Keep displaying the stored `cleared_stage`, even when it exceeds the real leader's stage. Automatic advancement resumes when the stored stage is below the new target |

1. Read the workbook metadata and confirm columns I and J are free. Add the two columns and seed the system roster at Stage 0 with staggered UTC due dates. Read back all 99 names, types, and initial states.
2. Verify [Code.gs](../tools/leaderboard/Code.gs) with the Apps Script test harness. Exercise an elapsed clock, repeat triggers, a leader reset, both rank limits and real activity changes.
3. Deploy the updated code to the existing web app. As the script owner, run `installCompanionClock` once. Check Triggers for one hourly `tickCompanions`. The function is idempotent for the trigger owner. [Installable triggers](https://developers.google.com/apps-script/guides/triggers/installable)
4. Verify that both account types sort by stage, that a companion above the real leader displays its stored stage, and that the personal rank matches the highlighted row. Verify scheduled updates against the Sheet.

Web App version 9 returns the same combined rank in the player's summary and their row. The current game source requests nicknames up to 26 characters and wraps long nicknames. Version 1.11 receives names capped at 24 characters to match its validation.

Keep offline single player local in `user://`, with its own unlocks and replay data. Online Ladder is an optional mode. A ranked stage clear can submit an attempt and show the online result. A failed request never cancels local play or traps the clear menu. Offline runs and ad-assisted runs do not enter the main ladder.

Prototype with **Godot `HTTPRequest` → Apps Script web app → private Google Sheet** for a small controlled group. Keep the Godot client behind a `LeaderboardService` interface so a future backend can replace Sheets. Sheets is a storage and operator view for the pilot. Public competitive play needs a trusted service for player identity, replay validation and rate limits.

## Suggested workbook

Use stable IDs, column headers in `snake_case`, and server timestamps in UTC. Use a separate test workbook and deployment before any live data is introduced.

| Tab | Headers | Purpose |
|---|---|---|
| `levels` | `level_id, stage_number, level_revision, rules_version, manifest_hash, active` | Registers approved original boards for server replay |
| `challenges` | `challenge_id, season_id, level_id, level_revision, rules_version, active_from_utc, status` | Fixes the level and rules for an online attempt. No countdown while playing |
| `players` | `player_id, display_name, status, created_at_utc` | Maps an authenticated player to a public alias. Keep account data outside the public view |
| `runs` | `run_id, request_id, player_id, challenge_id, level_revision, rules_version, result, pairs_cleared, assist_used, replay_hash, submitted_at_utc` | Append an accepted submission once. Keep replay data accessible only to validators if retained for dispute review |
| `ladder_snapshot` | `season_id, snapshot_revision, rank, player_id, display_name, highest_stage, generated_at_utc` | Operator view. Serve a bounded public projection with rank, alias and highest verified stage |

Suggested ranking is highest verified stage in the season. Equal progress shares rank. Use a stable display order inside ties and keep elapsed time out of scoring. Verify the expected challenge/version and previous ranked unlocks before updating the player's best stage.

## Godot and Apps Script exchange

1. Use `doGet(e)` for challenge and ladder reads. Use `doPost(e)` for ranked submissions. Pass a schema version and return JSON with `ok` and an application error code where needed. Start with one bounded ladder page and an optional authenticated player rank, instead of reading the full workbook on every request.
2. Issue the attempt server-side for the player and the exact level revision. For submission send the run ID, idempotency request ID, revision and ordered move trace. Derive the result and score by replaying the trace against the approved level and rules in the trusted service. A client-reported count, player ID or assist flag cannot prove a ranked result.
3. Validate request shape and attempt ownership before work. Put the duplicate check and append inside an Apps Script script lock for the pilot. A repeated request ID with the same payload returns the previous result. A changed payload or an already finalized run is rejected. Calculate the ladder only from verified runs. If a cache or snapshot update fails, rebuild it from runs.
4. Store credentials and configuration on the server. Keep the Sheet itself private. Write public aliases as literal strings using Sheets API `RAW` or equivalent safe handling, and constrain their length. Publish only the intended projection. A game executable must not contain a Sheet editor credential or backend signing secret.
5. Check deployment access and execution identity explicitly. Apps Script can run as the deployer or the accessing user. Deploying as the owner does not authenticate the requester. For public launch, put a proper authenticated, rate-limited API in front of writes or replace the pilot altogether.
6. Apps Script Content Service can redirect the response to a one-time `script.googleusercontent.com` URL. Enable Android internet permission in the online build's export preset. Test the deployed flow on Android, including POST once, JSON receipt after redirection, retries, quoted aliases, duplicate requests, server failure, quota limits and stale revision. Parse the JSON `ok` field as well as the transport result. Treat a transport timeout as an unknown submission until it is retried with the same request ID.

Use a capped pending queue only for valid ranked attempts. Indicate sending, accepted, rejected, or offline in the UI. A retry should use the original attempt and request ID. Normal play and returning home remain available immediately. Cache ladder reads briefly, use bounded exponential backoff on transient failures, and measure the pilot against its real account quotas and latency. Move beyond Sheets if concurrency or moderation needs outgrow that setup.

## Primary references

- [Godot HTTPRequest](https://docs.godotengine.org/en/4.7/classes/class_httprequest.html) and [Godot HTTP tutorial](https://docs.godotengine.org/en/4.7/tutorials/networking/http_request_class.html).
- [Apps Script web apps and execution identities](https://developers.google.com/apps-script/guides/web), [Content Service redirects](https://developers.google.com/apps-script/guides/content), [Script locks](https://developers.google.com/apps-script/reference/lock/lock-service), and [Apps Script quotas](https://developers.google.com/apps-script/guides/services/quotas).
- [Sheets append](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values/append), [literal input values](https://developers.google.com/workspace/sheets/api/reference/rest/v4/ValueInputOption), and [Sheets API limits](https://developers.google.com/workspace/sheets/api/limits).

The live `User Account` headers and restricted permissions were checked on 2026-12-01. The deployed health endpoint returned version 1 to Godot. Desktop Godot verified the registration gate, reconnect flow and presentation with an isolated profile. Live registration, progress writes and Android verification remain pending.
