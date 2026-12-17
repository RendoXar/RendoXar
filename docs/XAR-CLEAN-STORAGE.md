# Xar Clean Storage Standard

Scope: Xar utility family. Consolidation approved and effective 2026-12-17. The approved safety boundaries remain; product-specific persistent data, permissions and OS integration must be documented. This standard is not a migration or cleanup instruction.

## 01 / Common contract

- Keep the portable binary and shipped assets in the program directory. Persist only data needed for an approved product function, in a documented canonical location. No hidden fallback, unnecessary duplication, persistent preview/thumbnail cache, telemetry, application-created registry entries, background service or permanent general logs.
- Distinguish application-owned settings, user-selected input/output, recovery data and OS-owned traces. A portable binary does not imply all application data is portable, and neither implies an absence of OS traces. Never claim that Windows cannot retain its own files or traces.
- Validate owned paths and files before writing or deleting; use identifiable app-owned temporary names and bounded cleanup. Never recursively delete user directories, unknown files, user outputs or the last recovery copy. Unexpected termination can leave temporary/unfinished files; retain ambiguous data and report actionable errors rather than guessing ownership.
- Migration must verify the replacement before deleting old settings. Preserve unknown or damaged existing data until a safe repair or explicit reset is authorized; do not silently overwrite it or weaken an existing fail-closed product guard. Settings temporaries may be cleaned on startup only when known, owned and safe. Preserve existing product-specific save/rollback semantics.
- Offer an explicit confirmed reset for the allowed local preferences. Reset must not remove user images, exported/renamed files, other tools' data or unresolved recovery. Explain the reset boundary and any partial failure.
- User-selected destinations and explicit profile exports are product features, not hidden storage. Do not equate selecting a path with permission to move/delete originals. Persist a durable journal where required for safe recovery; minimizing disk writes must not defeat recovery.

## 02 / Current storage models — documented exceptions

| Product | Application-owned persistent data | Boundary |
| --- | --- | --- |
| ImageXar | `%APPDATA%/RendoXar/ImageXar/settings.json` | Portable executable, per-user preferences; image previews/crop state in RAM. No persistent job history. |
| WallpaperXar | `%APPDATA%/RendoXar/WallpaperXar/settings.json` | Portable executable, per-user preferences; one explicitly enabled owned per-user startup shortcut; playback thread within the process, not a service. |
| RenameXar | `data/settings.json`, `data/history/`, `data/recovery/` beside executable | Approved fully portable exception: no AppData fallback. Durable journal before file mutations; no new renames without writable verified journal storage or while recovery is unresolved. |

The first two use the existing per-user default. RenameXar's exception is limited to that product. Completed job history defaults to 20, selectable 20/50/100; unresolved recovery is never automatically evicted. Reset preserves history/recovery, damaged settings backup and user files according to its contract. Carry executable and data together; file identity must be revalidated after movement to another machine. History is not a backup of file contents.

For exact paths, migration, reset and exceptions see [ImageXar storage](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/docs/XAR-CLEAN-STORAGE.md), [WallpaperXar storage](https://github.com/RendoXar/WallpaperXar/blob/98cf2dfe4e566bc3207a53f8a8b846e8e0ffad6c/docs/XAR-CLEAN-STORAGE.md), [RenameXar product contract](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/docs/PRODUCT-SPECIFICATION.md) and [implementation evidence](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/docs/RENAMEXAR-0.1.0-ACCEPTANCE.md). Do not copy one product's path or reset code into another. ImageXar category folders are created only during actual export; no deletion of user folders on profile changes/reset. WallpaperXar's optional shortcut may be removed only if it is the owned integration; Windows may maintain its own wallpaper files.

## 03 / Update staging

The [Xar Updater Standard](XAR-UPDATER-STANDARD.md) is canonical for download verification, RAM/staging boundaries, process synchronization, startup acknowledgement, rollback, backup retention and known-file cleanup. Optional update checks contact the fixed product's public GitHub release endpoints over HTTPS. Existing portable updaters stage only after consent in a unique app-owned directory beside the executable. Never remove unknown entries or recovery data to make a directory appear clean. This standard does not introduce a launcher or permanent update process.

## 04 / New products and sensitive data

Choose per-user or fully portable storage deliberately in the product contract, with permissions, ownership, retention, recovery and reset defined before implementation. This is not a requirement to migrate existing products. PassXar remains planning only. A security-critical product may require different memory lifetimes, no secret persistence, explicit clipboard/OS limitations or other storage exceptions; determine them from its approved threat model. Do not persist sensitive material just to follow a generic preferences/history pattern. Do not promise zero disk traces or absolute secret erasure from OS-managed systems without evidence. Safety, security and privacy take priority over resource optimization. Record approved exceptions locally.
