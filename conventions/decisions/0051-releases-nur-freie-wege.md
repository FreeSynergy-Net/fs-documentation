# 0051 – Releases: `fs-release`, nur kostenlose Wege, offene Signatur

Status: akzeptiert (2026-11-06) · öffentlich: `docs/en/programs/platform/releases.md` · Umsetzung: freesynergy-32

## Entscheidung (Nutzer)
1. **`fs-release`:** gemeinsames Repo mit wiederverwendbaren CI- und Release-Abläufen für alle Repos.
2. **Nur was kostenlos ist.** „Apple bekommt von mir kein Geld.“ Ein gespendetes Konto wäre annehmbar.
3. **OpenPGP/GPG zum Signieren:** Bei mehreren Möglichkeiten immer die offene Variante.
4. **Android über F-Droid.** Getestet wird mit dem, was schon da ist.

## Von freesynergy-32 gemeldet (Nutzerwortlaut hier nicht geprüft)
- Formate: Linux deb, rpm, tar.gz, AppImage, Flatpak, Arch; Windows msi, exe, zip unsigniert; macOS Universal-dmg unsigniert;
  iOS nur Build.
- Releases nur als **Entwürfe**; öffentlich nur, „wenn es etwas bringt“.
- Dazu SPDX-SBOM (ISO/IEC 5962:2021), SLSA-Herkunftsnachweis, SemVer, reproduzierbare Builds.
- SignPath (kostenlose Windows-Signatur für OSS): Ja am 2026-11-13; Entscheid am 2026-11-29: **der Nutzer stellt den Antrag.**
- Die erste Blinc-App auf Android und iOS testet zugleich Blincs Mobil-Schicht; Korrekturen gehen als PR an den Autor.

## Folgen
- Unsignierte Programme lösen unter macOS und Windows Warnungen aus. Die Installationsanleitung muss das ehrlich erklären.

## Nachtrag 2026-11-30 (Entwurf): Windows-MSI je Art

Status: **Entwurf** (2026-11-30, Workflow `doku-mitziehen`); mit KI-Mitarbeit geschrieben (Claude Haiku 5.5), Prüfung durch reviewer offen · **ergänzt** die Zeile „Windows msi, exe, zip unsigniert“ und die Folgen oben · Stand fs-release main `2d45919df80bd7091683737a7be83de589580902` · Belege: Probe-Lauf `windows-msi-probe` 46352221849 (grün am Kopf `f27b04a` des W3-Zweigs) und das W3-Review (JA nur für `f27b04a`). Dieser Nachtrag trifft selbst keinen neuen Entscheid. Beschlossen ist die Signatur über SignPath (Nr. 8); offen ist die Frage nach Adminrechten (Nr. 9).

1. **Installation je Rechner, ein MSI je Art.** Die MSI installieren je Rechner (`InstallScope=perMachine`, UAC einmal). Der Anker ist `C:\Program Files\FreeSynergy\`; er wird über den Known Folder Program Files bestimmt, nie über eine Umgebungsvariable.

   | Art | Ort | Dateiname der MSI |
   |---|---|---|
   | `app` | `FreeSynergy\<bin>.exe` (direkt im Anker, nicht `\<produkt>\bin`) | `<name>-<version>-windows-x86_64.msi` |
   | `module` | `FreeSynergy\modules\<name>\service.exe` samt `catalog\`, Texten, `metainfo.xml`, Lizenzen | `fs-module-<name>-<version>-windows-x86_64.msi` |
   | `data` | `FreeSynergy\programs\<name>\` (`scaffold.toml`, `forms\`, Lizenzen; keine `.desktop`) | `<name>-<version>-windows-x86_64.msi` |

2. **Eine WiX-Vorlage für app, module und data.** `fs-blueprint package msi` schreibt die `main.wxs` aus einer festen Vorlage und setzt nur Zielordner und Dateien je Art. Aufrufe: `fs-blueprint package msi app --name N --bin B[,B] --out DIR`, `... module FOLDER --name N --pkg-version V --binary FILE --out DIR`, `... data BAUPLAN --out DIR`. Gebaut wird `app` mit cargo-wix (WiX 3), `module` und `data` mit candle und light. Nur x86_64. Zu cli und daemon siehe Nr. 6.

3. **`UpgradeCode` fest je Art und Name.** UUID version 5 aus `https://freesynergy.net/msi-upgrade/<art>/<paket>`; die Version steht nicht im Schlüssel. Eine spätere Version desselben Pakets ersetzt die alte (`MajorUpgrade`), ein anderes Paket nie. Ein Test hält den Wert nur für `module` (`fs-module-planning`) fest; für `app` und `data` prüft er nur, dass die Werte verschieden sind.

4. **Rechte erben vom Ordner.** Kein `Permission`-Element. Die Dateien erben die Rechte von `Program Files`: `SYSTEM` und `Administrators` mit Vollzugriff, `BUILTIN\Users:(I)(RX)`. Das ist im Probe-Lauf 46352221849 für alle drei Arten per `icacls` belegt. Der Eigentümer SYSTEM steht in `docs/formats.md` (in WH0 gemessen); der Probe-Lauf gibt ihn nicht aus.

5. **Smoke-Install per PowerShell.** Die MSI wird mit `Start-Process msiexec … -Wait -PassThru` installiert, der ExitCode wird geprüft; nicht aus git-bash, dort hing `msiexec`. Für `module` und `data` prüft der Smoke-Test Datei am Anker, die fehlende Schreibberechtigung der Benutzer per `Get-Acl` und die Deinstallation. Für `app` prüft er Datei unter Program Files, `--version` und die Deinstallation; die Rechte werden bei `app` nicht geprüft. Ein `module` wird nicht gestartet, weil der Dienst den Host braucht.

6. **cli und daemon bleiben beim alten Weg.** Nur `app` nimmt die Vorlage. `cli` und `daemon` nutzen weiter `cargo wix init`. Sie landen in `\<Produkt>\bin` und bekommen bei jedem Lauf einen neuen `UpgradeCode`, solange das Repo keine eigene `wix/main.wxs` eincheckt. Ein Update per MSI ist für sie daher nicht gegeben. Eine eingecheckte `wix/main.wxs` hat Vorrang, auch bei `app`.

7. **Nicht belegt (ausdrücklich offen).**
   - Die Tabellen der MSI (`Directory`, `File`, `Component`, `Upgrade`) wurden nicht mit `msiinfo` gelesen. Belegt sind die generierte `.wxs`, der Vergleich der `UpgradeCode`-Werte im String-Pool und der echte Install.
   - Ein Upgrade von einer Version auf die nächste (`MajorUpgrade`) ist auf dem Runner nicht probiert.
   - UAC: Der Runner hat Adminrechte, die UAC-Abfrage ist dort nicht prüfbar. Ein Konto ohne Adminrechte ist aus demselben Grund nicht prüfbar.
   - SmartScreen: Die Warnung bei unsignierten Programmen lässt sich erst mit einer echten Signatur prüfen.
   - cli und daemon: Der Update-Weg fehlt (Nr. 6).
   - Ein echter Release-Lauf für `kind` `module` und `data` über `_release-windows.yml` steht aus. Die beiden Pin-Runden sind auf main gelaufen (`8329fd3`, `2d45919`); `_release-windows.yml` nutzt `package-windows@8329fd3`, wo `package_kinds.sh` enthalten ist. Den Beleg liefert der W4-Tag-Lauf.

8. **Signatur: beschlossen (SignPath).** Der Nutzer hat am 13.11.2026 ja gesagt. Am 29.11.2026 ist entschieden: Der Nutzer stellt den Antrag bei SignPath. Die Policy-Seiten (Code-signing-policy und PRIVACY.md) liegen auf fs-starter main `7ac2a28`. Bis die Signatur in der CI läuft, sind die MSI unsigniert; bis dahin zeigt Windows die SmartScreen-Warnung, und die Installationsanleitung muss das ehrlich erklären.

9. **Offen: Adminrechte der ersten Windows-Nutzer (Nutzerfrage 59).** Die MSI installiert je Rechner nach `C:\Program Files\FreeSynergy` und braucht dafür einmal die UAC-Bestätigung. Ohne Adminrechte bräuchte es eine Installation je Person; das wäre ein eigener Entscheid. Empfehlung (Frage 59): je Rechner.
