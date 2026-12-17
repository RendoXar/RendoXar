# Xar README standard

The shared public documentation convention for the Xar utility family by RendoXar. Consolidation approved 2026-12-17; reflects the established compact profile and product README design. Apply it to new projects and retain it when updating existing READMEs. This is a documentation convention, not a runtime dependency or release automation.

## 01 / Identity

- Product names use the existing CamelCase form, such as ImageXar, WallpaperXar and RenameXar.
- Store the banner as `assets/readme-banner.svg`, in the repository itself. Use the [ImageXar banner](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/assets/readme-banner.svg) as the master: 1000 × 170, dark background #0c1014, outline #313b43, shared X mark, cyan #1ecfee for the Xar suffix, Segoe UI / Arial, identical placement and “by RendoXar”. Change only the product name, accessible description and short technical subtitle through the authorized owner; do not invent a separate logo/layout. Asset creation or editing is Render Studio scope; README work alone does not grant asset permissions.
- Keep banners version-independent. Use truthful qualifiers such as “Rust (planned)” only for actual unreleased plans. A functioning development candidate is not merely planning, and a published release is not a development-only project. Do not imply GUI/framework choices for planning-only tools.
- Keep both `README.md` (English, default) and `README.de.md` (German). Update both together; match scope, capabilities, limitations, links and layout.

## 02 / Header and navigation

Use a centered HTML div with the local banner (width 100%, meaningful alt text), one bold sentence describing the purpose, a concise platform / technology / license or status line, and links in a consistent order.

| Actual public status | Navigation |
| --- | --- |
| Released / Verfügbar | Downloads · Source · Report an issue · Xar family |
| Implemented development candidate / Entwicklungsversion | Source · Issues & ideas · Xar family; clearly identify no public release, no public download link |
| Planning / In Planung | Project · Issues & ideas · Xar family; no download or unconfirmed license, no implemented claims |

Finish the header with the same language switch: English · Deutsch. Separate header/body with the approved section divider or a horizontal rule. The established product divider is [this pinned shared SVG](https://github.com/RendoXar/RendoXar/blob/cc385fab7f50333fc9a7cc13e6bb49c7e1f57584/assets/section-divider.svg); product READMEs may reference the existing pinned raw asset. Use supported GitHub Markdown/HTML, meaningful alt for informative images, empty alt for purely decorative dividers, and layout readable on GitHub light/dark themes. No arbitrary CSS or dependency on external decorative services.

## 03 / Content order

| Released utility | Planned utility |
| --- | --- |
| Overview / Überblick | Overview / Überblick |
| Features / Funktionen | Planned features / Geplante Funktionen |
| Download and use / Download und Bedienung | Technology / Technik |
| Product-specific behavior, safeguards and limits | Project status / Projektstatus |
| Updates / Aktualisierungen | License / Lizenz (or clearly undecided) |
| Local data and privacy / Lokale Daten und Datenschutz | — |
| Build from source / Aus dem Quellcode bauen | — |
| License / Lizenz | — |

An implemented but unreleased candidate uses the released structure where applicable, replacing Download and use with a truthful status/build section and omitting non-existent public downloads. Optional workflow and quality/architecture subsections belong where useful to the user. Use concise numbered sections (`01 / Overview` etc.), product-specific icons in compact tables, and established section dividers without decoration overload. Keep stable existing anchors where practical. Preserve verified product-specific limits, safety warnings, storage model and actual build instructions. Distinguish target specifications, implemented functionality, exact build evidence, native acceptance, and publication. Only use owner-approved/verified screenshots of the documented UI, not mockups, private paths or unconfirmed visual states.

Link to the current release endpoint for downloads and version-independent checksum instructions; explain placeholders and the difference between checksum integrity and a publisher signature. A dated/versioned milestone may appear as factual context with a direct release link; avoid hard-coded version numbers in usage examples. Prefer durable repository URLs for docs not shipped in portable ZIPs. Do not present Task Manager observations as private commit or guaranteed memory, CI times as guaranteed performance, passing automated tests as complete native acceptance, or a draft as released. Keep detailed evidence in the existing technical record, not duplicated in the public README.

## 04 / Footer

Use the approved divider or a horizontal rule and a centered footer with fixed identity lines:

**Xar utility family · by RendoXar**

**Professional Software. Unprofessional Developers.**

*Compact. Consistent. Focused.*

English: Standalone. Local. Focused on what matters.

German: Eigenständig. Lokal. Auf das Wesentliche konzentriert.

A small divider may precede `Quality Assurance by **IG Stein.**`. Finish with links to [RENDOXAR HQ](https://rendoxar.de/) and [GitHub](https://github.com/RendoXar).

## 05 / Public profile

The [RendoXar profile](https://github.com/RendoXar) uses the approved centered studio identity, numbered sections, existing section divider, compact product overview table, philosophy, HQ link and centered studio footer. Keep one scalable row per public product (name/icon, verified status/platform/technology, concise purpose and valid links); no stack of full-width product banners. The canonical product banner stays in its own product README; do not copy it into the profile. This reconciles the previous profile banner rule with the adopted compact presentation. If a studio master banner is separately approved and supplied by Render Studio, it may replace the typographic studio header; no new asset is required here.

Keep EN/DE synchronized; list only approved public projects, real statuses and the HQ website. If a profile row includes a version, use the actual published version and update it on the next authorized status change; do not treat it as the source of truth. No private repository, private implementation detail or planning-only feature presented as available. PassXar remains planning; do not add a public row unless the public project/status is verified and approved for listing. The existing public profile is not a technical specification. Chaotic Documentation Studio owns public README changes; central standard adoption belongs to project leadership.

## 06 / Review checklist

- [ ] Product name, banner and accessible text match.
- [ ] EN/DE describe the same capabilities and limits; headings/navigation and anchors work.
- [ ] Links point to actual authorized sources; published assets exist before claiming downloads.
- [ ] Status, technology, license, privacy, storage and build claims are supported by the repository.
- [ ] Automated evidence, practical tests and observations are labeled by their actual scope and source; no stale milestone presented as current.
- [ ] No version-dependent usage examples, obsolete planning labels or unsupported visual claims.
- [ ] Profile updated if an approved public utility is added or its public status/description changes; unrelated rows left intact.
- [ ] Existing product banner/footer and compact profile remain consistent; no unauthorized asset edits.
- [ ] Documentation-only changes do not require a software version bump or build/release. Scope and diff verified before delivery.

Use the manual `XAR-SYNC` procedure in [AGENTS.md](../AGENTS.md) for a bounded maintenance request. It does not expand permissions or trigger automation.
