# 0038 – Referenz-Frontends: vier Arten, am besten ganze Suiten

Status: akzeptiert (2026-11-05) · ersetzt **0022**

## Entscheidung (Nutzer)
Zu jedem Programm bis zu **vier** Referenz-Frontends — nicht um zu kopieren, sondern um zu zeigen,
wie vielfältig derselbe Kern sein kann:

1. **Sehr, sehr einfach** — zeigt, dass es nicht schwer sein muss (Beispiel Messenger: Mails anzeigen
   und wegwischen).
2. **Alles, was wir haben** — ein Mix aus allem, was wir bieten und finden.
3. **Was jeder kennt** — Stil eines verbreiteten Programms.
4. **Der größte Gegenspieler / Apple** — ein ganz anderer Ansatz.

- Wenn möglich **ganze Suiten** als Vorbild (Microsoft 365, Apple; sonst z. B. Decidim bei
  demokratischen Programmen): Themes/CSS für ein Programm bauen und prüfen, ob sie für die ganze
  Suite tragen.
- Vorbilder werden aus **Bildern** (Bildschirmfotos) nachgebaut, nicht aus Beschreibungen —
  Funktionen und Aufbau, nichts kopiert (ADR 0013). Bildschirmfotos werden **nicht veröffentlicht**.
- Mehrere Frontends auf demselben Vertrag zeigen sofort, wenn die Schnittstelle bricht (Grund aus 0022).

## Addendum 2026-11-30: several working frontends

Status: accepted as current state · the text above stays unchanged.

"Up to four" frontends is read as in ADR 0066: several **working** frontends that show different data of the same module are the real test; the number is not fixed.
