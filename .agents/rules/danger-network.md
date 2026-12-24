---
trigger: glob
description: "Danger zone: the two network modules, Google Drive and the ECB rate table (CLAUDE.md 7)."
globs: "core/drive/**, core/rates/**, feature/settings/**, feature/tools/**/converter/**, **/*Drive*, **/*Rates*, **/AndroidManifest.xml"
---

# Danger zone: the two network modules, Google Drive and the ECB rate table

### `:core:drive` (Google Drive, ADR-0034)
- **It uploads only what the nightly pass has already sealed and verified,** byte for byte. Never decrypt to upload, never encrypt again, never upload a database file, a draft, a log or anything computed.
- **`drive.file` is the only scope.** A wider one (`drive`, `drive.readonly`, `drive.appdata`) or a profile, email or ID-token request is a superseding ADR, not a code change.
- **The Google account is the one the user picked** (Android's account picker, before the consent sheet), kept in `app_meta` and passed to every authorization and to the revoke. Never let Play services guess among the phone's accounts, and never ask for the email scope to learn it.
- **LedgerFlow stores no Google token.** Each pass asks `AuthorizationClient` again; when it answers with a consent intent, the background pass stops and Settings says "Sign in again". It never opens UI from a worker.
- **A Drive failure never touches the local backup.** The upload is its own worker after the nightly pass, and `lastBackupAt` never waits for it.
- **An upload isn't done until Drive's `md5Checksum` matches the local file.** Only then does `lastDriveUploadAt` move, and only then are older backups deleted on Drive.
- **Turning Drive off never deletes the user's files on Drive.**

### `:core:rates` (the converter's rate table, ADR-0036)
- **One fixed address, fetched only on the user's tap.** No background fetch, no fetch on opening a screen, no worker, no retry loop. A second host is a superseding ADR.
- **The request carries nothing about the user:** a `GET` with no query string, no cookie, a fixed `User-Agent` of `LedgerFlow` (Android's default names the phone), and no redirect followed.
- **A fetched rate never reaches an entry.** Not `fx_rate_micro`, not a suggestion on the entry form or at review, not a "Use as amount". The module rule keeps `:core:rates` away from everything but the converter and `:app`.
- **Every fetched figure says it is indicative and gives the ECB's date**, not the time of the tap. The cache is public data in `filesDir/rates/`, never in the vault or a backup.
