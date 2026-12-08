# Play App content for Marmota

Use this inventory in **Play Console → App content** for the first no-ads release. Recheck the exact signed bundle and every active Play version before submitting. Use [Google Play and AdMob](GOOGLE_PLAY_AND_ADMOB.md) for publishing and the live ads hold.

Use the [store listing draft](PLAY_STORE_LISTING.md) for English and Simplified Chinese metadata, the Maple icon, feature graphic and actual Android screenshots.

## Create the first app

The signed-in personal Play Console showed **Create your first app** on 2026-12-03. The create form requires the app name, default language, Game, Free or Paid, policy declarations, and acceptance of the Play App Signing Terms of Service. The owner must accept the terms and confirm Free or Paid. A published free app cannot be changed to paid on that listing. Use `I Have a Marmota` and the confirmed default language. Choose the app signing strategy before first upload so Play updates can preserve existing private-install saves. The local [code-22 preflight](PROJECT_PROGRESS.md#current-no-ads-play-bundle--2026-12-03) matches the existing private 1.19 APK signer. Check the exact release bundle and Play's app-signing certificate before distributing. [Create app](https://support.google.com/googleplay/android-developer/answer/9859152) · [Play App Signing](https://support.google.com/googleplay/android-developer/answer/9842756)

## Declaration evidence

### Financial features preflight

For the current Marmota build, open **App content → Actioned → Financial features** and verify that **My app doesn't provide any financial features** is selected. The game uses local tool charges and a stage leaderboard. It provides no wallet, money transfer, or real-world reward. Reassess the declaration if the game adds those features. In **Publishing overview**, confirm **Financial features declaration updated** is part of the intended submission before sending it. [Google Play financial features declaration](https://support.google.com/googleplay/android-developer/answer/13849271)

| Play item | Marmota evidence and next check |
|---|---|
| Ads | The no-ads preflight AAB contains the full game and no Google Mobile Ads SDK. A no-ads declaration applies only to the verified no-ads release. The separate Campaign QA APK uses Google's sample ads, a separate package and a disabled production endpoint. Before releasing advertising, update the declaration, privacy policy and Data safety for the exact SDK and configuration. |
| Personal info and identifiers | [Account client](../game/online_account.gd) sends the chosen nickname, randomly generated installation ID, and authorization credentials over HTTPS. [Apps Script](../tools/leaderboard/Code.gs) assigns a player ID and stores the nickname, installation and player IDs, token hash, optional recovery hash, highest cleared stage and UTC registration, stage-update and activity timestamps. Review nickname under Name and/or User IDs and identify the installation identifier using Google's form definitions. No hardware serial or IP matching is implemented by Marmota. |
| App activity and public display | Verified account sync sends stage clears. Active leaderboard participants can see other players' chosen nicknames, ranks, stages and derived avatar selections. Account credentials and recovery code do not appear in the leaderboard response. Disclose online progression, display purpose and this public visibility in the privacy policy. Evaluate whether the provider and public redistribution meet Google's definitions of collected and shared; retain the reasoning for each answer. |
| On-device data and Android backup | Audio preferences, language, board history and the authenticated local save remain in the app sandbox. The recovery-enabled bundle allows Android to back up only the dedicated recovery key. Confirm the policy describes Android backup separately from game-account recovery. A reinstalled device can recover the nickname and highest synced clear. The interrupted board is local. |
| Privacy policy | The bilingual [policy module](../tools/leaderboard/privacy-policy.mjs) and configurable Settings link are ready for local review. Publish the stable HTTPS page with the owner-approved contact, effective date and actual data retention. Verify access without sign-in and use the deployed URL in both the app and Play Console. See [privacy policy deployment](#privacy-policy-deployment). |
| Account deletion | Local source adds a confirmed Settings action and a bilingual web request page. Both use the existing Apps Script service with new handlers. Neither has been deployed. Confirm retention for Sheets revision history and backups before making erasure promises. |
| App access | Training is local. Campaign entry uses an online nickname registration and the network. Provide repeatable review instructions and test the flow from a fresh install without your personal account or recovery code. Add reviewer access in Play Console if restrictions require it. |
| Content rating and audience | Complete the questionnaire and choose the actual intended age groups for the listing. If a selected audience includes children, apply the Families policy and verify the exact SDK and child-directed settings before serving any ads. |

Official form and policy references are [Data safety](https://support.google.com/googleplay/android-developer/answer/10787469), [User Data](https://support.google.com/googleplay/android-developer/answer/10144311), [Account deletion](https://support.google.com/googleplay/android-developer/answer/13327111), [Families](https://support.google.com/googleplay/android-developer/answer/9893335), and [Google Mobile Ads data disclosure](https://developers.google.com/admob/android/privacy/play-data-disclosure).

## Play signing acceptance check

1. The existing private APK and local code-22 AAB match the same RSA 3072 signing certificate. Public certificate SHA-256 is `0F48DF9707CC565DF65C61DE2000A93077B4C4229B3B9434B606A6C68C9EC6CE`.
2. With the owner's approval, use the existing key option on the first release before distributing to internal testers. Use only the encrypted-key procedure supplied by the signed-in Play Console for this app. If registering a separate upload key, re-sign the AAB with that key for the upload and keep the private APK signing process unchanged.
3. Read the **App signing key certificate** SHA-256 in Play Console and compare it with the value above. If Play shows multiple certificates, record the certificate used for the intended tester device's Android version. Keep the upload certificate distinct. Verify the actual Play internal installation over the older private APK with a higher version code and a disposable save. A matching local AAB certificate does not substitute for this installation test. [Play signing](https://support.google.com/googleplay/android-developer/answer/9842756) · [Android signing](https://developer.android.com/studio/publish/app-signing)

## Account deletion acceptance check

1. Verify the Settings action on the intended build. The deletion request is durably queued on confirmation. A response marked successful allows the app to clear both save slots, local recovery data and old account credentials. Registration, recovery and sync wait until cleanup is finished.
2. Publish the [account deletion Worker](../tools/leaderboard/account-deletion-worker.mjs) at `/account-deletion` on the approved public HTTPS origin. It accepts the saved recovery code through a dedicated form with an explicit `DELETE` confirmation. The support address accepts requests when a code is unavailable. Define the support ownership check before publication. A nickname or public rank alone cannot authorize a deletion. Keep recovery codes out of email.
3. On a separate workbook, confirm unauthorized and canceled requests change no rows. Confirm a valid request removes the caller's account and ranking, prevents recovery with the old key, and preserves other rows. Test a lost response, retry, the expired credential and a fresh installation. Confirm how local identity, recovery files and server-linked progress are handled after authorization.
4. Verify the published link from a signed-out browser and from Play Console. Identify the exact retained data, retention period and reason if records must be kept.

### Web deployment bindings

1. First deploy the updated [Apps Script](../tools/leaderboard/Code.gs) against an isolated workbook. Add `WEB_DELETION_RELAY_TOKEN` as a random 32-byte lowercase hex secret in Script Properties. The web action stays disabled without this property.
2. Deploy the Worker module with `DELETION_PUBLIC_ORIGIN` set to the exact HTTPS origin, `DELETION_APPS_SCRIPT_URL` set to the intended versioned `/exec` deployment, `DELETION_SUPPORT_EMAIL` set to the verified public support mailbox, and `DELETION_RELAY_TOKEN` set as a Worker secret matching the script property. Retain no raw recovery code in URLs or service logs.
3. Run `node tools/leaderboard/verify_web_deletion.mjs` and require `WEB_ACCOUNT_DELETION_OK`. On the isolated deployment, repeat with a disposable account through the signed-out public page. Verify that replay within ten minutes does not affect another row, the removed recovery code cannot restore the account, and the help address reaches support. Confirm the public origin and support handling before production deployment.

After web deletion, old local saves on an installed device remain in app storage. The in-app flow separately verifies deletion with the service and clears local recovery data and account-linked progress. The app-storage option clears all local data. Check [Worker secrets](https://developers.cloudflare.com/workers/configuration/secrets/) and [Apps Script Content Service redirects](https://developers.google.com/apps-script/guides/content#redirects) during setup.

## Privacy policy deployment

### Marmota public HTML site

- The requested Play URL is `https://ihaveamarmota.freelesson.workers.dev/policy`. The dedicated Worker source is generated from [policy.html](../tools/privacy-site/policy.html) with [build.mjs](../tools/privacy-site/build.mjs). Run `node tools/privacy-site/verify.mjs` and require `MARMOTA_PRIVACY_SITE_OK`.
- [build.mjs](../tools/privacy-site/build.mjs) defaults to the publisher-confirmed public Play support contact. Set `MARMOTA_PRIVACY_EFFECTIVE_DATE` for production builds. The publisher confirmed on 2026-12-03 that Sheets revision history and backups have no fixed retention period.
- Verify the public canonical page and artwork without login before saving the link in Play Console. For the current in-game Settings URL validator, configure the same host's `/privacy-policy` alias, which redirects to `/policy`. Test the link on the next app export.

### Combined policy and automated deletion Worker

1. Bundle the [Worker entry point](../tools/leaderboard/account-deletion-worker.mjs) and its imported [policy module](../tools/leaderboard/privacy-policy.mjs) together. Route `/account-deletion` and `/privacy-policy` on the approved public HTTPS origin. Both pages use the same verified support mailbox.
2. Set `PRIVACY_EFFECTIVE_DATE` to the approved ISO date. Set `PRIVACY_RETENTION_EN` and `PRIVACY_RETENTION_ZH` to the reviewed plain-text retention policy. Cover deletion from the active workbook, provider revision history or backup retention, and any data retained for a legitimate reason. Confirm who handles requests without recovery codes. No sample mailbox, draft text or assumed period belongs in production.
3. From a signed-out browser, verify `/privacy-policy?lang=en`, `/privacy-policy?lang=zh`, the support link, and the linked external deletion flow. Set `marmota/privacy/policy_url` in the intended Godot release snapshot to that exact `https://<approved-host>/privacy-policy` URL. Settings hides the link until a configured HTTPS policy URL is present and opens the language matching the game. Export a fresh release candidate and verify the actual URL opens from Settings before submitting that same policy URL and `/account-deletion` in Play Console.
4. Review the text and Data safety again when the exact bundle adds an advertising SDK or changes online data handling. This policy describes the planned no-ads release with account deletion deployed. [Google Play User Data](https://support.google.com/googleplay/android-developer/answer/10144311)
