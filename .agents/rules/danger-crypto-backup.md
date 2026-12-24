---
trigger: glob
description: "Danger zone: keys, recovery phrase, app lock, backup and restore (CLAUDE.md 7)."
globs: "core/crypto/**, core/data/**/vault/**, app/**/applock/**, feature/onboarding/**, core/ui/**/phrase/**, core/database/**/DatabaseKey*, **/*Backup*, **/*Restore*, **/*Recovery*, **/*Phrase*"
---

## 7. Danger Zones — read before touching

### `:core:crypto`
The DEK is multi-wrapped by two factors: Android Keystore (KEK-A) and the 24-word recovery phrase (KEK-B, mandatory). This is what prevents permanent data loss on factory reset or device migration. KEK-C (optional passphrase) is **dropped** — ADR-0011. The `wrapped_dek_pass.bin` slot and `KekId.PASSPHRASE` stay reserved and unwritten; that is deliberate, not an oversight.

- **Never** change the phrase→key derivation. It is pinned byte-for-byte in `SPEC.md` §7.2 and locked by committed golden test vectors. If that test fails, **the code is wrong — do not re-record the fixture.** Re-recording it silently orphans every backup a user has ever made.
- **Never** write a `.lfbk` whose header isn't passed as GCM AAD (`SPEC.md` §5.9). An unauthenticated header lets an attacker steer the restore path.
- **Never** make the Keystore path the only wrap.
- **Never** set `setUserAuthenticationRequired(true)` on the DEK-wrapping key — biometric re-enrollment would nuke the user's data.
- **The app lock (V2-3, SPEC §7.6) is a screen overlay and stays one.** It must never gate the vault opening, the DEK or any Keystore entry, and background work (capture, workers, notification actions, nightly backup) runs exactly as it did, locked or not. `AppLockStateTest` fails the build if `app/.../applock/` names `:core:crypto`, `:core:database`, the vault or the Keystore.
- **Never** add a third wrap without a superseding ADR. Backups are phrase-derived only, and a device-local convenience factor must never become the weakest link protecting a file that could leave the device.
- **`keepKeystoreKey` is for a restore that replaces a vault, and nothing else** (ADR-0033). It keeps the Keystore key the set-aside vault's wrap needs, so putting that vault back needs no words. First run and Recovery still make a new key: in Recovery the key is the thing that failed.
- **A restore from Settings sets the vault aside; it never deletes it** (ADR-0033). The set-aside copy goes only on the first clean launch after, and a restore that fails puts it back. It is not a backup and is never presented as one, the same rule as the pre-migration snapshot.
- **Never** add a "skip" or "remind me later" to the onboarding word challenge.
- **Never** wipe the database on a decryption failure. Route to the Recovery screen instead (`SPEC.md` §7.3).
- **A screen that holds the phrase forgets it explicitly when it is done with it** (BUG30). Onboarding, Recovery and restore are not navigation destinations — their ViewModels belong to the activity, so `onCleared` does not run while the app lives, and "forget on close" there is a promise nothing keeps. Clear on success and on leaving; keep on failure, so a wrong word is fixable.
- **Every node that shows or takes a word of the phrase uses `phraseSecret()`** (`:core:ui`, SPEC §9.6). TalkBack still reads it; other accessibility services and dump tools get an empty node, and Android 15+ blanks the window in screen sharing. A new phrase screen without it hands the words to any accessibility service on the phone.
- **SQLCipher's key is derived once per launch by `DatabaseKey`** (ADR-0029, BUG56), and nothing else builds a raw `x'…'` key. Its 256,000 is SQLCipher's default `kdf_iter` restated, not a tunable: the derived key must equal what SQLCipher would derive from the DEK, or no existing vault opens. If `Bug56_DerivedRawKeyOpensPassphraseVaultTest` fails after a library upgrade, SQLCipher's default derivation changed under vaults written with the old one: that is a format migration needing its own ADR, never a constant to bump or a test to adjust.
- Validate the BIP-39 checksum **before** running PBKDF2/HKDF — otherwise a typo costs the user 2048 HMAC-SHA512 rounds and looks like a hang.
- Any change here requires the backup→wipe→restore round-trip test to pass **before** the commit.

### Backup writer
Atomic only: write `.tmp` → fsync → **decrypt-and-parse to verify** → rename. A backup that hasn't been round-trip verified is not a backup, and `lastBackupAt` must not be updated for it. The same holds per receipt image: a copy whose landed bytes fail verification is counted `failed`, never `written`, and is not left in the folder, so the next pass writes it again. `AttachmentBackupFaultTest` injects flipped and truncated bytes between the write and the verifier for both the phrase and the nightly writer.
