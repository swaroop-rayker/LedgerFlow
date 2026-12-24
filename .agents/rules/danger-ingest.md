---
trigger: glob
description: "Danger zone: SMS and notification capture, dedupe, Inbox, recurring candidates, drafts (CLAUDE.md 7)."
globs: "feature/ingest/**, feature/inbox/**, feature/entry/**, core/data/**/ingest/**, core/data/**/inbox/**, core/data/**/recurring/**, core/data/src/main/assets/parser_rules/**, testdata/**, **/*Draft*, **/*Pending*, **/*Recurring*"
---

# Danger zone: SMS and notification capture, dedupe, Inbox, recurring candidates, drafts

### `:feature:ingest`
- Capture adapters (SMS receiver, `NotificationIngestService`) do exactly one thing: normalize to `RawIngestEvent`, persist it, enqueue `ParseIngestWorker`. No parsing, no DB joins, no branching on source.
- The notification package allowlist filter runs **before** any notification body is read. Never log or persist content from a non-allowlisted package — this is a stated privacy guarantee, not an implementation detail.
- Cross-source dedupe is mandatory. A single UPI payment commonly fires both a bank SMS and a GPay notification; producing two pending rows is a bug with a named test (`Dedupe_SameTxnAcrossSources_ProducesOnePending`).
- Suppressed duplicates are **retained and visible** under the Inbox "Suppressed" filter. Never silently discarded.
- **A recurring item's candidate is not a capture** (V2-7). `EntrySource.RECURRING` is a generator like `IMPORT`: it writes through `PendingCandidateWriter` with the duplicate decision made by `RecurringMatcher` (a due date is days wide; the capture window is minutes), only after its window has closed with nothing captured. Don't widen the capture dedupe for it, and don't let anything but the approval turn it into an entry (Law 1).
- **A suppressed duplicate never notifies** (§5.1, P2-7). "Retained and visible" and "announced" are different promises: one payment fires a bank SMS *and* a payment-app notification, and buzzing twice is the dedupe layer defeated through a different surface. `ParseCapturedMessages` posts on a `Created` outcome only — and *cancels* `supersededPendingId`, because the sparse message usually lands first, is correctly announced as the only candidate there is, and then loses. `SuppressedCandidateDoesNotNotifyTest` guards both halves.
- **Anything reachable with no Activity alive must open the vault itself.** Capture adapters, `ParseIngestWorker` and the `[Approve]`/`[Discard]` notification actions all run in a process with no UI, and `VaultSession.requireDatabase()` *throws* there. Both ingest and pending repositories route through `openForBackgroundWork()` — no new wrap, no new key material, the same `openOnLaunch()` the UI calls, which §7 permits by forbidding `setUserAuthenticationRequired(true)` on the DEK-wrapping key. The failure mode is the reason this is written down: the throw lands in a `runCatching` and comes back as a clean `false`, so the action reports success and does nothing (BUG13, and BUG12's `d88ca85` before it). **If you add a repository method a background caller can reach, it opens the vault or it lies.** And if it is a *capture* entry point -- where a message arrives and is lost if not written now -- it opens it through `openForCapture()`, which reports a refused vault to Home's capture-gap window (BUG50, §16 Q16). A worker path that will retry uses plain `openVault()` and reports nothing.

### SMS receiver
- The receiver has ~10 seconds before the system kills it. It does exactly one thing: **write the raw SMS to `sms_raw` and enqueue a Worker.** No parsing, no network, no DB joins in the receiver.
- Never call `abortBroadcast()` — other SMS apps must still receive the message.
- Unparseable SMS from an allowlisted sender still creates a `PENDING` row with `confidence = 0`. **Never silently drop a financial SMS.**

### Draft persistence
Entry-form state persists to Room on every field change (300 ms debounce). If you find yourself holding a half-built entry only in a ViewModel field, that's BUG6 — fix it, don't ship it.
