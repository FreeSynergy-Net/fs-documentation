# 0065 – Ein Standard für jedes Fenster: Menü, Version, Hilfe, Meldungen

Status: akzeptiert im Grundsatz (Nutzer, 2026-11-08: „Bevor wir uns hier kaputt programmieren, sollten wir einen Standard machen.“), Einzelheiten Vorschlag der Strategie bis zur Bestätigung · ergänzt ADR 0021 (Motor und Frontend), 0061 (Admin-Frontend), 0063 (ein Befehl)

## Entscheidung
Jedes Fenster jedes Programms (und jeder Facette) erfüllt dieselbe **Mindest-Hülle**. Sie ist ein Vertrag (Trait in `fs-components`), kein Aussehen: Wie ein Frontend sie darstellt, entscheidet das Frontend; **dass** es sie gibt, ist Pflicht. Ein Frontend darf mehr anbieten, nie weniger.

## Pflichtteile (Vorschlag)
1. **Standard-Menü** mit festen Einträgen und festen Tastenkürzeln:
   - *Programm*: Einstellungen (öffnet das Admin-Frontend, ADR 0061), Beenden (Strg+Q).
   - *Ansicht*: die Ansichten des Programms; Vollbild.
   - *Hilfe*: Hilfe (F1), Über.
2. **Über**: Name (`FreeSynergy.<Name>`), **Version** (v0.0.N), Herkunft (Quelle/Katalog aus dem Store), Lizenz, Link zum Repository. Die Version ist immer mit einem Klick zu sehen.
3. **Hilfe**: Ist das Wiki installiert, zeigt die Hilfe die passende Seite aus dem Wiki (über den Vertrag `texts`); sonst die Seite auf der Doku-Seite bzw. GitHub. Später: Hilfe von beliebigen Quellen. Jede Ansicht hat eine Hilfe-Adresse.
4. **Meldungen** (Ergebnis einer Aktion, Fehler): gehören zu ihrem Anlass. Erfolg verschwindet von selbst nach kurzer Zeit oder beim Wechsel der Ansicht; ein Fehler bleibt, bis man ihn schließt oder behebt. Nie eine veraltete Meldung in einer anderen Ansicht. Muster: Observer mit Lebensdauer je Meldung.
5. **Fehler sind immer sichtbar**, nie still (vgl. Store-Handtest).
5a. **Menüs verhalten sich überall gleich** (Nutzer, 2026-11-08: „eine eindeutige Sache“): Klick auf einen Menütitel öffnet, ein zweiter Klick auf denselben Titel schließt; Klick außerhalb oder Esc schließt; ist ein Menü offen, wechselt Hover über einen anderen Titel direkt dorthin; Pfeiltasten bewegen, Enter wählt; ein gewählter Eintrag schließt das Menü. Menüs öffnen ohne spürbare Verzögerung. Gleiches gilt für das Dreipunkt-Menü (⋮) auf Karten.
6. **Tastatur**: Tab-Folge in Lesereihenfolge, sichtbarer Fokus, Esc schließt Dialoge.
7. **Nach einem Update eines laufenden Programms**: Das Programm erkennt, dass seine Datei ersetzt wurde, und startet sich neu (Zustand vorher sichern) oder bietet „Jetzt neu starten“ an. Es benutzt nie den Pfad der gelöschten alten Datei. *Präzisiert durch ADR 0069 (Sitzungsdatei, `suspend_and_exit()`, Ablauf).*

## Folgen
- `fs-components`: Trait `Shell` (Name vorläufig) mit diesen Teilen und einer Standard-Umsetzung; jede App nutzt sie.
- Store, Tasks, People werden zuerst umgestellt.

## Nachtrag 2026-11-17 (Einstellungen): Menü Programm › Einstellungen

Status: **Entwurf** (ADR 0100 angenommen; Nutzer, Gespräch 4 Z. 16: „Settings sollte es überall geben … es muss aber irgendwo integriert werden.“) · **ändert** Z. 10 („Einstellungen (öffnet das Admin-Frontend, ADR 0061)“)

**Entscheidung**
1. *Programm › Einstellungen* öffnet die Einstellungen **dieses Programms** (Komponenten aus fs-components, Daten aus `fs-settings`), mit den Knöpfen „für dieses Programm“ und „für alle“ und dem Schloss; von dort führt ein Weg ins Programm **fs-settings** für alle Einstellungen.
2. Das Admin-Frontend (ADR 0061) bleibt für Admin-Aufgaben; Einstellungen sind keine Admin-Aufgabe mehr.

## Addendum 2026-11-30: the shell delivers data

Status: accepted as current state · the text above stays unchanged.

The standard window shell as a trait in `fs-components` is read as: the scaffold delivers the data (menu, bars, tabs, status, dialogs) and forms fills it; nothing that draws stays in the host.

## Addendum 2026-12-08: display name

Addendum 08.12.2026 (user, question 23): in lists and in program windows (including catalog and installer) the display name is the plain name (`Packages`, `Tasks`); desktop menu entries and the About box stay as written above. `FreeSynergy.<Name>` stays the identifier.
