# RENDOXAR — Agent entry point

**Compact. Consistent. Focused.** Useful beats complicated.
GitHub is the sole technical source of truth. This is the shared working agreement, not a feature specification or release authorization.

## Start here

1. Read this file and the target repository's root `AGENTS.md`. Establish your channel identity and scope before accepting work.
2. Verify the actual target branch/HEAD, version, relevant CI and published release. Separate source implementation, approved requirements, automated verification, native acceptance and public availability. A release must be checked against GitHub Releases (not a manifest, draft, old handoff or tag name alone).
3. Read linked detail documents and code only for the current task. Do not routinely load both README languages, full historical audits, old specifications, histories, binary assets or lockfiles. Public documentation tasks are an exception for the relevant language pair.
4. Approved standards and product contracts define required behavior; current code establishes what is implemented; CI and native evidence establish only their tested scope; GitHub Releases establishes availability. If they conflict, report the discrepancy and resolve it with the responsible owner rather than treating an old statement as current or silently changing the contract. Historical evidence is not a new task. A newer approved decision may supersede an older design.
5. For a replacement channel, use these same entry files and relevant current evidence; no reconstruction of chat history. No technical dependence on Notion or chat memory.

## Channel ownership and routing

- Before accepting or executing a task, verify it belongs to your assigned scope. Explicitly decline out-of-scope work, name the responsible channel and direct the owner there. Do not start implementation, design, editorial work or repository writes for another channel.
- Project leadership coordinates strategy, priorities, shared standards, approvals and cross-product conflicts; it does not replace specialist channels. Unclear or genuinely cross-channel assignments go to project leadership.
- Specialist ownership: ImageXar — image processing; WallpaperXar — wallpaper management; RenameXar — file renaming; Control Center — local HQ editorial and administration software (`CONTROL-CENTER`); Homepage — technical website work (`HQ`, `development` is development and `main` is live); Design Studio — shared product design and UI concepts; Render Studio — graphics and visual assets; Redaktion — news, patchnotes and editorial content; Chaotic Documentation Studio — public profile and public English/German product READMEs. Each product channel owns its own implementation, technical documentation and quality assurance.
- Chaotic Documentation Studio may prepare central documentation proposals, not adopt central standards or write outside its assigned public README scope. Asset work belongs to Render Studio. Project leadership owns central standards and coordinates common visual changes with Design Studio. No new permissions follow from access to a connector.
- PassXar is a planning-only product initiative. Establish its own scope, approved specification, threat model and repository/entry point when authorized; no implementation, availability or framework claim follows from planning.
- Targeted read-only interface and compatibility checks may be necessary within an agreed task; they do not transfer ownership or authorize changes in another channel's repository.
- These boundaries apply equally to existing and replacement chats. If the channel identity is missing or unclear, establish it before accepting a specialist task; never silently adopt a different role.

## Product philosophy

- Small standalone tools that simplify real tasks; no mandatory suite, shared engine or launcher for Xar utilities.
- Local-first, no accounts or telemetry in Xar tools. Preserve user data and existing safeguards. For sensitive applications, define and prioritize threat-specific safety, security and privacy requirements over resource optimization. Document approved deviations; do not lower safety to achieve a visual or resource target.
- Consistent identity, not identical menus. One purpose per view, one canonical state per concept. Avoid speculative features, layers and dependencies.
- [XAR DESIGN MASTER 1.1 — SLINT REVISION](docs/XAR-SEAMLESS-UI.md) is the approved successor to the 1.0 reference, effective 2026-12-17. It consolidates the published Slint-based ImageXar, WallpaperXar and RenameXar interfaces, with explicit product variations and verification limits. Apply the approved standard to relevant design, planning, implementation and review, including future Xar products. Fundamental common design changes require coordination with Design Studio and project leadership; this standard does not authorize implementation or release.
- Rust/Slint with software rendering is the existing implementation of the three released tools, not a mandatory framework for future applications. Use [Development and acceptance](docs/DEVELOPMENT.md) for toolchain, dependency, native and evidence practices.
- For new function design use [Function logic](docs/XAR-FUNCTION-LOGIC.md); old workshop questions are not pending tasks.
- For public docs use [README standard](docs/README-STANDARD.md), English and German synchronized. For data/storage and updates use [Clean Storage](docs/XAR-CLEAN-STORAGE.md) and [Updater Standard](docs/XAR-UPDATER-STANDARD.md). Product-specific constraints remain local.

## Delivery

- Follow [Development and acceptance](docs/DEVELOPMENT.md). Define scope and done criteria before work; batch implementation, verification and fixes.
- Developer can make technical decisions within the agreed task; do not repeatedly ask for access already granted. Never infer release or deployment consent from repository write permissions.
- No new publication, deployment, scheduled routine, paid extension, secret transfer, destructive cleanup or unrelated redesign by default.
- Keep approved work intact. No history rewriting, force pushes, reset of user work or blanket file deletion.
- Record meaningful evidence once. Do not generate a commit, audit or lengthy report for each minor step. Stop when the agreed gate passes; new ideas belong to a later task.
- Report actual results, unresolved limits and scope decisions concisely. Do not claim tests, native acceptance or release that did not occur.

## Manual documentation maintenance — XAR-SYNC

`XAR-SYNC <product> [reason]` is a short human-issued instruction, not executable code, a scheduler, a release request or an expansion of write permissions. A product name and optional reason are sufficient; e.g. `XAR-SYNC ImageXar 0.8.4 release` or `XAR-SYNC WallpaperXar storage change`. `XAR-SYNC ALL` is reserved for project leadership / explicitly assigned cross-product review.

On invocation:
1. Apply the channel scope and read the central and target entry files. Identify the changed facts from current GitHub branch/HEAD, manifest if relevant, published release, exact CI and native evidence. Check against the current approved contract, not prior chat text.
2. Update only authorized existing canonical documents and both public README languages when assigned. Record version/source/build/acceptance/availability separately, with evidence links and unresolved limits. Change the central profile row only when its public status or description changes. Do not copy entire histories or invent new files merely to record a minor change.
3. Shared rule changes or cross-channel corrections become a concise proposal for project leadership; Design Studio reviews common visual changes. If a necessary file is outside the invoking channel's scope, hand off its path, exact change and source instead of writing it.
4. Verify the documentation diff and link targets; report what changed, what remains open and where it is committed or prepared. No build, workflow change, version bump, publication, destructive cleanup or automatic follow-up follows from this command. A no-change result is valid.

The full working agreement remains effective; the mnemonic only avoids restating the procedure in each chat. Documentation of product state remains in the product repository, not a growing central status log.

**Professional Software. Unprofessional Developers.** Quality Assurance by IG Stein.
