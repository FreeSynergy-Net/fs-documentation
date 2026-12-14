# 0002 – Sprache: Identifikatoren englisch, Prosa deutsch

Status: Teil „Prosa deutsch / Deutsch = Quelle“ **ersetzt durch 0011** (2026-11-05), Rest gilt
Status: docs/de removed on 14.12.2026 (PR #2); English is the only documentation language (see 0011); the parts on German prose and de -> en translation no longer apply.

## Kontext
Der Nutzer musste beim Bitten um Hilfe immer erst übersetzen. Das nervt und ist unnötig.

## Entscheidung
- Alles Technische (Dateinamen, Pfade, Ordner, Bezeichner, Code, Kommentare, Commits): **Englisch, immer.**
- Prosa in `docs/de/`, Beschlüsse, Prompts, Fragen: **Deutsch erlaubt.**
- Hilfe anfragen geht auf Deutsch – kein Zwang zur Vorab-Übersetzung.
- `en/`-Doku wird vom Übersetzer-Modell aus `de/` erzeugt, nicht von Hand.

## Folgen
Übersetzung ist Pipeline-Aufgabe (`todo/translator.md`), keine Handarbeit. Deutsch = Quelle
der Wahrheit. Bestehende Sprachregel (nie über Sprachbäume verlinken) bleibt.
