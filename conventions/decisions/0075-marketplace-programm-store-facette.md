# 0075 – fs-marketplace als Programm, der Store als Facette

Status: **akzeptiert** (Gründer, 2026-11-13); Code nach dem Meilenstein „Wir benutzen es selbst“; die laufenden Store-Releases bleiben unverändert · baut auf ADR 0020 (AS2-Aktivitäten), 0045 (Themen-Schnittstellen), 0068 (Fähigkeiten, Signatur-Stufen), 0071 (Versionen/Git), 0073 (Kollaboration), 0074 (Schichten) · Nachtrag 2026-11-16: Store ist keine Facette; fs-packages hat nur seine Frontends (Einfach, Admin), siehe ADR 0087 Nachtrag

Grundlage: das Brainstorming im Arbeitsordner der Strategie, nicht veröffentlicht (2026-11-13) und die Antworten des Gründers.

## Einordnung nach unseren Arten (Prüffrage: wessen Daten?)

| Teil | Art | Besitzt | Nutzt über Schnittstellen |
|---|---|---|---|
| **fs-marketplace** | Programm | Angebote, Gesuche, Kataloge (Läden), Zusagen, Übergaben, Moderations-Entscheidungen | Groups und People (Anbieter), Files (Dateien, Installieren, Herkunft), Messages (Rückfragen), Maps, Calendar |
| **Store** | Facette von fs-marketplace | nichts; zeigt einen Marktplatz als „Laden“ für Software, Themes, Icons, Frontends, Server | Files: Installieren |
| weitere Facetten | Facette | nichts | später, z. B. Verschenken/Tauschen, Mitfahrbörse, Räume, Nachbarschaftshilfe, Jobs |

Die gesamte Logik (Angebot, Gesuch, Moderation, Vertrauen, Bestand) liegt in **fs-marketplace**. Der Store hat nur die Facette.

## Entscheidung

### 1. Geld: anzeigen ja, abwickeln nie
Angebote dürfen einen Preis tragen. **FreeSynergy wickelt grundsätzlich nichts ab**, keine Zahlungen, keine Treuhand, keine Gebühren. Wie Menschen bezahlen, klären sie selbst. Unsere eigene Software bleibt immer frei.

### 2. Jeder Datensatz entscheidet selbst, wohin er geht
Ein Angebot wandert nur so weit, wie sein Anbieter es freigibt: lokal, privat geteilt oder öffentlich (Reichweiten-Achse). Föderation (ActivityPub) nur bei Freigabe.

### 3. Anbieter, Betreiber, Moderation
- **Anbieter** sind Gruppen (fs-groups) oder Personen (fs-people).
- Ein **Marktplatz (Laden) liegt in einem Git-Repository**. **Besitzer ist der Inhaber des Repositorys**, eine Gruppe oder eine Person. Der Besitzer muss sich ausweisen können und signiert (ADR 0068, Web of Trust). Jeder darf den Marktplatz lesen und spiegeln.
- Der Besitzer ernennt **Moderatoren**. Sie können Angebote **nicht ändern**, sondern nur Angebote, die gegen die Regeln des Marktplatzes verstoßen, **aus dem Marktplatz nehmen**, mit Grund. Jede Entscheidung ist eine AS2-Aktivität und sichtbar. Das Angebot selbst bleibt beim Anbieter, es ist seine Datenquelle.

### 4. Wo ein Marktplatz liegt
- Ein Marktplatz ist nie nur lokal. Er liegt auf einem eigenen Server (auch zu Hause) oder extern (z. B. Codeberg, GitHub, eigener Forgejo).
- **Git ist die Datenquelle für das, was sich selten ändert**: Angebote, Beschreibungen, Bilder, Bedingungen, Signaturen. Das ist mit fs-catalog schon heute so.
- **Was sich oft ändert, gehört nicht in Git**: Bestand, Verkaufs- und Downloadzahlen, Reservierungen, Kontingente. Dafür meldet ein Laden einen **Laden-Dienst** über die Schnittstelle von fs-marketplace (Thema `marketplace`, Teil `stock`/`stats`). Ohne Laden-Dienst zeigt der Store diese Werte ehrlich als „unbekannt“.
- **Externe Konten dürfen Datenquelle sein.** Liefert ein externer Dienst Zahlen, etwa die Downloadzahlen von GitHub-Releases, darf ein Adapter sie einlesen. Die Herkunft der Zahl wird angezeigt.
- **Grenzen ehrlich benennen:** Ein Downloadlimit, z. B. so viele pro Stunde, lässt sich nur durchsetzen, wenn die Dateien über einen Server des Betreibers ausgeliefert werden. Aus einem öffentlichen, spiegelbaren Git lässt sich nichts begrenzen.

### 5. Herkunft in Files
Jede Datei, die über einen Marktplatz kommt, bekommt in ihrer AS2-Aktivität (ADR 0020, Herkunft je Datei) den **Anbieter** (Gruppe oder Person) und den **Marktplatz** (Repository, Signatur) mit.

### 6. Standards
- **ValueFlows** (Angebot/Gesuch → Zusage → Übergabe, Bestand als Ressource) *[Lizenz und Stand vor Code prüfen]*;
- **schema.org** `Offer`, `Demand`, `Product`, `Service`, `SoftwareApplication`;
- **ActivityStreams 2.0** `Offer`, `Accept`, `Reject`, `Remove`, `Flag`;
- **AppStream** für Software-Angebote (fs-catalog Format 2).

## Folgen
- fs-catalog wird das Katalog-Format von fs-marketplace (Software zuerst).
- fs-store wird nach dem Meilenstein zur Store-Facette auf fs-marketplace. Die Frontends B (Craft) und C (kompakt) bleiben.
- Neues Repository `fs-marketplace` erst mit Beginn des Codes.

## Offen
- Schema des Themas `marketplace` (Angebot, Gesuch, Moderation, `stock`/`stats`).
- Wie ein Laden-Dienst sich ausweist und ob Zahlen signiert werden.

## Nachtrag (Nutzer, 2026-11-18): Signatur ohne Web of Trust
In Zeile 27 („signiert (ADR 0068, Web of Trust)“) meint die Signatur des Besitzers eine **technische Schlüsselbestätigung**, kein Web of Trust und keine Vertrauensstufe; **Web of Trust entfällt** (ADR 0102, Entscheid 46). Es bleiben die Bestätigung, dass der Schlüssel zum Besitzer gehört (a), Paket-Signaturstufen in `fs-packages` (b) und sachliche Vorgangsdaten ohne Personen-Zahl (c). Der Altext bleibt unverändert.

## Addendum 2026-11-30: the marketplace is a program over resources

Status: accepted (user decision of 2026-11-30, card 28 = yes) · the text above stays unchanged; this addendum corrects who owns the data and what is meant by "marketplace".

Pattern: Facade – the marketplace program shows data that other modules own.

- **Owner of offers.** The table above says that `fs-marketplace` "owns" offers, requests, catalogues, commitments and handovers. That no longer applies: **resources** owns offer (with price or condition), request, `Commitment` and `EconomicEvent` (ADR 0087, addendum of 2026-11-16 on resources after ValueFlows; ADR 0076, addendum 2026-11-30 (2)). Under ADR 0104 E8 a program without a module of its own is a frontend plus a data package.
- **What stays.** There is a **program** "marketplace" for people (search, offer, buy, lend, give away), a data package with frontends modelled on classified-ads and shop sites, over resources, groups, places, decisions and messages. Showing money but never handling it, "the offer stays with the provider", the shop service for stock and moderation that never changes content stay as written.
- **The directory over many servers is only technique.** It holds references plus a display copy with a time stamp. The display copy is a cache and never a source (ADR 0104 E1). A purchase is a reservation at the one source, the one place of the resource.
- **Instead of stars** the outcome of a case is shown together with its ticket (for example "48 cases, 2 open"). For a group or a shop this is allowed; for a private person only for those involved or with consent (ADR 0102, addendum 2026-11-30).
- **Git.** "The marketplace lies in a Git repository" holds at most for the software catalogue, never for classified ads (saving is the database, ADR 0042).
- **Ticket and admission (user decision, card 28).** A ticket is a **reservation in resources at a place in places**. Admission (check-in) keeps no data of its own; it is a program over those two modules.
