# Xar README standard

The shared public documentation convention for the Xar utility family by RendoXar. Apply it to new projects and retain it when updating existing READMEs. This is a documentation convention, not a runtime dependency or release automation.

## 01 / Identity

- Product names use the existing CamelCase form, such as ImageXar, WallpaperXar and RenameXar.
- Store the banner as `assets/readme-banner.svg`, in the repository itself. Use the [ImageXar banner](https://github.com/RendoXar/ImageXar/blob/main/assets/readme-banner.svg) as the master: 1000 × 170, dark background #0c1014, outline #313b43, shared X mark, cyan #1ecfee for the Xar suffix, Segoe UI / Arial, identical placement and the text “by RendoXar”. Change only the product name, accessible description and short technical subtitle. Do not invent a separate logo or layout for each utility.
- Keep banners version-independent. Use truthful qualifiers such as “Rust (planned)” for unreleased plans.
- Keep both `README.md` (English, default) and `README.de.md` (German). Update both together.

## 02 / Header and navigation

Use a centered HTML div with the local banner (width 100%, meaningful alt text), one bold sentence describing the purpose, a concise platform / technology / license or status line, and links in a consistent order.

Released tools: Downloads · Source · Report an issue · Xar family.

Planned tools: Project · Issues & ideas · Xar family. Do not add a download link, an unconfirmed license, or claim implemented features.

Finish the header with the same language switch: English · Deutsch. Separate the header and body with a horizontal rule.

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

Use concise headings, tables where useful and plain language. Preserve verified product-specific limits, security warnings and actual build instructions. Distinguish planned capabilities from implemented features. Keep the release and checksum instructions free of hard-coded release versions; explain placeholders. Prefer durable repository URLs for documentation not shipped in portable ZIP packages. Do not claim native testing or release publication without evidence.

## 04 / Footer

Use a horizontal rule and a centered footer with the following fixed identity line:

**Xar utility family · by RendoXar**

English: Standalone. Local. Focused on what matters.

German: Eigenständig. Lokal. Auf das Wesentliche konzentriert.

Finish with links to [RENDOXAR HQ](https://rendoxar.de/) and [GitHub](https://github.com/RendoXar).

## 05 / Public profile

The [RendoXar profile](https://github.com/RendoXar) lists public Xar tools, their real status and the HQ website. Use each public product's canonical repository banner instead of maintaining a second copy in the profile. Keep the English and German profile pages synchronized. Do not expose private repositories or private implementation details.

## 06 / Review checklist

- [ ] Product name, banner and accessible text match.
- [ ] English and German describe the same capabilities and limitations.
- [ ] Navigation and footer match the convention; links resolve.
- [ ] Status, technology, license and download claims are supported by the repository.
- [ ] No version-dependent examples or stale names.
- [ ] Profile updated if a new public utility is added or its status changes.
- [ ] Documentation-only changes do not require a software version bump.
