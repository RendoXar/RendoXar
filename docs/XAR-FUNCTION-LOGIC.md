# Xar function logic / Funktionslogik

Status: consolidated method, approved and effective 2026-12-17. Replaces the old ImageXar workshop as the general working method, not the local product contracts. No implementation authorization. Visual direction: [XAR DESIGN MASTER / SEAMLESS UI](XAR-SEAMLESS-UI.md).

## 01 / Method

Before implementing or redesigning a utility, map its actual daily workflow and the relationship between menus. For every function define:

| Item | Question |
| --- | --- |
| Purpose | Which real user task does it solve? |
| Home | Where is its canonical view or control? |
| Input | What selection, data or configuration does it require? |
| State | What is shared across views, session-only or persisted? |
| Effect | What does it change and what must remain unchanged? |
| Feedback | What does the user see on success, empty state or failure? |
| Safety | When is an action disabled, confirmed, cancelled or recoverable? |
| Evidence | Which checks establish the intended behavior, and which remain open? |

Prefer a small number of clear tasks rather than one menu per technical setting. One shared state per concept; navigation must not silently change a job. Avoid duplicate independent controls, hidden state changes and accidental destructive actions. Separate temporary working copies from saved configuration. Preview and validation are not permission to write; capture the checked state, invalidate stale results on change and require explicit consent for destructive or consequential operations. Product contracts determine exact boundaries; do not apply file-rename semantics to every tool.

## 02 / Established product flows — examples, not common requirements

| Product | Established task and configuration pattern | Current reference |
| --- | --- | --- |
| ImageXar | Images (gallery and global folders) → Outputs → required manual Crop → Review → explicit Convert → Results; automatic outputs skip mandatory crop. Profiles are management, not a stage. | [Architecture](https://github.com/RendoXar/ImageXar/blob/3c71b21130e5daaa4cf29c4afa5c1e674dfdee65/docs/ARCHITECTURE.md) |
| WallpaperXar | Direct monitor workspace; independent monitor folders, intervals, manual/automatic mode and playback; optional tray/startup. No guided export or job sequence. | [Product entry](https://github.com/RendoXar/WallpaperXar/blob/98cf2dfe4e566bc3207a53f8a8b846e8e0ffad6c/AGENTS.md) |
| RenameXar | Import and select → compose ordered rules and preview from original names → check selected plan → explicit rename → history/checked recovery. View filters do not change underlying selection; unresolved recovery blocks new mutations. | [Contract](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/docs/PRODUCT-SPECIFICATION.md) · [implementation and acceptance](https://github.com/RendoXar/RenameXar/blob/6a11233d9b480ee853a72240e7d9e4c9d01b8a4b/docs/RENAMEXAR-0.1.0-ACCEPTANCE.md) |

Product-specific rules and remaining test limits stay in their own repositories. Current release availability is checked separately. Do not re-open old workshop questions or copy ImageXar's retired Locations view. Review meaningful transitions for the affected task: changing inputs after preview, switching selections, editing a stored profile, unavailable destination, cancellation, partial failure, returning from settings and recovery. These are examples, not a mandatory test matrix for every task.

## 03 / New tools and security-critical work

Define the actual user problem, workflow, state, persistent data, external boundaries and failure behavior before the screen concept or framework. A new product is planning-only until implementation evidence exists. PassXar is currently planning only; its threat model must define permitted handling of secrets, randomness, memory lifetime, clipboard/OS integration, persistence and failure modes before implementation. These are design questions, not implemented features or security guarantees. Do not promise control of all OS-managed traces. Safety and privacy outrank RAM or visual targets; do not omit required verification, memory handling or warnings to reach them. Document approved exceptions and residual risks in the product specification.

No new framework, central launcher, automation or architecture layer is required simply for consistency. Finalize the specific function logic together, agree on screen design, implement within approval, then test and accept the native result. [Development and acceptance](DEVELOPMENT.md) controls evidence and release gates.

---

# Deutsch

Status: konsolidierte Arbeitsmethode, freigegeben und wirksam seit 17.12.2026. Ersetzt die alte ImageXar-Konzeptwerkstatt als allgemeines Vorgehen, nicht die lokalen Produktverträge. Keine Programmfreigabe. Visuelle Grundlage: [XAR DESIGN MASTER / SEAMLESS UI](XAR-SEAMLESS-UI.md).

## 01 / Vorgehen

Vor Entwicklung oder Umbau eines Werkzeugs den tatsächlichen Arbeitsablauf und das Zusammenspiel der Menüs definieren. Für jede Funktion klären:

| Punkt | Frage |
| --- | --- |
| Zweck | Welches konkrete Problem löst sie? |
| Hauptplatz | In welche Ansicht oder welches Bedienelement gehört sie? |
| Voraussetzung | Welche Auswahl, Daten und Einstellungen benötigt sie? |
| Zustand | Was gilt gemeinsam, nur in der Sitzung oder dauerhaft? |
| Wirkung | Was verändert sie, was muss unverändert bleiben? |
| Rückmeldung | Was sieht der Nutzer bei Erfolg, leerem Zustand oder Fehler? |
| Sicherheit | Wann ist eine Aktion gesperrt, bestätigt, abbrechbar oder wiederherstellbar? |
| Nachweis | Welche Prüfungen belegen das gewünschte Verhalten, was bleibt offen? |

Wenige klare Aufgaben statt eines Menüs für jede technische Einstellung. Pro Konzept ein gemeinsamer Zustand. Navigation verändert nicht unbemerkt den Auftrag. Keine doppelten unabhängigen Bedienelemente, versteckten Zustandsänderungen oder versehentlich destruktiven Aktionen. Arbeitskopien von dauerhaft gespeicherten Einstellungen trennen. Vorschau und Prüfung sind keine Schreiberlaubnis; geprüften Zustand festhalten, veraltete Ergebnisse bei Änderung verwerfen und für destruktive oder folgenreiche Aktionen ausdrückliche Zustimmung verlangen. Konkrete Grenzen legt der Produktvertrag fest; RenameXar-Dateisemantik nicht auf jedes Werkzeug übertragen.

## 02 / Etablierte Produktabläufe – Beispiele, keine gemeinsamen Pflichtabläufe

Die verlinkten Referenzen in Abschnitt 02 der englischen Fassung gelten auch hier.

| Produkt | Etablierter Ablauf und Konfiguration |
| --- | --- |
| ImageXar | Bilder (Galerie und globale Ordner) → Ausgaben → notwendiger manueller Zuschnitt → Prüfung → ausdrückliches Konvertieren → Ergebnis; automatische Ausgaben überspringen Pflichtzuschnitt. Profile sind Verwaltung, keine Station. |
| WallpaperXar | Direkte Monitorarbeitsfläche mit unabhängigen Ordnern, Intervallen, manuellem/automatischem Modus und Wiedergabe; optional Tray/Autostart. Keine geführte Export- oder Auftragsfolge. |
| RenameXar | Import und Auswahl → geordnete Regeln und Vorschau aus Originalnamen → ausgewählten Auftrag prüfen → ausdrückliche Umbenennung → Verlauf/geprüfte Wiederherstellung. Ansichtsfilter ändern die Auswahl nicht; offene Wiederherstellung blockiert neue Änderungen. |

Produktspezifische Regeln und verbleibende Prüfgrenzen bleiben im jeweiligen Repository. Veröffentlichung separat prüfen. Alte Werkstattfragen nicht neu öffnen und die entfallene ImageXar-Ansicht Speicherorte nicht kopieren. Relevante Übergänge der betroffenen Aufgabe prüfen: geänderte Eingaben nach Vorschau, Auswahlwechsel, Bearbeiten eines gespeicherten Profils, nicht erreichbares Ziel, Abbruch, Teilfehler, Rückkehr aus Einstellungen und Wiederherstellung. Beispiele, keine verpflichtende vollständige Matrix für jeden Auftrag.

## 03 / Neue Werkzeuge und sicherheitskritische Aufgaben

Vor Oberflächenkonzept oder Framework das tatsächliche Problem, Ablauf, Zustand, dauerhafte Daten, externe Grenzen und Fehlerverhalten definieren. Ein neues Produkt bleibt Planung, bis Implementierungsnachweise vorliegen. PassXar befindet sich ausschließlich in Planung; sein Bedrohungsmodell muss den zulässigen Umgang mit Geheimnissen, Zufall, Lebensdauer im Speicher, Zwischenablage/OS-Integration, Persistenz und Fehlerfällen vor Implementierung festlegen. Das sind Planungsfragen, keine implementierten Funktionen oder Sicherheitsgarantien. Keine Kontrolle über alle betriebssystemeigenen Spuren versprechen. Sicherheit und Datenschutz haben Vorrang vor RAM- oder Optikzielen; notwendige Prüfungen, Speicherbehandlung oder Warnungen nicht dafür weglassen. Genehmigte Ausnahmen und Restrisiken in der Produktspezifikation dokumentieren.

Keine neue Engine, kein zentraler Launcher, keine automatische Routine und keine zusätzliche Architekturschicht allein zur Vereinheitlichung nötig. Erst konkrete Funktionslogik gemeinsam abschließen, Oberfläche freigeben, im genehmigten Umfang umsetzen, dann nativ prüfen und abnehmen. [Entwicklung und Abnahme](DEVELOPMENT.md) regelt Nachweise und Freigabe.
