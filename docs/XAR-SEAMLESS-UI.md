# RENDOXAR // XAR DESIGN MASTER 1.1 — SLINT REVISION

**Compact. Consistent. Focused.**

Status: approved by the project owner and Design Studio on 2026-12-17; effective as the shared visual standard. Retains the SEAMLESS principles of 1.0; replaces the old ImageXar 0.7.0/egui implementation references, not the identity. No redesign, implementation or release is initiated. Existing published versions are not automatically certified against the entire standard.

## 01 / Reference and scope

These are pinned source snapshots of the current published interfaces. The `ui/main.slint` file was checked against its corresponding release tag; the UI blobs match. The source snapshots include later documentation-only changes. Use these as visual implementation references, not common code, mandatory layouts or proof of exhaustive native visual acceptance.

| Product | Published release | Pinned UI and mark | Product-specific contract / evidence |
| --- | --- | --- | --- |
| ImageXar | [0.8.3](https://github.com/RendoXar/ImageXar/releases/tag/v0.8.3) | [UI](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/ui/main.slint) · [mark](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/ui/xar-mark.svg) | [Architecture and closing refinements](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/docs/ARCHITECTURE.md) · [CI](https://github.com/RendoXar/ImageXar/actions/runs/49828261606) |
| WallpaperXar | [0.6.0](https://github.com/RendoXar/WallpaperXar/releases/tag/v0.6.0) | [UI](https://github.com/RendoXar/WallpaperXar/blob/98cf2dfe4e566bc3207a53f8a8b846e8e0ffad6c/ui/main.slint) · [mark](https://github.com/RendoXar/WallpaperXar/blob/98cf2dfe4e566bc3207a53f8a8b846e8e0ffad6c/assets/xar-mark.svg) | [Bounded native acceptance](https://github.com/RendoXar/WallpaperXar/blob/98cf2dfe4e566bc3207a53f8a8b846e8e0ffad6c/docs/SLINT-ACCEPTANCE.md) · [CI](https://github.com/RendoXar/WallpaperXar/actions/runs/49682442916) |
| RenameXar | [0.1.0](https://github.com/RendoXar/RenameXar/releases/tag/v0.1.0) | [UI](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/ui/main.slint) · [mark](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/ui/xar-mark.svg) | [Approved A.2 contract](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/docs/PRODUCT-SPECIFICATION.md) · [acceptance](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/docs/RENAMEXAR-0.1.0-ACCEPTANCE.md) · [CI](https://github.com/RendoXar/RenameXar/actions/runs/49936920657) |

Use ImageXar for the guided workspace, restrained regular typography and alignment patterns; WallpaperXar for compact persistent controls; RenameXar for a direct, list-based rule workspace. The three use Rust, Slint 1.17.1, winit and software rendering. This is current implementation, not a framework mandate for future products. Keep applications independent, without a shared launcher, engine or mandatory runtime. PassXar is planning only; its workflow, security needs and technical choice require separate approval.

Evidence boundary: ImageXar 0.8.3 passed release CI; its separate final native acceptance is not established by that run. WallpaperXar has bounded owner acceptance, not an exhaustive native matrix. RenameXar's practical results belong to the earlier accepted baseline; the later 55/55-tested UI/timestamp correction has no documented final native UI/icon/smoke confirmation in the cited record. Publication does not substitute for those checks. Historical 1.0 and Concept E remain in Git history, not startup references.

## 02 / Design tokens / Designwerte

The shared palette is unchanged. The core roles below were found in all three current `global Xar` declarations; Warning is retained from 1.0 and is present in ImageXar and RenameXar (not declared as a global in WallpaperXar). This table is the common definition for both language sections.

| Role / Rolle | Hex | Scope / Geltung |
| --- | --- | --- |
| Window / Fenster | #11171C | Common / gemeinsam |
| Panel / Fläche | #13181D | Common / gemeinsam |
| Field / Eingabe | #0A0F13 | Common / gemeinsam |
| Border / Rahmen | #313B43 | Common / gemeinsam |
| Text | #E5EAED | Common / gemeinsam |
| Title / Titel | #F5F8FA | Common / gemeinsam |
| Xar Cyan | #1ECFEE | Common / gemeinsam |
| Muted / Dezent | #9AA8B2 | Common / gemeinsam |
| Success / Erfolg | #6BDD82 | Common / gemeinsam |
| Error / Fehler | #E17D7D | Common / gemeinsam |
| Warning / Warnung | #C5A36B | Shared semantic role; where needed / bei Bedarf |

Supporting colors are implementation references, not a universal widget state machine. Examples observed: selection #14343E, graphite #1D242A (Image/Rename), hover #233039, dark text on cyan #04161E, Wallpaper faint surface #192026, Image primary outline #52717B, Rename cyan primary outline/hover #64EBFA. Old 1.0 values #193A44 and #1E282F are not required active/open tokens in this revision; don't mechanically add them to products. Use tonal difference, clear semantic feedback and text/symbols in addition to color. Cyan marks active steps, selected controls, meaningful focus and update/primary emphasis; inactive choices are muted but legible. A primary action must be recognizable by position, label, contrast and state, not necessarily a filled cyan background.

## 03 / Typography, geometry and branding / Typografie, Maße und Branding

Use installed Segoe UI (appropriate fallback if unavailable), with regular text, selective emphasis and no redistributed system fonts. Sizes are logical UI lengths (Slint `px` in these references), not fixed physical pixels. The following table is shared by EN/DE. Observed values are practical baselines, not a requirement for pixel-identical controls.

| Element / Element | Reference / Referenz | Variation / Abweichung |
| --- | --- | --- |
| Default window font / Standard | Segoe UI, 14 | Wallpaper label 13 |
| Body, action, small text / Text, Aktion, klein | 14, 13, 11–12 | Context-specific / kontextabhängig |
| Workspace heading / Bereichstitel | 19 | Image mostly regular 400; Wallpaper bold 700; Rename mixed |
| Product wordmark / Produktname | 22, bold 700 | All three / alle drei |
| Version / Version | 11, muted | Product label from actual state / Produktstatus beachten |
| Footer signature / Footer | 12 | Image regular, Wallpaper/Rename bold |
| Common spacing / Abstand | 8; outer margins typically 12 | Different local layouts; Rename main spacing 9 |
| Action height / Aktionshöhe | 32 | Wallpaper standard Button 28 |
| Radius / Radius | 6 | Wallpaper icon action 4; checkbox 2 |
| Icon / Symbol | 16 typical | Product-specific assets |
| Header / Logo | 44 / 28 × 28 | Rename header in padded layout |
| Window controls / Fenstersteuerung | 32 × 25 | Image/Wallpaper SVG, Rename glyphs with accessible names |
| Checkbox / Auswahl | Image/Rename 18 × 18 indicator, min row 24 | Center vertically; adequate interaction area |
| Switch / Schalter | Image 36 × 20 track, 14 knob, min row 28 | Wallpaper uses own bound control |
| Principal action / Hauptaktion | Image graphite, 174-wide workflow buttons; Rename 144-wide cyan Check job | Wallpaper running-state switch, not a forced button |
| ImageXar preferred / minimum | 1120 × 760 / 760 × 560 | Product value, not universal |
| WallpaperXar preferred / minimum | 760 × 540 / 680 × 420 | Product value, not universal |
| RenameXar preferred / minimum | 1120 × 760 / 800 × 560 | Product value, native limits not exhaustively accepted |

The X mark is two interlocking silver/cyan chevrons; the three pinned SVG contents have identical geometry and colors. Use the existing mark and a white product prefix directly followed by cyan “Xar”; version muted. Footer signature: cyan slash and “by RendoXar”. Preserve the lightweight geometric icon style; do not add dependencies merely for decoration. The approved custom borderless Windows chrome includes minimize, maximize/restore, close, dragging and resize affordances as appropriate. Do not require identical icon implementations or tray close semantics. Verify native behaviors separately; source geometry alone does not establish DPI or accessibility acceptance.

## 04 / Seamless layout and interactions

- Header, task navigation where needed, workspace and footer form one coherent graphite surface. Avoid hard full-width decorative dividers; use alignment, spacing, tone and functional borders for fields, preview or selectable content. Do not add a menu or sidebar unless it serves the task.
- Use compact text navigation, tabs or guided steps when justified; active navigation cyan, completed step checks success-colored where used, pending/skipped states muted. Current focus must remain visible (underline, outline or appropriate equivalent). Do not require ImageXar's stepper elsewhere.
- Keep the principal action identifiable and tied to current readiness. ImageXar uses restrained graphite actions with primary outline and contextual footer; RenameXar uses a filled cyan Check job; WallpaperXar uses a running-state switch. All are valid product references, not a request to harmonize colors by redesign. Do not let a visual preference bypass confirmation or disabled/busy states.
- Give settings, update indication, history and status one canonical home. Place them in top navigation, footer or product-specific management views as justified; do not duplicate state. Keep settings accessible without losing the job. Report actual progress, warning, error, success and readiness. Clear stale page-specific feedback on real navigation while preserving relevant job errors/recovery state.
- Align control indicators and labels vertically. Make checked/unchecked and disabled states distinguishable without color alone. Provide keyboard focus, accessible names/actions (including icon-only controls), clear labels, readable contrast and usable hit areas in both languages.
- Design from the smallest supported window, keep critical actions reachable and scroll the relevant content region only. Program-owned settings and confirmation overlays should be centered and fit the available area. Native OS pickers remain appropriate; see Development for process isolation. No extra permanent surface for decorative content.
- Preserve the approved product's consent, original protection, privacy, recovery and update guards. A security-critical product may require different controls, state handling or visible warnings; safety takes priority over compactness.

## 05 / Product-specific adaptation

- **ImageXar:** Images → Outputs → required Crop → Review → explicit Convert → Results. Automatic outputs skip required crop; optional preview is available. Responsive thumbnail gallery, compact import and global output/archive fields in Images; no separate Locations page. Profiles are separate management; compact two-column editor and optional category folders; shortcuts use the same preferences. Settings is next to Profiles in the upper navigation; cyan Update available appears for ready download/installation and opens Updates. Settings tabs General/Updates/Maintenance. Footer holds branding, current principal action and meaningful status; no duplicate Settings entry. The 0.8.3 centered checkbox/switch and muted-label polish is an approved local refinement.
- **WallpaperXar:** direct independent monitor assignments, interval/mode/shuffle and playback controls; no guided stages. Compact persistent workspace, optional tray/startup integration; footer settings icon (accent when update available), running/stopped text and bound slideshow switch. Settings tabs General/Updates/Maintenance. Close-to-tray is product-specific; explicit exit is distinct. Preserve same-process playback and independent monitor state.
- **RenameXar:** approved A.2 workspace: synchronized original/proposed name columns in one virtualized list, compact import/filter/sort bar, horizontal rule chain and focused/collapsible parameters. Quick profile selection, footer Settings and History, cyan Check job, explicit confirmation before rename, recovery/results. Settings tabs General/Profiles/System, separate history/recovery view. Keep the current job on navigation. The source still labels the header version “Development/Entwicklung” despite public release; this is a product-local status discrepancy, not a shared branding rule. Do not silently change application code.
- **Future products:** define the actual task and safety contract first. Share palette, identity, hierarchy and interaction principles, not another tool's UI code or menu sequence. PassXar is a planning-only example; no claim about implemented screens, secrets, storage or clipboard behavior is implied. Framework and security exceptions require product/leadership approval.

Small functional adaptations to dimensions, navigation, controls and workflow are legitimate if shared identity and safety remain intact. Record significant deviations in the product repository. Fundamental common design changes require Design Studio and project leadership agreement.

## 06 / Application and acceptance

Read this standard alongside central and product AGENTS.md for relevant UI work. Use the pinned references for unspecified visual details, and verify current product source for later approved changes. If the local product contract conflicts with the shared standard, resolve it explicitly. See [Function Logic](XAR-FUNCTION-LOGIC.md).

Before implementing, agree on task flow and screen concept. Review the affected native Windows build, supported normal/minimum sizes, DPI, both languages, populated/empty/error states, keyboard focus, dialogs, hit areas and navigation transitions as relevant. Automated tests and code review do not establish native visual acceptance. Document verified results and explicit deferrals; do not reopen accepted work without a concrete reason. This revision itself changes no software and requires no new build.

---

# Deutsch — XAR DESIGN MASTER 1.1 / SLINT REVISION

**Kompakt. Einheitlich. Auf das Wesentliche konzentriert.**

Status: am 17.12.2026 durch den Projektinhaber und das Design Studio freigegeben; als gemeinsamer visueller Standard wirksam. Die SEAMLESS-Grundsätze aus 1.0 bleiben erhalten; ersetzt werden die alten ImageXar-0.7.0-/egui-Implementierungsreferenzen, nicht die Identität. Kein Redesign, keine Implementierung und kein Release werden ausgelöst. Bestehende Veröffentlichungen gelten nicht automatisch als vollständig konform.

## 01 / Referenz und Geltungsbereich

Die gemeinsame Referenztabelle in Abschnitt 01 der englischen Fassung gilt für beide Sprachen. Die Quellstände sind fixiert; die jeweiligen UI-Blobs stimmen mit den zugehörigen Release-Tags überein. Nachfolgende reine Dokumentationsänderungen sind enthalten. Die Referenzen zeigen die tatsächlichen Implementierungen, sind aber weder gemeinsame Codebasis, vorgeschriebene Oberflächen noch Nachweis einer vollständigen nativen Abnahme.

ImageXar dient als Referenz für geführte Arbeitsfläche, reguläre Typografie und Ausrichtung; WallpaperXar für kompakte dauerhafte Bedienung; RenameXar für direkte Listen-/Regelarbeitsfläche. Alle drei verwenden Rust, Slint 1.17.1, winit und Software-Rendering. Das ist der aktuelle Implementierungsstand, keine Framework-Pflicht für künftige Produkte. Eigenständige Werkzeuge ohne gemeinsamen Launcher, Engine oder verpflichtende Laufzeit. PassXar ist ausschließlich in Planung; Arbeitsablauf, Sicherheitsbedarf und Technologie sind separat freizugeben.

Prüfgrenzen: ImageXar 0.8.3 bestand Release-CI; die separate finale native Abnahme ist damit nicht belegt. WallpaperXar wurde im vereinbarten Umfang praktisch abgenommen, nicht in der vollständigen nativen Matrix. RenameXars praktische Ergebnisse gehören zum früheren akzeptierten Basisbuild; für den späteren mit 55/55 Tests geprüften UI-/Zeitstempel-Korrekturstand ist im verlinkten Nachweis keine finale native UI-/Icon-/Smoke-Abnahme dokumentiert. Veröffentlichung ersetzt diese Prüfungen nicht. Historische 1.0 und Konzept E bleiben in Git erhalten, sind aber keine aktuellen Einstiegsreferenzen.

## 02 / Designwerte

Die gemeinsame Farbtabelle in Abschnitt 02 gilt für beide Sprachen. Die Kernfarben sind unverändert und in allen drei aktuellen `global Xar`-Definitionen vorhanden; Warning bleibt als semantischer Wert aus 1.0 erhalten und ist in ImageXar und RenameXar global definiert, in WallpaperXar nicht. Unterstützende Farben sind konkrete Implementierungsreferenzen, kein universeller Widget-Zustandsautomat: z. B. Auswahl #14343E, Graphit #1D242A (Image/Rename), Hover #233039, dunkler Text auf Cyan #04161E, dezente Wallpaper-Fläche #192026, Image-Hauptaktionsrahmen #52717B, Rename-Cyan-Rahmen/Hover #64EBFA. Die alten 1.0-Werte #193A44 und #1E282F sind nicht mehr vorgeschriebene Aktiv-/Offen-Werte; nicht mechanisch ergänzen. Tonwerte, verständliche Rückmeldungen sowie Text/Symbole zusätzlich zu Farbe verwenden. Cyan kennzeichnet aktive Schritte, Auswahl, relevanten Fokus und Update-/Hauptaktionsbetonung; inaktive Auswahl bleibt dezent und lesbar. Die Hauptaktion muss über Position, Beschriftung, Kontrast und Zustand erkennbar sein, nicht zwingend durch vollflächiges Cyan.

## 03 / Typografie, Geometrie und Branding

Installierte Segoe UI mit geeignetem Fallback, regulärer Text und gezielte Hervorhebung; keine Weitergabe von Systemschriftdateien. Die gemeinsame Maßtabelle in Abschnitt 03 gilt für beide Sprachen. Es handelt sich um logische UI-Längen (Slint `px` in den Referenzen), nicht physische Pixel; die beobachteten Werte sind praktische Referenzen und keine Pflicht zur pixelidentischen Darstellung.

Das X-Zeichen besteht aus zwei ineinandergreifenden Winkeln in Silber/Cyan. Die drei fixierten SVG-Inhalte besitzen identische Geometrie und Farben. Vorhandenes Zeichen, weißer Produktpräfix unmittelbar gefolgt von cyanfarbenem „Xar“, dezente Version. Footer: cyanfarbener Schrägstrich und „by RendoXar“. Geometrisch leichte Icons; keine Abhängigkeiten allein zur Dekoration. Freigegebene eigene rahmenlose Windows-Fenstersteuerung mit Minimieren, Maximieren/Wiederherstellen, Schließen, Verschieben und Größenänderung nach Bedarf. Keine Pflicht zu identischen Icons oder Tray-Schließsemantik. Native Funktionen separat prüfen; Quellmaße belegen keine DPI- oder Barrierefreiheitsabnahme.

## 04 / Zusammenhängende Oberfläche und Bedienung

- Header, ggf. Aufgabennavigation, Arbeitsfläche und Footer bilden eine durchgehende Graphitfläche. Keine harten dekorativen Vollbreitentrenner; Ausrichtung, Abstände, Tonwerte und funktionale Rahmen für Felder, Vorschau oder Auswahl. Menüs und Seitenleisten nur bei tatsächlichem Nutzen.
- Kompakte Textnavigation, Reiter oder geführte Schritte nach Bedarf; aktive Navigation Cyan, erledigte Schritte ggf. mit Erfolgs-Häkchen, ausstehende/übersprungene dezent. Fokus sichtbar halten (Unterstreichung, Rahmen oder gleichwertig). ImageXars Schrittanzeige nicht überall verlangen.
- Hauptaktion erkennbar und an die Auftragsbereitschaft gekoppelt halten. ImageXar nutzt dezente Graphit-Aktionen mit Hauptaktionsrahmen und kontextbezogenen Footer; RenameXar einen gefüllten cyanfarbenen Prüfbutton; WallpaperXar einen Wiedergabeschalter. Alle sind gültige Produktreferenzen, kein Auftrag zur farblichen Vereinheitlichung durch Redesign. Bestätigung und Sperrzustände nicht zugunsten der Optik umgehen.
- Einstellungen, Updatehinweis, Verlauf und Status erhalten jeweils einen Hauptplatz. Obere Navigation, Footer oder passende Verwaltungsansicht je nach Aufgabe; kein doppelter Zustand. Auftragszustand beim Wechsel erhalten. Tatsächlichen Fortschritt, Warnung, Fehler, Erfolg und Bereitschaft anzeigen. Alte ansichtsbezogene Meldungen beim tatsächlichen Wechsel entfernen, relevante Auftragsfehler/Wiederherstellungszustände erhalten.
- Indikatoren und Texte vertikal ausrichten. Ausgewählt/nicht ausgewählt und deaktiviert auch ohne Farbe unterscheidbar. Sichtbarer Tastaturfokus, zugängliche Namen/Aktionen auch für reine Icons, klare Texte, lesbarer Kontrast und bedienbare Klickflächen in beiden Sprachen.
- Vom kleinsten unterstützten Fenster aus gestalten; wichtige Aktionen erreichbar halten und nur die benötigte Inhaltsregion scrollen. Programmeigene Einstellungs- und Bestätigungsdialoge zentriert und passend zum verfügbaren Platz. Native OS-Auswahl bleibt sinnvoll; Prozessisolierung siehe Development. Keine dauerhafte Fläche nur für Dekoration.
- Freigegebene Zustimmung, Originalschutz, Datenschutz, Wiederherstellungs- und Updatesperren erhalten. Sicherheitskritische Produkte dürfen andere Bedienelemente, Zustände oder sichtbare Warnungen benötigen; Sicherheit hat Vorrang vor Kompaktheit.

## 05 / Produktspezifische Anpassung

- **ImageXar:** Bilder → Ausgaben → notwendiger Zuschnitt → Prüfung → ausdrückliches Konvertieren → Ergebnis. Automatische Ausgaben überspringen Pflichtzuschnitt, freiwillige Vorschau möglich. Responsive Galerie, kompakter Import, globale Ziel-/Archivordner in Bilder; keine separate Ansicht Speicherorte. Profile separat; kompakter zweispaltiger Editor und optionale Kategorieordner; Schnellzugriffe nutzen dieselben Einstellungen. Einstellungen neben Profile oben, cyanfarbener Updatehinweis bei bereitstehendem Download/Installation öffnet Updates. Reiter Allgemein/Updates/Wartung. Footer mit Branding, kontextgerechter Hauptaktion und relevantem Status; kein doppelter Einstellungseinstieg. Zentrierte Checkboxen/Schalter und dezente Beschriftungen aus 0.8.3 sind freigegebene lokale Verfeinerungen.
- **WallpaperXar:** direkte unabhängige Monitorzuweisung, Intervall/Modus/Zufall und Wiedergabe; keine geführten Schritte. Kompakte dauerhafte Arbeitsfläche, optional Tray/Autostart; im Footer Einstellungssymbol (bei Update verfügbar akzentuiert), Aktiv-/Gestoppt-Text und gebundener Diashowschalter. Reiter Allgemein/Updates/Wartung. Schließen in Tray ist produktspezifisch; ausdrückliches Beenden ist separat. Wiedergabe im selben Prozess und unabhängigen Monitorzustand erhalten.
- **RenameXar:** freigegebene A.2-Arbeitsfläche: synchronisierte Original-/Zielnamen in einer virtualisierten Liste, kompakte Import-/Filter-/Sortierleiste, horizontale Regelkette und fokussierte/einklappbare Parameter. Schnelle Profilwahl, Footer Einstellungen und Verlauf, cyanfarbener Auftrag-prüfen-Button, ausdrückliche Bestätigung vor Umbenennung, Wiederherstellung/Ergebnis. Reiter Allgemein/Profile/System und separate Verlaufs-/Wiederherstellungsansicht. Auftrag beim Wechsel erhalten. Im Quellstand steht in der Kopfzeile trotz Veröffentlichung noch „Development/Entwicklung“; das ist eine lokale Statusabweichung, keine gemeinsame Brandingregel. Nicht still den Code ändern.
- **Künftige Produkte:** tatsächliche Aufgabe und Sicherheitsvertrag zuerst definieren. Farbwelt, Identität, Hierarchie und Bedienprinzipien teilen, nicht UI-Code oder Menüreihenfolge eines anderen Werkzeugs. PassXar ist ein reines Planungsvorhaben; keine Aussage über implementierte Ansichten, Geheimnisse, Speicherung oder Zwischenablage. Framework und Sicherheitsabweichungen brauchen Produkt-/Projektleitungsfreigabe.

Kleine funktionsbedingte Abweichungen an Maßen, Navigation, Bedienelementen und Ablauf sind zulässig, wenn Identität und Sicherheit erhalten bleiben. Wesentliche Abweichungen im Produkt-Repository festhalten. Grundlegende gemeinsame Designänderungen mit Design Studio und Projektleitung abstimmen.

## 06 / Anwendung und Abnahme

Bei relevanten UI-Aufgaben diesen Standard neben zentraler und produktspezifischer AGENTS.md lesen. Für nicht beschriebene Details die fixierten Referenzen verwenden; spätere genehmigte Änderungen am aktuellen Produktquellstand verifizieren. Konflikte mit dem lokalen Produktvertrag ausdrücklich klären. Siehe [Funktionslogik](XAR-FUNCTION-LOGIC.md).

Vor Implementierung Ablauf und Oberflächenkonzept abstimmen. Betroffenen nativen Windows-Build, unterstützte normale/kleinste Fenster, DPI, beide Sprachen, gefüllte/leere/Fehlerzustände, Tastaturfokus, Dialoge, Klickflächen und Navigation je nach Aufgabe prüfen. Automatisierte Tests und Quellprüfung belegen keine native visuelle Abnahme. Ergebnisse und ausdrückliche Zurückstellungen dokumentieren; abgenommene Arbeiten ohne konkreten Anlass nicht erneut öffnen. Diese Dokumentationsrevision ändert keine Software und benötigt keinen neuen Build.

**Professional Software. Unprofessional Developers.** Quality Assurance by IG Stein.
