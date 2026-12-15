# RENDOXAR // XAR DESIGN MASTER 1.0 — SEAMLESS UI

**Compact. Consistent. Focused.**

Status: approved by the project owner on 2026-12-15. Binding visual baseline for ImageXar, WallpaperXar and RenameXar design, planning, implementation and review. Supersedes the 2026-12-14 Concept E visual reference; its seamless-surface principles remain. Existing releases are not automatically compliant. This standard does not initiate implementation, redesign, release or deployment.

## 01 / Reference and scope

The reference is the released [ImageXar v0.7.0 — THE SEAMLESS UPDATE](https://github.com/RendoXar/ImageXar/releases/tag/v0.7.0), source commit `4bc45e9c6ed2b6dc38032852e92fc7c030bbed18`:
- [theme.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/theme.rs): colors, typography, widgets, logo and geometric symbols.
- [chrome.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/chrome.rs): branded borderless window header and controls.
- [app.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/app.rs): navigation, workspace, footer and interaction patterns.
- [main.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/main.rs): reference window sizes.

The release is a visual reference, not a shared codebase or mandatory product workflow. Keep standalone local desktop utilities; no shared launcher, engine, runtime dependency or forced GUI framework.

## 02 / Design tokens

| Role | Hex |
| --- | --- |
| Window | #11171C |
| Panel | #13181D |
| Field | #0A0F13 |
| Border | #313B43 |
| Text | #E5EAED |
| Title | #F5F8FA |
| Xar Cyan | #1ECFEE |
| Muted | #9AA8B2 |
| Success | #6BDD82 |
| Warning | #C5A36B |
| Error | #E17D7D |
| Faint background | #192026 |
| Selection background | #14343E |
| Inactive widget | #1D242A |
| Hovered widget | #233039 |
| Active widget | #193A44 |
| Open widget | #1E282F |
| Primary action text | #04161E |
| Primary action outline | #64EBFA |

Use subtle graphite tonal differences. Cyan denotes the active navigation/step, selection or focus and the primary action; semantic colors communicate actual status. Inactive widget borders use Border; hovered, active and open widget borders use Cyan in the reference. Do not rely on color alone for meaning. Secondary actions remain visually subordinate.

## 03 / Typography, geometry and branding

Reference sizes are logical egui units (not physical display pixels). Use the installed Windows Segoe UI regular/bold system fonts with a suitable fallback; do not redistribute system fonts.

| Element | Reference value |
| --- | --- |
| Body / button / small text | 14 / 13 / 11 |
| Heading / product name | 19 bold / 22 bold |
| Version / footer signature | 11 regular / 12 bold |
| Primary action text | 14 bold |
| Item spacing / button padding | 8 × 9 / 12 × 7 |
| Interaction height / indent / icon width | 32 / 16 / 16 |
| Widget corner radius | 6 |
| Primary button minimum | 136 × 32 |
| Header height / logo | 44 / 28 × 28 |
| Window controls | 32 × 25 |
| ImageXar start / minimum window | 1120 × 760 / 760 × 560 (product-specific examples) |

Use the reference X mark (two interlocking chevrons, silver and cyan; exact geometry and colors in theme.rs), white product prefix plus cyan “Xar”, muted version, custom borderless Windows chrome with minimize, maximize/restore, close, dragging and resizing. Footer signature: cyan slash and “by RendoXar”. Preserve the lightweight geometric icon style; do not add dependencies merely for decoration. Window dimensions and necessary layout adaptations remain product-specific.

## 04 / Seamless layout and interactions

- Header, compact horizontal navigation or step indicator, workspace, optional selection strip and footer form one coherent graphite surface, without hard full-width separators. Use spacing, alignment and tonal differences; functional borders are allowed for fields, preview areas and selectable content.
- Show the current task; avoid permanent sidebars unless simultaneous information is genuinely necessary. Do not fill empty space for decoration.
- Use restrained text navigation or guided steps according to the product. Active state is cyan; in a guided workflow completed steps can use green checks, pending/skipped steps muted. Avoid large filled navigation buttons.
- Integrate settings, status and the context-appropriate principal action in the footer where useful; use a filled cyan primary button. Provide clear disabled, hover, focus, progress, success, warning and error states.
- Separate current work, durable configuration, preview and execution. One canonical home/state per function; shortcuts use the same action and state. Preserve relevant work and selection across navigation.
- Design from the smallest supported window first, then scale gracefully. Keep essential actions visible; allow scrolling only where needed. Center program-owned settings and confirmation dialogs within the main window; native OS file pickers remain appropriate.
- Maintain readable contrast, clear labels, visible keyboard focus and usable hit areas, in both German and English. Preserve approved product safety and explicit consent requirements.

## 05 / Product-specific adaptation

One visual identity does not mean identical interfaces. Small function-driven changes to layout, spacing, dimensions, controls, navigation, workflow and task-specific visual elements are allowed where necessary, provided the common palette, branding, hierarchy and seamless character remain recognizable. Record meaningful deviations in the relevant product documentation; coordinate fundamental changes to the common design standard with project leadership before adoption.

ImageXar uses a guided sequence: Images → Outputs → required Crop → Review → explicit Convert → Results. Automatic outputs skip required crop; Profiles and Locations are separate management views. The principal action follows the current state; conversion is not a permanent global action. The old Concept E free-navigation example is superseded for ImageXar. Do not impose this sequence on WallpaperXar or RenameXar; use their approved product contracts and actual tasks.

## 06 / Application and acceptance

For UI tasks in all three product channels, read this standard alongside the central and product AGENTS.md. Apply it in the agreed scope; use the pinned reference for visual details not specified here. If a local product requirement and this shared standard conflict, resolve explicitly rather than silently overriding approved behavior. See [Function Logic](XAR-FUNCTION-LOGIC.md) for workflow design.

Before changing code, agree on the workflow and screen concept. Review normal/minimum window sizes and DPI, both languages, empty/populated states, active/disabled actions, focus, dialogs and navigation transitions. Verify the actual Windows build, not only mockups or automated tests. Existing software changes require separate authorization; no automatic redesign or release.

---

# Deutsch

**Kompakt. Einheitlich. Auf das Wesentliche konzentriert.**

Status: am 15.12.2026 durch den Projektinhaber freigegeben. Verbindliche visuelle Grundlage für Design, Planung, Umsetzung und Prüfung von ImageXar, WallpaperXar und RenameXar. Ersetzt die visuelle Referenz Konzept E vom 14.12.2026; deren SEAMLESS-Grundsätze bleiben bestehen. Bestehende Versionen gelten nicht automatisch als konform. Dieser Standard löst keine Implementierung, Überarbeitung, Veröffentlichung oder Bereitstellung aus.

## 01 / Referenz und Geltungsbereich

Referenz ist das veröffentlichte [ImageXar v0.7.0 — THE SEAMLESS UPDATE](https://github.com/RendoXar/ImageXar/releases/tag/v0.7.0), Quellcommit `4bc45e9c6ed2b6dc38032852e92fc7c030bbed18`:
- [theme.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/theme.rs): Farben, Typografie, Widgets, Logo und geometrische Symbole.
- [chrome.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/chrome.rs): eigener rahmenloser Header und Fenstersteuerung.
- [app.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/app.rs): Navigation, Arbeitsfläche, Footer und Bedienmuster.
- [main.rs](https://github.com/RendoXar/ImageXar/blob/4bc45e9c6ed2b6dc38032852e92fc7c030bbed18/src/main.rs): Referenz-Fenstergrößen.

Der Release ist visuelle Referenz, keine gemeinsame Codebasis und kein vorgeschriebener Arbeitsablauf. Eigenständige lokale Desktop-Werkzeuge bleiben erhalten; kein gemeinsamer Launcher, keine Engine, keine neue Laufzeitabhängigkeit und kein erzwungenes GUI-Framework.

## 02 / Designwerte

Die englische Farbtabelle in Abschnitt 02 ist für beide Sprachen verbindlich. Dezente Graphit-Tonwertunterschiede verwenden. Cyan kennzeichnet aktive Navigation/Arbeitsschritte, Auswahl oder Fokus und die Hauptaktion; Statusfarben zeigen tatsächliche Zustände. Inaktive Widget-Rahmen verwenden Border, Hover-, Aktiv- und geöffnete Zustände Cyan wie in der Referenz. Bedeutung nicht allein über Farbe vermitteln. Nebenaktionen optisch unterordnen.

## 03 / Typografie, Geometrie und Branding

Die Maßtabelle in Abschnitt 03 gilt für beide Sprachen; logische egui-Einheiten, keine physischen Bildschirm-Pixel. Installierte Windows-Systemschrift Segoe UI Regular/Bold mit geeignetem Fallback verwenden; Systemschriftdateien nicht weiterverteilen.

Gemeinsames X-Zeichen (zwei ineinandergreifende Winkel, Silber/Cyan; genaue Geometrie und Farben in theme.rs), weißer Produktpräfix und cyanfarbenes „Xar“, dezente Version. Eigene rahmenlose Windows-Fenstersteuerung mit Minimieren, Maximieren/Wiederherstellen, Schließen, Verschieben und Größenänderung. Footer-Kennzeichen: cyanfarbener Schrägstrich und „by RendoXar“. Leichten geometrischen Icon-Stil erhalten, keine zusätzlichen Abhängigkeiten allein zur Dekoration. Fensterabmessungen und notwendige Layoutanpassungen bleiben produktspezifisch.

## 04 / Zusammenhängende Oberfläche und Bedienung

- Header, kompakte horizontale Navigation oder Schrittanzeige, Arbeitsfläche, optionales Auswahlband und Footer bilden eine durchgehende Graphitfläche ohne harte durchgehende Trennlinien. Struktur durch Abstände, Ausrichtung und Tonwertunterschiede; funktionale Rahmen bei Eingabefeldern, Vorschau und auswählbaren Inhalten zulässig.
- Aktuelle Aufgabe in den Mittelpunkt stellen. Permanente Seitenleisten nur bei tatsächlich gleichzeitig benötigten Informationen. Freiraum nicht mit Dekoration füllen.
- Zurückhaltende Textnavigation oder geführte Schritte entsprechend dem Produkt. Aktiver Zustand Cyan; bei geführten Abläufen abgeschlossene Schritte mit grünen Häkchen, ausstehende/übersprungene Schritte dezent. Keine großen gefüllten Navigationsbuttons.
- Einstellungen, Status und kontextgerechte Hauptaktion sinnvoll im Footer integrieren; gefüllter Cyan-Hauptbutton. Verständliche deaktivierte Zustände, Hover, Fokus, Fortschritt, Erfolg, Warnung und Fehler.
- Aktuelle Arbeit, dauerhafte Konfiguration, Vorschau und Ausführung trennen. Ein Hauptplatz/Zustand je Funktion; Schnellzugriffe nutzen dieselbe Aktion und denselben Zustand. Relevanten Arbeitszustand und Auswahl beim Wechsel erhalten.
- Vom kleinsten unterstützten Fenster aus gestalten, anschließend sinnvoll skalieren. Wesentliche Aktionen erreichbar halten; Scrollen nur bei Bedarf. Programmeigene Einstellungen und Bestätigungsdialoge zentriert im Hauptfenster; native Dateiauswahl bleibt sinnvoll.
- Lesbare Kontraste, klare Beschriftungen, sichtbarer Tastaturfokus und bedienbare Klickflächen auf Deutsch und Englisch. Freigegebene Produktsicherheit und ausdrückliche Zustimmungen erhalten.

## 05 / Produktspezifische Anpassung

Einheitliche Designsprache statt identischer Oberflächen. Kleine funktionsbedingte Änderungen an Layout, Abständen, Maßen, Bedienelementen, Navigation, Arbeitsabläufen und aufgabenspezifischen visuellen Elementen sind zulässig, sofern gemeinsame Farbwelt, Branding, Hierarchie und SEAMLESS-Charakter erkennbar bleiben. Wesentliche Abweichungen in der jeweiligen Produktdokumentation festhalten; grundlegende Änderungen am gemeinsamen Standard vor Übernahme mit der Projektleitung abstimmen.

ImageXar verwendet einen geführten Ablauf: Bilder → Ausgaben → notwendiger Zuschnitt → Prüfung → ausdrückliches Konvertieren → Ergebnis. Automatische Ausgaben überspringen den erforderlichen Zuschnitt; Profile und Speicherorte sind separate Verwaltungsansichten. Die Hauptaktion folgt dem Arbeitszustand; Konvertieren ist keine permanente globale Aktion. Das alte Konzept-E-Beispiel freier Navigation ist für ImageXar überholt. Diesen Ablauf nicht auf WallpaperXar oder RenameXar übertragen; deren freigegebene Produktverträge und tatsächliche Aufgaben sind maßgeblich.

## 06 / Anwendung und Abnahme

Bei UI-Aufgaben in allen drei Produkt-Channels diesen Standard neben der zentralen und der produktspezifischen AGENTS.md lesen und im vereinbarten Umfang anwenden. Für nicht hier beschriebene visuelle Details die fixierte Referenz verwenden. Konflikte mit lokalen Produktanforderungen ausdrücklich klären, freigegebenes Verhalten nicht still überschreiben. Für Arbeitsabläufe gilt die [Werkstatt für Funktionslogik](XAR-FUNCTION-LOGIC.md).

Vor Codeänderungen Arbeitsablauf und Oberflächenkonzept abstimmen. Normale und kleinste Fenstergröße sowie DPI, beide Sprachen, leere/gefüllte Ansichten, aktive/deaktivierte Aktionen, Fokus, Dialoge und Navigationswechsel prüfen. Tatsächlichen Windows-Build abnehmen, nicht nur Entwürfe oder automatisierte Tests. Änderungen an bestehender Software benötigen gesonderte Freigabe; kein automatischer Umbau oder Release.

**Professional Software. Unprofessional Developers.** Quality Assurance by IG Stein.
