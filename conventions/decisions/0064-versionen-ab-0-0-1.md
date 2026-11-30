# 0064 – Versionsnummern beginnen bei 0.0.1

Status: akzeptiert (Nutzer, 2026-11-08: „Ja, zurücksetzen bitte.“) · ersetzt die bisherige Zählung (coding.md §8 bleibt: Abhängigkeiten über Git-Tags)

## Entscheidung (Nutzer, 2026-11-08: „0.9 glaubt uns niemand“)
1. Alle FreeSynergy-Repos zählen 0.0.N. Jeder Tag erhöht nur die letzte Stelle (v0.0.1, v0.0.2, …). Keine Minor- oder Major-Sprünge, solange die Regel unten nicht erfüllt ist.
2. **0.1.0** wird erst vergeben, wenn ein Programm für normale Menschen benutzbar ist **und** den Handtest des Nutzers (`todo/handtest.md`) besteht. Gilt je Programm; Kerne und Verträge folgen dem Programm, das sie braucht.
3. **1.0.0** wird erst vergeben, wenn die Schnittstelle (der Vertrag) von zwei voneinander unabhängigen Nutzern verwendet wird.
4. Vorabversionen (`-rc.N`) sind im Reset nicht vorgesehen; ein Entwurf trägt dieselbe Nummer wie der spätere Tag und wird erst mit dem Tag veröffentlicht.
5. Abhängigkeiten zeigen auf Tags, nicht auf Branches oder `rev` (Ausnahme nur mit Begründung in der `DESIGN.md`); je Crate gilt in einem Abhängigkeitsgraphen **eine** Version (keine Aliase auf zwei Versionen derselben Crate).

## Folgen
- Die bisherigen Tags und Releases (v0.1.x–v0.9.x, Entwürfe, Vorabversionen) werden gelöscht; der heutige Stand jedes Repos wird als v0.0.1 gesetzt, in Abhängigkeitsreihenfolge.
- rpm/deb: Version 0.0.1 ist kleiner als die bisherigen; wer alte Pakete installiert hat, entfernt sie einmal selbst (`dnf remove`), sonst gilt „Update“ nicht. Der Katalog (`fs-catalog`) führt nur noch 0.0.N.
- Signaturen: neue Tags werden neu signiert; alte signierte Dateien verlieren ihre Veröffentlichung.
- Offene Branches zeigen auf alte Tags; sie werden einmal mit einem Umstellungscommit auf v0.0.1 gezogen.

## Begründung
Eine hohe Nullversion (0.9) verspricht Reife, die nicht belegt ist. Der Nutzer will, dass Nummern etwas bedeuten: 0.0.N = Entwicklung, 0.1.0 = ein Mensch kann es benutzen, 1.0.0 = die Schnittstelle trägt zwei Nutzer.

## Verworfen
- Beibehalten der bisherigen Nummern: widerspricht der Aussage der Nummer.
- Eine gemeinsame Version für alle Repos: Repos reifen unterschiedlich schnell.

## Nachtrag 2026-11-23: Registry-Version aus dem Tag zählt als Tag (Nr. 5)

Status: **entschieden** (Entscheid Strategie 23.11., Nutzer wird informiert, Kurzvorlage vor K-5; Schnitt „ENTSCHEID-kaskade“, Empfehlung B2) · **ergänzt** Nr. 5 · Nr. 1 bis 4 gelten unverändert · Grund und Umfang: ADR 0093, Nachtrag 2026-11-23 · Bereichsregel: ADR 0045, Nachtrag 2026-11-23 Nr. 4 und 5
1. **Eine Version im Registry `freesynergy` zählt als Tag im Sinne von Nr. 5**, wenn sie ein Lauf der Release-CI zu genau diesem Tag veröffentlicht hat. Von Hand gibt es keinen Eintrag. Ein Kopf, ein Branch oder eine `rev` wird nie veröffentlicht.
2. **Crate-Version = Tag.** Die Version in `Cargo.toml` muss gleich dem Tag sein (Tag `v0.0.7` → Crate `0.0.7`). Ein Gate im Lauf der Release-CI zu diesem Tag prüft das vor dem Paketieren und ist bei Abweichung rot. Heute steht in fs-types noch `0.0.5` gegen Tag `v0.0.6`, und das ist ein Fehler.
3. Für Abhängigkeiten aus dem Registry ist statt eines exakten Tags ein **Bereich** `~0.0.N` erlaubt. Das gilt nur für die in ADR 0093 (Nachtrag 2026-11-23) genannten Crates. Für alles andere bleibt der Git-Tag.
4. **„Eine Version je Crate im Abhängigkeitsgraphen“ bleibt.** Liegen zwei 0.0.x-Versionen aus dem Registry im Lock, ist das ein Verstoß (ADR 0092, Nachtrag 2026-11-23).
5. Kein Sprung auf 0.1.x: Nr. 2 gilt auch für fs-types. Mit dem ersten 0.1.0 gilt das normale Caret (ADR 0045, Nachtrag Nr. 4).
- Die Kopfzeile („coding.md §8 bleibt: Abhängigkeiten über Git-Tags“) gilt mit dieser Ausnahme, siehe `conventions/coding.md` §8, Nachtrag 2026-11-23.

## Addendum 2026-11-30: number scheme 0.N.x for libraries (versions instead of rev pins)

Status: decided (technical decision 8e of 2026-11-30; the scheme was decided on 2026-11-24 (9f/user) for libraries pinned by many; its extension to ALL library crates is decision 8e of 2026-11-30; it is written down here for the first time) · the text above stays unchanged · reason: ADR 0093, addendum 2026-11-30 (2).

Pattern: Published Language (Versioned Interface) – the number tells consumers whether an update is compatible.

1. **Libraries count 0.N.x**: appending (new function, field, variant behind `#[non_exhaustive]`) raises `x`, a break raises `N`. This holds for all library crates, **including library crates inside module repos**. It **replaces** for libraries: Nr. 1 ("all repos count 0.0.N"), the range `~0.0.N` of the addendum 2026-11-23 (and ADR 0093 addendum 2026-11-23, item 2), and **Nr. 5 of the addendum 2026-11-23** ("no jump to 0.1.x, also for fs-types"), **Nr. 3 of that addendum** (range `~0.0.N` only for the crates named in ADR 0093, "everything else stays the git tag"), the sentence in Nr. 2 "cores and contracts follow the program that needs them" (a library now has its own number), and the header line "coding.md §8 stays: dependencies over git tags" with its note at the end of that addendum ("applies with this exception"): all four are superseded for libraries, because the registry now serves all our libraries (ADR 0093, addendum 2026-11-30 (2)). Reason: under 0.0.x every version is its own compatibility bucket and `~0.0.N` does not protect; under 0.N.x all `x` of one `N` are one bucket, Cargo keeps one version of them in the graph, and "whoever does not need the new thing changes nothing" holds without hand-kept pins.
2. **Consumers use the caret** (`version = "0.1"`, ADR 0093 addendum 2026-11-30 (2) item 2).
3. **Version = tag stays** (addendum 2026-11-23, Nr. 2): the version in `Cargo.toml` equals the tag, a gate in the release CI checks it.
4. **What 0.1.0 means here.** For library crates, **including library crates inside module repos (decided, 8e)**, the number says "interface"; it is not the signal "usable by people" of Nr. 2 above. That signal is carried by the programs (starter, calendar) and by the note "work in progress". Nr. 2 and Nr. 3 stay as they are for programs. **Open (proposed):** the number of the module or package itself (for example the RPM of planning, person, event); question 1 of the internal basis paper "versions instead of pins", recommendation YES.
5. **Before the first 0.1.0 of a crate**, `#[non_exhaustive]` is bundled onto all growing enums and structs of that crate (setting it later is itself a break). Risk R2 of the basis paper: a Rust break without a wire break (generated `Which` enums, new required fields) is caught only by the semver gate, so the gate runs on every registry crate from its first version.
6. Programs and other end products keep their own numbering; this addendum does not change it.
