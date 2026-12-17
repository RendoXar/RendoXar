# Xar Updater Standard 1.0 — consolidated reference

Status: accepted 1.0 safety contract, 2026-12-14; reference and process consolidation approved 2026-12-17. Applies to standalone Xar Windows utilities implementing the shared updater. The safety contract is not weakened, no implementation or release is authorized. New products must define whether an updater is appropriate, then implement and test the approved contract before claiming conformance. Security-specific deviations require project leadership approval.

Current implementation references (pinned source snapshots): [ImageXar 0.8.3 updater core](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/src/updater_core.rs), [WallpaperXar 0.6.0 updater](https://github.com/RendoXar/WallpaperXar/blob/98cf2dfe4e566bc3207a53f8a8b846e8e0ffad6c/src/updater.rs), [RenameXar 0.1.0 updater core](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/src/updater_core.rs). These are separate implementations, not a shared runtime and not proof of full native conformance. The earlier WallpaperXar 0.4.2 / ImageXar 0.5.1 references remain historical evidence in the [pinned audit](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/docs/XAR-UPDATER-AUDIT.md).

## 1. Distribution and consent

- Portable Windows x64 executable with a stable product-specific filename, in a writable program directory. No launcher, installer, service or permanent updater process.
- Query only the fixed product's public GitHub releases over HTTPS. Accept newer stable numeric versions, not drafts, prereleases or downgrades.
- Explicitly separate checking, downloading and installation. Optional startup checks default to off. Never install without user consent.
- Require the exact release asset name, bounded size (64 MiB executable limit), MZ header, and matching SHA-256 entry in `SHA256SUMS.txt`. Downloads remain in memory until installation. Validate again from disk immediately before replacement after the parent releases its lock; recheck staging paths, unchanged expected digest and executable hash. No weakening of verification to improve resource use.
- SHA-256 over HTTPS checks integrity; unsigned releases do not establish publisher authenticity by code signature. Do not describe this as signed distribution. A future security-critical product needs a separate authenticity/threat-model decision; the current unsigned contract is not proof of adequate security for all future tools.
- Save settings before exit. Defer update while conflicting work is active or a product-specific recovery/settings guard blocks it. Do not alter user documents, wallpaper folders, image exports, rename journals or startup preferences.

## 2. Staging and replacement

Use a unique sibling directory beside the portable executable: `.<product>-update-<pid>-<timestamp>` (lowercase product). The current executable supplies `helper.exe`; `new.exe` is the verified replacement. `expected.sha256` and `wait.lock` support verification and synchronization; `old.exe` is the previous executable. `ready` and `done` are startup/finish markers.

Validate staging paths, filenames and regular files; do not overwrite existing backup or unknown entries. Keep a separate recovery copy whenever replacement has begun. The helper waits for the original process to release its exclusive lock (up to 60 seconds); do not replace the executable while that process is running. Revalidate immediately before replacement as specified above. Launch the replacement with `--xar-updated` and the staging directory name.

## 3. Startup and recovery

The launched process writes `ready` after its first UI frame. The helper monitors that exact child process and a valid ready marker, for up to 40 seconds. Renderer-specific first-frame hooks may differ; do not acknowledge before actual startup readiness.

| Condition | Required behavior |
| --- | --- |
| New version confirms startup | Record `done=ok`; remove `old.exe`; allow cleanup. |
| New version cannot launch | Restore the previous executable; restart and await its startup confirmation. |
| New process exits early | Restore and restart the previous executable; await confirmation. |
| New process does not confirm startup within 40 seconds | Terminate only the launched child, verify its exit, then restore and restart. |
| Child cannot be stopped, filesystem operation fails, or recovery cannot be confirmed | Retain recovery files when available, show an actionable error, do not report success. |

Allow up to 10 seconds for a terminated child to exit. Never kill processes by executable name or affect another application instance. Restore byte-for-byte from `old.exe`, preserving a separate copy until the restored process confirms startup. Clear stale `ready` before relaunch, pass rollback reason and language via `--xar-rollback`, and wait up to 40 seconds again. Only then write `done=rollback` and remove `old.exe`. No recursive deletion of user or unknown directories. A failed restoration must not discard the last recovery copy. If the restored program times out, stop that specific child where possible and keep the backup.

## 4. Clean Storage and messaging

After confirmed update or rollback, the acknowledged application cleans the known staging files (`helper.exe`, `new.exe`, `expected.sha256`, `wait.lock`, `ready`, `done`) when `done` exists and `old.exe` is absent. Retry briefly for Windows file locks. Cleanup must not delete `old.exe`, unknown files or user data. Report recovery failures in German or English according to the initiating application's language; OS error details may follow Windows' language. Successful rollback notification is displayed by the restored application, not a blocking helper dialog. Interrupted updates and locked files can leave a recovery directory: retain it and investigate, never delete blindly.

Follow [Xar Clean Storage](XAR-CLEAN-STORAGE.md). Configuration stays in the approved product-specific location: ImageXar/WallpaperXar per-user, RenameXar fully portable beside its EXE. No telemetry or scheduled background updater. The updater does not migrate or clean another product's data.

## 5. Release and verification

- Follow the target's actual build/approval process in [Development and acceptance](DEVELOPMENT.md). ImageXar and WallpaperXar currently build/draft on `Cargo.toml` changes on main (also explicit manual dispatch); RenameXar builds only on deliberate marker/workflow changes or manual dispatch. A build artifact or draft is not a public release. No change to workflows or trigger policy follows from this standard.
- Passing Windows CI and relevant practical recovery tests remain the safety gate. Test invalid executable, early exit, startup timeout and failure of restored startup using isolated program and settings directories. Assert byte integrity, exact process identity/exit, backup retention or cleanup as appropriate, correct dialog, and unchanged productive executables/settings. Use actual program copies for successful recovery tests. Explicit owner deferrals must be recorded with scope and residual risk; they do not count as a pass or weaken this gate for future products.
- When updating from an older installed version, that older version supplies the helper. The newer behavior is available for updates initiated by the newer version. Verify the transition as relevant, not just the new helper in isolation.
- See the [historical audit](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/docs/XAR-UPDATER-AUDIT.md) and [historical manual Windows test harness](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/tools/Xar-Updater-Audit.ps1). The pinned harness is manual QA only, not a runtime dependency or release installer. Review its assumptions against current product-specific storage, process and integration behavior before reuse.

### Current evidence and limitations (2026-12-17)

| Product | Evidence | Unverified or limited |
| --- | --- | --- |
| ImageXar | [0.8.0 renderer/release evidence](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/docs/SLINT-PORT.md#final-release-evidence--16-december-2026); [0.8.3 successful CI](https://github.com/RendoXar/ImageXar/actions/runs/49828261606) | Separate native Slint rollback acceptance deferred by owner; actual 0.7.0→0.8.0 update was unconfirmed in handoff. No new full native acceptance inferred. |
| WallpaperXar | [Dialog/rollback evidence](https://github.com/RendoXar/WallpaperXar/blob/98cf2dfe4e566bc3207a53f8a8b846e8e0ffad6c/docs/ISOLATED-FOLDER-DIALOG.md); owner-reported 6/6 isolated scenarios, including old-helper transition; bounded normal-use acceptance | No independently verified per-assertion transcript or actual live release/download path in that record; other native special cases remain limited. |
| RenameXar | [Acceptance record](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/docs/RENAMEXAR-0.1.0-ACCEPTANCE.md); [55/55-tested candidate CI](https://github.com/RendoXar/RenameXar/actions/runs/49936920657), actual public release separately verified | Practical live update/rollback acceptance unperformed in record; unresolved recovery and portable journal storage require product-specific guards. |

## 6. Scope and limits

A first UI frame is a startup acknowledgement, not proof of all application functions or long-term stability. Acceptance does not establish crash consistency after arbitrary power loss, behavior against malicious local filesystem races, all antivirus/file-lock/permission combinations, signed authenticity or every possible interruption. Failed/interrupted cleanup can require manual intervention; keep recovery files. APPDATA isolation does not isolate Windows global integrations (such as WallpaperXar's single-instance guard/startup shortcut); a portable directory alone may not isolate other global mechanisms either. Isolate real process identity and product data during tests, including differently named binaries with the same guard. Avoid changing productive integrations.

This standard freezes the accepted safety behavior, not a guarantee of absolute reliability. Extend only in response to a concrete approved requirement or defect; keep utilities standalone. PassXar is planning only; no updater implementation, signing or conformance claim is implied.
