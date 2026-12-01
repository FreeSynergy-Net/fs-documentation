# Feature-Abgleich: PROGRAMM vault (Modul fs-vault)

Stand 2026-12-01, Auftrag feature-liste (Haiku, Schritt liste). Feature-Freeze: offen (Nutzer). Nur Deutsch: todo/ wird nicht übersetzt (ADR 0011).
Vorbilder: KeePassXC, Bitwarden, pass, Passbolt (nicht belegt), 1Password (nur Vergleich, nicht geprüft).
Zustand bei uns: Modul `fs-vault` (Repo-Stand main 5955b41a, Crates fs-vault, fs-vault-keyring, fs-vault-service); Dienst noch nicht gebaut. Kurzfassung mit Quellen: `.scratch/sonnet/c2/VAULT-vorbilder.md`.
Legende: `[x]` im Code gelesen und vorhanden · `[ ]` fehlt oder nur geplant · Stufe: `heute` | `als Nächstes` | `später`.
Format je Zeile: Funktion — Vorbilder — Stand bei uns — Stufe — Standard (belegt oder `kein Standard, offen`).

## Kern: Tresor und Schlüssel

- [x] Tresor anlegen und öffnen, Fehler als eigene Codes — KeePassXC, Bitwarden — `VaultCore`/`open_or_init` — heute — fs-objects v5 (Quelle nicht selbst gelesen)
- [x] Schlüssel im System-Schlüsselbund (Linux Secret Service, Windows Credential Manager; macOS nicht) — Bitwarden — `OsKeyring` — heute — freedesktop Secret Service (Interfaces belegt)
- [x] Startsperre gegen zweiten Start auf derselben Datei — — `start_lock` — heute — kein Standard, offen
- [x] Eintrag anlegen mit getipptem Wert — alle — `input` — heute — —
- [x] Zufallswert erzeugen (32 Bytes, OS-Zufall) — alle — `generate` — heute — —
- [x] Wert nur an erlaubte Programme herausgeben (Regel je Programm und Person) — KeePassXC (Browser-Freigabe) — `lease`, `material`, Policy — heute — kein Standard, offen
- [x] Liste und Metadaten lesen — alle — `list`, `meta` — heute — —
- [x] Eintrag deaktivieren und aktivieren — Bitwarden — `disable`, `enable` — heute — —
- [x] Wert erneuern: rotieren, bestätigen, abbrechen — 1Password — `rotate`, `submit`, `confirm`, `cancel_rotate` — heute — —
- [x] Eintrag vergessen (logisch, Tombstone) — — `forget` — heute — —
- [x] Audit-Protokoll vor jeder Aktion, fail-closed — — `AuditLog` — heute — kein Standard, offen
- [x] Schnellsperre (`lock`) — KeePassXC, Bitwarden — `lock`; Dienst beendet Prozess noch nicht — heute (Kern), Dienst fehlt — —
- [ ] Entsperrung mit Master-Passwort — KeePassXC, Bitwarden — nicht geplant, Designunterschied (Schlüsselbund) — später — offen, Nutzerentscheid nötig

## Eintrag und Bedienung

- [ ] Passwort-Generator mit Zeichen- und Längenoptionen — KeePassXC, Bitwarden, pass — fehlt (nur 32 Zufallsbytes) — als Nächstes — kein Standard, offen; pass nutzt `/dev/urandom` (belegt)
- [ ] Felder je Eintrag (Benutzername, Adresse, Notiz) — KeePassXC, Bitwarden — fehlt (ein Wert plus `kind`/`label`) — als Nächstes — —
- [ ] Suche über Einträge — alle — fehlt — als Nächstes — —
- [ ] Ordner, Gruppen, Tags — KeePassXC (Gruppen), Bitwarden (Ordner) — fehlt (`kind`, `label` nur) — als Nächstes — —
- [ ] Automatisches Sperren nach Leerlauf (Timeout, Aktion Sperren oder Abmelden) — Bitwarden — fehlt — als Nächstes — Bitwarden-Hilfe belegt (Optionen), kein Standard
- [ ] Zwischenablage mit automatischem Leeren — pass (`pass -c`, 45 s), KeePassXC — fehlt — als Nächstes — —
- [ ] Verschlüsselte Sicherung — pass (gpg), KeePassXC — fehlt; Plan sieht age vor — als Nächstes — age v1 (belegt: X25519, scrypt, ChaCha20-Poly1305, HKDF-SHA-256)

## Zusatz-Module (nachladbar)

- [ ] TOTP-Codes — Bitwarden, 1Password, KeePassXC — fehlt, Zusatz-Modul — später — RFC 6238 (belegt: Informational, HMAC-SHA-1, 30 s)
- [ ] Passkeys (WebAuthn/FIDO2) — Bitwarden, 1Password, KeePassXC — fehlt, Zusatz-Modul — später — WebAuthn L3 (laut Recherche, nicht selbst gelesen); CTAP 2.1 (Status belegt, hmac-secret-Text nicht gelesen)
- [ ] KDBX-Import (lesen) — KeePassXC — fehlt, Format-Modul — später — KDBX 4.1 (Änderungen belegt, Format-Spezifikation nicht gelesen)
- [ ] KDBX-Export — KeePassXC — fehlt, Format-Modul — später — offen: Lizenz und Schreibrecht nicht geprüft
- [ ] Bitwarden-Export importieren — Bitwarden — fehlt, Format-Modul — später — kein Standard, offen
- [ ] Browser-Autofill — Bitwarden, KeePassXC — fehlt, eigene Anbindung — später — kein Standard, offen
- [ ] Passwort-Stärke und Leak-Prüfung — Bitwarden, 1Password — fehlt, Zusatz-Modul — später — kein Standard belegt (k-Anonymität nicht geprüft)

## Teilen, Verlauf, mehrere Tresore

- [ ] Teilen mit Personen oder Gruppen — Bitwarden (Organisationen), Passbolt — fehlt, Gruppen-Modell vorhanden — später — Passbolt-Funktionen nicht belegt
- [ ] Git-Versionierung und Sync — pass — fehlt — später — —
- [ ] Mehrere Tresore — KeePassXC, Bitwarden — fehlt — später — —
- [ ] SSH-Agent, Secret-Service-Anbieter für andere Programme — KeePassXC — fehlt, Dienst fehlt — später — Secret Service (Schnittstelle belegt, Anbieter-Rolle nicht geprüft)

## Menübaum je Vorbild

Nicht erstellt: das Dossier (`.scratch/strang-d/dossier-fs-vault.md`) hat die Abschnitte `Menübaum (vollständig)`, `Kontextmenüs`, `Werkzeugleiste`, `Tastenkürzel` nicht. Menü-Struktur KeePassXC nur als Überschriften belegt. Die Lücke ist offen (Dossier-Nachzug).

## Brücke zu Standards

| Standard | Vertrag bei uns | Was fehlt |
|---|---|---|
| freedesktop Secret Service | `OsKeyring` (Adapter) | Anbieter-Rolle für andere Programme |
| age v1 | noch nicht im Code | Sicherungs-Format |
| RFC 6238 TOTP | nicht im Code | Zusatz-Modul |
| CTAP 2.1 / WebAuthn | nicht im Code | Zusatz-Modul, hmac-secret-Text ungelesen |
| KDBX 4.1 | nicht im Code | Format-Modul, Spezifikation ungelesen |
