# Feature-Abgleich: PROGRAMM vault (Modul fs-vault)

Stand 2026-12-01, Auftrag feature-liste (Haiku, Schritt liste); Stichprobe Opus 2026-12-01 (12 Punkte gegen Quellen und Code, Fehler hier behoben). Feature-Freeze: offen (Nutzer). Nur Deutsch: todo/ wird nicht übersetzt (ADR 0011).
Vorbilder: KeePassXC, Bitwarden, pass, Passbolt (nicht belegt), 1Password (nur Vergleich, nicht geprüft).
Zustand bei uns: Repo `FreeSynergy-Net/fs-module-vault` (main 5955b41a; Crates fs-vault, fs-vault-keyring, fs-vault-service); Dienst `fs-vault-service` ist noch Platzhalter (beendet sich mit Code 2, dient nichts). Kurzfassung mit Quellen liegt nur intern (Arbeitsnotizen, nicht öffentlich).
Legende: `[x]` im Code gelesen und vorhanden · `[ ]` fehlt oder nur geplant · Stufe: `heute` | `als Nächstes` | `später`.
Format je Zeile: Funktion — Vorbilder — Stand bei uns — Stufe — Standard (belegt oder `kein Standard, offen`).

## Kern: Tresor und Schlüssel

- [x] Tresor anlegen und öffnen, Fehler als eigene Codes — KeePassXC, Bitwarden — `VaultCore`/`open_or_init` — heute — kein Standard, offen (eigenes Format: fs-objects v5, AES-256-GCM, im Code belegt)
- [x] Schlüssel im System-Schlüsselbund (Linux Secret Service, Windows Credential Manager; macOS nicht) — Bitwarden — `OsKeyring` über `keyring-core` — heute — freedesktop Secret Service (Interfaces Service, Collection, Item, Session, Prompt belegt; Status: Entwurf „Secret Service API Draft 0.2“, kein fertiger Standard)
- [x] Startsperre gegen zweiten Start auf derselben Datei — — `start_lock` — heute — kein Standard, offen
- [x] Eintrag anlegen mit getipptem Wert — alle — `input` — heute — —
- [x] Zufallswert erzeugen (32 Bytes, OS-Zufall) — alle — `generate` — heute — —
- [x] Wert nur an erlaubte Programme herausgeben (Regel je Programm und Person) — KeePassXC (Browser-Freigabe) — `lease`, `material`, Policy — heute — kein Standard, offen
- [x] Liste und Metadaten lesen — alle — `list`, `meta` — heute — —
- [x] Eintrag deaktivieren und aktivieren — Bitwarden — `disable`, `enable` — heute — —
- [x] Wert erneuern: rotieren, bestätigen, abbrechen — 1Password — `rotate`, `submit`, `confirm`, `cancel_rotate` — heute — —
- [x] Eintrag vergessen: Wert und schwebender Wert werden gelöscht, nur die Metadaten bleiben als Tombstone — — `forget` (`wipe`) — heute — —
- [x] Audit-Protokoll vor jeder Aktion, fail-closed — — `AuditLog` — heute — kein Standard, offen
- [x] Schnellsperre (`lock`) — KeePassXC, Bitwarden — `lock` (danach wird jeder Aufruf abgelehnt); das Beenden des Prozesses durch den Dienst fehlt, Dienst ist Platzhalter — heute (Kern), Dienst fehlt — —
- [ ] Entsperrung mit Master-Passwort — KeePassXC, Bitwarden — nicht geplant, Designunterschied (Schlüsselbund) — später — offen, Nutzerentscheid nötig; falls ja: Argon2id nach RFC 9106 (belegt: Informational, Argon2id Pflicht-Variante, erste Empfehlung t=1, 2 GiB)

## Eintrag und Bedienung

- [ ] Passwort-Generator mit Zeichen- und Längenoptionen — KeePassXC, Bitwarden, pass — fehlt (nur 32 Zufallsbytes) — als Nächstes — kein Standard, offen; pass nutzt `/dev/urandom` (belegt)
- [ ] Felder je Eintrag (Benutzername, Adresse, Notiz) — KeePassXC, Bitwarden — fehlt (ein Wert plus `kind`/`label`) — als Nächstes — —
- [ ] Suche über Einträge — alle — fehlt — als Nächstes — —
- [ ] Ordner, Gruppen, Tags — KeePassXC (Gruppen, Tags belegt), Bitwarden (Ordner belegt) — fehlt (`kind`, `label` nur) — als Nächstes — —
- [ ] Automatisches Sperren nach Leerlauf (Timeout, Aktion Sperren oder Abmelden) — Bitwarden — fehlt — als Nächstes — kein Standard, offen (Bitwarden-Hilfe belegt: Aktionen Lock und Log out, Zeitoptionen je App)
- [ ] Zwischenablage mit automatischem Leeren — pass (`pass -c`, 45 s, belegt im Skript `CLIP_TIME`), KeePassXC (nicht belegt) — fehlt — als Nächstes — kein Standard, offen
- [ ] Verschlüsselte Sicherung — pass (gpg), KeePassXC — fehlt; Plan sieht age vor — als Nächstes — age v1 (belegt: X25519, scrypt, ChaCha20-Poly1305, HKDF-SHA-256)

## Zusatz-Module (nachladbar)

- [ ] TOTP-Codes — Bitwarden (nur Premium oder bezahlte Organisation, belegt), KeePassXC (belegt), 1Password (nicht geprüft) — fehlt, Zusatz-Modul — später — RFC 6238 (belegt: Informational, nicht Standards Track; HMAC-SHA-1 Standard, SHA-256/512 erlaubt; 30 s Schritt)
- [ ] Passkeys (WebAuthn/FIDO2) — Bitwarden, 1Password, KeePassXC — fehlt, Zusatz-Modul — später — WebAuthn L3 (laut Recherche, nicht selbst gelesen); CTAP 2.1 (belegt: Proposed Standard vom 15.06.2021, hmac-secret in Abschnitt 12.5; Text des Abschnitts nicht gelesen). KeePassXC Passkeys belegt
- [ ] KDBX-Import (lesen) — KeePassXC — fehlt, Format-Modul — später — KDBX 4.1 (belegt nur die Änderungen gegenüber 4.0: Tags an Gruppen, Qualitätsschätzung abschaltbar, vorherige Elterngruppe, Namen/Zeitstempel für eigene Icons und Custom Data; Format-Spezifikation nicht gelesen)
- [ ] KDBX-Export — KeePassXC — fehlt, Format-Modul — später — offen: Lizenz und Schreibrecht nicht geprüft
- [ ] Bitwarden-Export importieren (auch 1Password 1PUX/OPVault) — Bitwarden (Quelle), KeePassXC (importiert Bitwarden, 1Password, Proton Pass; belegt) — fehlt, Format-Modul — später — kein Standard, offen
- [ ] Browser-Autofill — Bitwarden, KeePassXC — fehlt, eigene Anbindung — später — kein Standard, offen
- [ ] Passwort-Stärke und Leak-Prüfung — Bitwarden (Berichte Exposed/Reused/Weak Passwords, belegt), 1Password (nicht geprüft) — fehlt, Zusatz-Modul — später — kein Standard, offen; Bitwarden belegt: Exposed Passwords fragt nur die ersten fünf Zeichen des Hashes ab (k-Anonymität), Data Breach über HIBP, Stärke mit zxcvbn

## Teilen, Verlauf, mehrere Tresore

- [ ] Teilen mit Personen oder Gruppen — Bitwarden (Organisationen), Passbolt — fehlt, Gruppen-Modell vorhanden — später — Passbolt-Funktionen nicht belegt
- [ ] Git-Versionierung und Sync — pass — fehlt — später — —
- [ ] Mehrere Tresore — KeePassXC (mehrere Datenbanken in Tabs, belegt), Bitwarden (nicht geprüft) — fehlt — später — —
- [ ] SSH-Agent, Secret-Service-Anbieter für andere Programme — KeePassXC (SSH Agent Integration und Secret-Service-Anbieter über DBus belegt; nur ein Anbieter gleichzeitig) — fehlt, Dienst fehlt — später — Secret Service (Entwurf 0.2, Schnittstelle belegt)

## Menübaum je Vorbild

Nicht erstellt: das interne Dossier zu vault hat die Abschnitte `Menübaum (vollständig)`, `Kontextmenüs`, `Werkzeugleiste`, `Tastenkürzel` nicht. Menü-Struktur KeePassXC nur als Überschriften belegt. Die Lücke ist offen (Dossier-Nachzug).

## Brücke zu Standards

| Standard | Vertrag bei uns | Was fehlt |
|---|---|---|
| freedesktop Secret Service (Entwurf 0.2) | `OsKeyring` (Adapter über `keyring-core`) | Anbieter-Rolle für andere Programme |
| age v1 | noch nicht im Code | Sicherungs-Format |
| RFC 6238 TOTP | nicht im Code | Zusatz-Modul |
| CTAP 2.1 / WebAuthn | nicht im Code | Zusatz-Modul, hmac-secret-Text ungelesen |
| KDBX 4.1 | nicht im Code | Format-Modul, Spezifikation ungelesen |
