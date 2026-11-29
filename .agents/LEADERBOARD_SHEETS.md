# Online ladder with Google Sheets and Apps Script

## Scope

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

This is a project design. Create the actual Sheet and deployment when integration work begins.
