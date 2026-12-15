# RENDOXAR — Agent entry point

**Compact. Consistent. Focused.** Useful beats complicated.
GitHub is the sole technical source of truth. This is the shared working agreement, not a feature specification.

## Start here
1. Read this file and only the target repository's root AGENTS.md.
2. Check the actual branch/HEAD, version, latest relevant CI or release and current task. Do not infer current status from old chat messages or audit entries.
3. Read linked detail documents or source files only when needed. Do not routinely load READMEs in both languages, complete audits, old specifications, histories, unrelated repositories, binary assets or lockfiles.
4. The current source and approved product contract control technical behavior; resolve contradictions explicitly. Historical evidence is not a new task. A newer decision may supersede an older design.
5. For a new channel, use these same two entry files; no reconstruction of the entire project history.

## Channel ownership and routing
- Before accepting or executing a task, verify it belongs to the current channel's assigned scope. If it does not, explicitly decline it in this channel, name the responsible channel and ask the project owner to continue there. Do not start implementation, design, editorial work or repository changes for another channel.
- Project leadership coordinates strategy, priorities, shared standards, approvals and cross-product conflicts; it does not replace the specialist channels. Unclear or genuinely cross-channel assignments go to project leadership.
- Specialist ownership: ImageXar — image processing; WallpaperXar — wallpaper management; RenameXar — file renaming; Control Center — local HQ editorial and administration software (CONTROL-CENTER); Homepage — technical website work (HQ, development branch; main is live); Design Studio — shared product design and UI concepts; Render Studio — graphics and visual assets; Redaktion — news, patchnotes and editorial content. Each product channel owns its own implementation and quality assurance.
- Targeted read-only interface and compatibility checks may be necessary within an agreed task; they do not transfer ownership or authorize changes in another channel's repository.
- These boundaries apply equally to existing and replacement chats. At initialization, explicitly establish the channel identity and scope; technical channels read this file and the relevant product AGENTS.md and verify actual state. Creative channels load technical references only when needed. If the channel identity is missing or unclear, establish it before accepting a specialist task; never silently adopt a different role.

## Product philosophy
- Small standalone tools that simplify real tasks; no mandatory suite, shared engine or launcher for Xar utilities.
- Local-first, no accounts or telemetry in Xar tools. Preserve user data and existing safeguards.
- Consistent identity, not identical menus. One purpose per view, one canonical state per concept. Avoid speculative features, layers and dependencies.
- For all UI design, planning, implementation and review in ImageXar, WallpaperXar and RenameXar, read and apply [XAR DESIGN MASTER 1.0 / SEAMLESS UI](docs/XAR-SEAMLESS-UI.md). The approved visual baseline is ImageXar v0.7.0 (15 December 2026); keep product-specific workflows and allow small functional adaptations that preserve the shared identity. Coordinate fundamental changes with project leadership; this standard does not authorize code changes or releases.
- For new function design use the method in [Function logic](docs/XAR-FUNCTION-LOGIC.md); historical workshop questions are not pending tasks.
- For public docs use [README standard](docs/README-STANDARD.md), English and German synchronized.
- For data/storage and updates use [Clean Storage](docs/XAR-CLEAN-STORAGE.md) and [Updater Standard](docs/XAR-UPDATER-STANDARD.md). Product-specific constraints remain local.

## Delivery
- Follow [Development and acceptance](docs/DEVELOPMENT.md). Define scope and done criteria before work; batch implementation, verification and fixes.
- Developer can make technical decisions within the agreed task; do not repeatedly ask for access already granted. Never infer release or deployment consent from repository write permissions.
- No new publication, deployment, scheduled routine, paid extension, secret transfer, destructive cleanup or unrelated redesign by default.
- Keep approved work intact. No history rewriting, force pushes, reset of user work or blanket file deletion.
- Record meaningful evidence once. Do not generate a commit, audit or lengthy report for each minor step. Stop when the agreed gate passes; new ideas belong to a later task.
- Report actual results, unresolved limits and any scope decisions concisely. Do not claim tests, native acceptance or release that did not occur.

**Professional Software. Unprofessional Developers.** Quality Assurance by IG Stein.
