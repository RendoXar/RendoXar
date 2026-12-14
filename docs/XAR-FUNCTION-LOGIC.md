# Xar function logic / Funktionslogik

Status: working document, 2026-12-14. The organization of functionality is the next design task. The following questions and review criteria are proposals for joint refinement, not a finalized product specification or authorization to change code.

The approved visual direction is [RENDOXAR // SEAMLESS UI](XAR-SEAMLESS-UI.md).

## 01 / Method

Before implementing or redesigning a utility, map its actual daily workflow and the relationship between menus. For every function define:

| Item | Question |
| --- | --- |
| Purpose | Which real user task does it solve? |
| Home | Where is its canonical menu? |
| Input | What selection, data or configuration does it require? |
| State | What is shared across menus, session-only or persisted? |
| Effect | What does it change and what must remain unchanged? |
| Feedback | What does the user see on success, empty state or failure? |
| Safety | When is an action disabled, confirmed, cancelled or recoverable? |

Prefer a small number of clear tasks rather than a menu per technical setting. One shared state per concept; navigation must not silently change a job. Avoid duplicate independent controls, hidden state changes and accidental destructive actions.

## 02 / ImageXar workshop

Candidate flow: import → select images → configure export → inspect actual output → execute → inspect results. Profiles and folders are durable configuration, not mandatory stops in every job.

| Area | Questions to settle |
| --- | --- |
| Images | Import, reorder if necessary, remove from list versus delete on disk; interaction with persistent image strip. |
| Preview | Selected source and active output; independent crop per profile; stale and unavailable preview; quick navigation. |
| Export | Single versus multiple outputs; job-wide options; exact output count; effect of changing a profile. |
| Profiles | Creation, editing, saving, deletion; temporary output versus durable profile; preserve active selections. |
| Folders | Global versus profile destination; unavailable folders, collisions, archive destination. |
| Execution | Validation before starting, original relocation consent, cancellation, progress, partial failure, results and retry. |
| Settings | Language, updates, maintenance; preserve working state and existing updater safeguards. |

Review particularly: importing another image after configuring a job; switching from single to multiple and back; editing/deleting an active profile; a destination disappearing; cancellation halfway through; successful outputs with a failed second output; returning from settings. Existing original protection and updater standards remain constraints.

## 03 / Next tools

WallpaperXar and RenameXar require their own task maps and interaction contracts. Do not copy ImageXar's menus simply for consistency. Define shared behavior only where the underlying task is shared.

No new framework, central launcher, automation or architecture layer is required. Finalize the specific function logic together, then agree on the screen design, implement, test and accept the native result.

---

# Deutsch

Status: Arbeitsgrundlage, 14.12.2026. Die Organisation der Funktionen ist der nächste Schwerpunkt. Die folgenden Fragen und Prüfpunkte sind Vorschläge zur gemeinsamen Ausarbeitung, keine abgeschlossene Funktionsspezifikation und keine Freigabe für Programmänderungen.

Verbindliche Designrichtung: [RENDOXAR // SEAMLESS UI](XAR-SEAMLESS-UI.md).

## 01 / Vorgehen

Vor Entwicklung oder Umbau eines Werkzeugs den tatsächlichen Arbeitsablauf und das Zusammenspiel der Menüs definieren. Für jede Funktion klären:

| Punkt | Frage |
| --- | --- |
| Zweck | Welches konkrete Problem löst sie? |
| Hauptplatz | In welches Menü gehört sie? |
| Voraussetzung | Welche Auswahl, Daten und Einstellungen benötigt sie? |
| Zustand | Was gilt gemeinsam, nur in der Sitzung oder dauerhaft? |
| Wirkung | Was verändert sie, was muss unverändert bleiben? |
| Rückmeldung | Was sieht der Nutzer bei Erfolg, leerem Zustand oder Fehler? |
| Sicherheit | Wann ist eine Aktion gesperrt, bestätigt, abbrechbar oder wiederherstellbar? |

Wenige klare Aufgaben statt eines Menüs für jede technische Einstellung. Pro Konzept ein gemeinsamer Zustand. Navigation verändert nicht unbemerkt den Auftrag. Keine doppelten unabhängigen Bedienelemente, versteckten Zustandsänderungen oder versehentlich destruktiven Aktionen.

## 02 / ImageXar – nächste Konzeptarbeit

Vorgeschlagener Ablauf: Import → Bildauswahl → Exportauftrag → Ausgabevorschau → Ausführung → Ergebnis. Profile und Ordner sind dauerhafte Konfiguration, keine Pflichtstationen für jeden Auftrag.

| Bereich | Gemeinsam zu klären |
| --- | --- |
| Bilder | Import, ggf. Reihenfolge, aus Liste entfernen statt Datei löschen; Zusammenspiel mit Bilderband. |
| Vorschau | Ausgewähltes Bild und aktive Ausgabe; unabhängige Ausschnitte; veraltete oder fehlende Vorschau; Schnellwechsel. |
| Export | Einzel-/Mehrfachausgabe, auftragsweite Optionen, genaue Ausgabeanzahl, Auswirkungen von Profiländerungen. |
| Profile | Anlegen, bearbeiten, speichern, löschen; individuelle Ausgabe und dauerhaftes Profil; aktive Auswahl erhalten. |
| Ordner | Standard- und Profilziele, nicht erreichbare Ordner, Namenskonflikte, Originalarchiv. |
| Ausführung | Vorabprüfung, Bestätigung der Originalverschiebung, Abbruch, Fortschritt, Teilfehler, Ergebnisse und Wiederholung. |
| Einstellungen | Sprache, Updates, Wartung; Arbeitszustand und bestehende Update-Sicherheit erhalten. |

Besonders prüfen: weitere Bilder nach Auftragskonfiguration importieren; Einzel-/Mehrfachmodus hin und zurück; aktives Profil bearbeiten oder löschen; Zielordner fällt weg; Abbruch mitten im Auftrag; erste Ausgabe erfolgreich, zweite fehlerhaft; Rückkehr aus Einstellungen. Originalschutz und vorhandener Updater-Standard bleiben Randbedingungen.

## 03 / Weitere Werkzeuge

WallpaperXar und RenameXar erhalten jeweils eigene Ablaufmodelle und Funktionskonzepte. Nicht einfach ImageXar-Menüs kopieren. Gemeinsames Verhalten nur dort definieren, wo auch die Aufgabe gemeinsam ist.

Keine neue Engine, kein zentraler Launcher, keine automatische Routine und keine zusätzliche Architekturschicht nötig. Erst gemeinsam konkrete Funktionslogik abschließen, dann Oberfläche freigeben, umsetzen, testen und unter Windows abnehmen.
