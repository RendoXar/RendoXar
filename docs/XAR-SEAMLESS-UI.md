# RENDOXAR // SEAMLESS UI

**Compact. Consistent. Focused.**

Status: approved design direction (Concept E), 2026-12-14. Applies to future Xar interface designs and redesigns. Existing releases are not automatically considered compliant. Native visual and functional acceptance is still required.

## 01 / Identity

Keep the established Xar identity: standalone, compact desktop utilities; custom borderless Windows chrome, shared X mark, graphite surfaces, restrained cyan (#1ecfee), recognizable product names, and the footer mark “/ by RendoXar”. Preserve the established visual language rather than inventing an individual design for every product.

The tools are designed for ordinary windowed use, not dependent on maximized or ultrawide displays. No shared launcher, engine, runtime dependency or mandatory suite is implied by this standard.

## 02 / Seamless surface

- Header, navigation, workspace, optional selection strip and footer form one coherent graphite surface, not a collection of framed panels.
- Avoid full-width rules and hard panel borders between these regions. Use alignment, spacing, typography and subtle tonal differences for structure. Only add a boundary when it has a clear functional purpose, for example an image viewport or input field.
- Header: product identity, restrained version information and standard window controls. Keep the existing custom Windows chrome.
- Navigation: narrow horizontal text menu, compact hit areas with comfortable interaction, muted inactive text and a small cyan active indicator. Avoid large filled navigation buttons.
- Workspace: give the selected task the available width and height. Do not retain permanent sidebars by habit. A task-specific list or split view is allowed when simultaneous information is genuinely necessary.
- Footer: integrated status, settings and the principal action where appropriate. A filled cyan primary action may stand out; secondary actions should not compete with it.
- Do not fill empty space just for decoration. Maintain readability, focus visibility, clear disabled states and adequate click targets.

## 03 / Menu organization

A menu has one recognizable purpose. A function has one canonical home; useful shortcuts must invoke the same state and action, not create a second configuration system.

Separate daily work, durable configuration, preview and execution. Show only information relevant to the selected task. Keep the current selection and work state when navigating. The shared philosophy does not prescribe identical menus for different products.

Design from the smallest supported window first. Then scale gracefully to larger windows. Keep essential navigation and actions accessible, prevent clipping and reserve scrolling for content that genuinely needs it. Program-owned settings and confirmation dialogs stay centered inside the main application, sized to fit it; native OS file pickers remain appropriate.

## 04 / ImageXar reference concept

Concept E is the visual reference, not a claim about a shipped implementation.

- Integrated header and footer with no hard separators.
- Horizontal text navigation: Bilder / Vorschau / Export / Profile / Ordner (Images / Preview / Export / Profiles / Folders).
- One flexible workspace for the selected menu.
- Optional persistent horizontal image strip for fast preview selection; avoid a permanent vertical image sidebar.
- Preview: original and output side by side, active output selection and useful image metrics.
- Export: current job only; profiles and destinations have their own menus.
- Profile editing and program settings: integrated centered dialogs.
- Convert is the principal action, with restrained cyan emphasis.
- Do not transfer ImageXar's exact menu structure to WallpaperXar or RenameXar without analyzing their tasks.

The interaction contract, state model, safety transitions and exact workflows must be reviewed separately before implementation. See [function logic workshop](XAR-FUNCTION-LOGIC.md).

## 05 / Design acceptance

Before changing application code, agree on the complete workflow and screen concept. Review the normal and minimum window sizes, German and English labels, empty and populated states, active and disabled actions, dialogs and navigation transitions. Verify the actual Windows build, not only a mockup. A beautiful screenshot does not establish usability.

Changes to existing software require separate approval. This document does not initiate a redesign or release.

---

# Deutsch

**Kompakt. Einheitlich. Auf das Wesentliche konzentriert.**

Status: freigegebene Designrichtung (Konzept E), 14.12.2026. Gilt für künftige Xar-Oberflächen und Überarbeitungen. Bestehende Versionen gelten dadurch nicht automatisch als konform; die praktische Abnahme unter Windows bleibt erforderlich.

## 01 / Identität

Eigenständige, kompakte Desktop-Werkzeuge mit eigenem rahmenlosem Windows-Fenster, gemeinsamem X-Zeichen, Graphit-Oberfläche, gezieltem Cyan (#1ecfee), erkennbaren Produktnamen und dem Footer-Kennzeichen „/ by RendoXar“. Die etablierte Designsprache bleibt erhalten. Ausrichtung auf normale Fenstergrößen statt Vollbild oder Ultrawide als Voraussetzung. Kein gemeinsamer Launcher, keine Engine und keine neue Laufzeitabhängigkeit.

## 02 / Zusammenhängende Oberfläche

- Header, Navigation, Arbeitsfläche, optionales Auswahlband und Footer bilden eine durchgehende Oberfläche, keine Ansammlung gerahmter Fenster.
- Keine harten, durchgehenden Trennlinien zwischen diesen Bereichen. Struktur entsteht durch Abstände, Ausrichtung, Typografie und dezente Tonwertunterschiede. Rahmen nur bei funktionalem Nutzen, etwa Bildvorschau oder Eingabefeld.
- Header: Produktidentität, dezente Version und Fenstersteuerung.
- Navigation: schmale horizontale Textmenüs mit kleinem Cyan-Indikator für die aktive Auswahl. Keine großen, aufdringlichen Navigationsbuttons.
- Arbeitsfläche: verfügbare Breite und Höhe für den aktuellen Aufgabenbereich. Permanente Seitenleisten nur, wenn gleichzeitige Informationen tatsächlich benötigt werden.
- Footer: integriert, mit Status, Einstellungen und Hauptaktion, wo sinnvoll. Nur die Hauptaktion erhält eine auffällige Cyanfläche; Nebenaktionen ordnen sich unter.
- Freiraum bewusst zulassen. Lesbarkeit, sichtbarer Tastaturfokus, verständliche deaktivierte Zustände und bedienbare Klickflächen erhalten.

## 03 / Organisation

Jedes Menü hat eine eindeutige Aufgabe. Jede Funktion hat einen festen Hauptplatz; sinnvolle Schnellzugriffe verwenden denselben Zustand und dieselbe Aktion. Tägliche Arbeit, dauerhafte Konfiguration, Vorschau und Ausführung trennen. Nur aktuell relevante Informationen zeigen. Auswahl und Arbeitszustand beim Menüwechsel erhalten.

Vom kleinsten unterstützten Fenster aus gestalten, anschließend sinnvoll skalieren. Wesentliche Navigation und Aktionen müssen erreichbar bleiben; nichts darf abgeschnitten sein. Nur tatsächlich umfangreiche Inhalte scrollen. Programmeigene Einstellungen und Sicherheitsabfragen erscheinen zentriert im Hauptfenster und passen sich ihm an. Native Dateiauswahldialoge bleiben sinnvoll.

## 04 / ImageXar als Referenzkonzept

Konzept E dient als visuelle Referenz, nicht als Beschreibung einer bereits veröffentlichten Version.

- Integrierter Header und Footer ohne harte Trennlinien.
- Horizontale Textnavigation: Bilder / Vorschau / Export / Profile / Ordner.
- Eine flexible Arbeitsfläche für den ausgewählten Bereich.
- Optional permanentes horizontales Bilderband für schnellen Vorschauwechsel; keine dauerhafte vertikale Bildleiste.
- Vorschau: Original und Ausgabe nebeneinander, aktive Ausgabeauswahl und relevante Bilddaten.
- Export: aktueller Auftrag; Profile und Speicherorte in eigenen Menüs.
- Profilbearbeitung und Programmeinstellungen als integrierte zentrierte Dialoge.
- Konvertieren als cyanbetonte Hauptaktion.
- Die konkrete Menüstruktur wird nicht blind auf WallpaperXar oder RenameXar übertragen.

Funktionsverhalten, Zustände, Sicherheitsübergänge und konkrete Arbeitsabläufe werden vor einer Implementierung separat abgestimmt. Siehe [Werkstatt für Funktionslogik](XAR-FUNCTION-LOGIC.md).

## 05 / Abnahme

Vor Programmänderungen den vollständigen Ablauf und das Oberflächenkonzept gemeinsam abstimmen. Normale und kleinste Fenstergröße, deutsche und englische Texte, leere und gefüllte Ansichten, aktive und deaktivierte Aktionen, Dialoge und Menüwechsel prüfen. Entscheidend ist die tatsächliche Bedienung unter Windows, nicht nur ein schöner Entwurf.

Änderungen an bestehenden Programmen benötigen eine eigene Freigabe. Dieses Dokument löst keinen Umbau und keinen Release aus.
