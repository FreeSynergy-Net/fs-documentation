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
- SignPath (kostenlose Windows-Signatur für OSS): **Nutzer am 2026-11-13 erneut fragen.**
- Die erste Blinc-App auf Android und iOS testet zugleich Blincs Mobil-Schicht; Korrekturen gehen als PR an den Autor.

## Folgen
- Unsignierte Programme lösen unter macOS und Windows Warnungen aus. Die Installationsanleitung muss das ehrlich erklären.

## Nachtrag 2026-11-30 (Entwurf): Windows-MSI je Art

Status: **Entwurf** (2026-11-30, Workflow `doku-mitziehen`; mit KI-Mitarbeit geschrieben (Claude Haiku 5.5), Prüfung durch reviewer offen) · **ergänzt** die Zeile „Windows msi, exe, zip unsigniert“ und die Folgen oben · Stand fs-release main `2d45919df80bd7091683737a7be83de589580902` · Belege: Probe-Lauf `windows-msi-probe` 46352221849 (grün), Review des W3-Zweigs (JA für `f27b04a`, nur für diesen Kopf). Nichts hiervon ist Nutzerentscheid, außer dem, was unter „Entscheid des Nutzers“ steht.

1. **Ein MSI je Art, alles unter dem Anker.** Ein MSI je Maschine (`InstallScope=perMachine`, UAC einmal); der Ort hängt an der Art des Pakets. Der Anker ist der Known Folder `C:\Program Files\FreeSynergy\`, nie eine Umgebungsvariable.

   | Art | Ort | Dateiname der MSI |
   |---|---|---|
   | `app` | `FreeSynergy\<bin>.exe` (direkt im Anker, nicht `\<produkt>\bin`) | `<name>-<version>-windows-x86_64.msi` |
   | `module` | `FreeSynergy\modules\<name>\service.exe` samt `catalog\`, Texten, `metainfo.xml`, Lizenzen | `fs-module-<name>-<version>-windows-x86_64.msi` |
   | `data` | `FreeSynergy\programs\<name>\` (`scaffold.toml`, `forms\`, Lizenzen; keine `.desktop`) | `<name>-<version>-windows-x86_64.msi` |

2. **Eine WiX-Vorlage für alle Arten.** `fs-blueprint package msi` schreibt die `main.wxs` aus einer festen Vorlage und setzt nur den Zielordner und die Dateien je Art. Aufruf: `fs-blueprint package msi app --name N --bin B[,B] --out DIR`, `... module FOLDER --name N --pkg-version V --binary FILE --out DIR`, `... data BAUPLAN --out DIR`. Gebaut wird `app` mit cargo-wix (WiX 3), `module` und `data` mit candle und light. Nur x86_64; WiX 3 hat keinen arm64-Weg.

3. **`UpgradeCode` fest je Art und Name.** UUID version 5 aus `https://freesynergy.net/msi-upgrade/<art>/<paket>`; die Version steht nicht im Schlüssel. Eine spätere Version desselben Pakets ersetzt die alte (`MajorUpgrade`), ein anderes Paket nie. Ein Test hält den Wert fest. Bisher erzeugte `cargo wix init` in der CI bei jedem Lauf einen neuen Code; mit dem festen Code kann eine app-MSI überhaupt aktualisiert werden.

4. **Rechte erben vom Ordner.** Kein `Permission`-Element. Die Dateien erben die Rechte von `Program Files`: Eigentümer SYSTEM, Benutzer nur Lesen und Ausführen (`BUILTIN\Users:(I)(RX)`). Belegt im Probe-Lauf 46352221849 für alle drei Arten.

5. **Smoke-Install per PowerShell.** Die MSI wird mit `Start-Process msiexec … -Wait -PassThru` installiert und der ExitCode geprüft, nicht aus git-bash (dort hing `msiexec`). Danach werden Dateien am Anker, Rechte und die Deinstallation geprüft. Ein module-MSI wird nicht gestartet, weil der Dienst den Host braucht; der Beweis sind die Dateien am Anker.

6. **Nicht belegt (ausdrücklich offen).**
   - Die Tabellen der MSI (`Directory`, `File`, `Component`, `Upgrade`) wurden nicht mit `msiinfo` gelesen; belegt sind die generierte `.wxs`, der Strings-Vergleich der UpgradeCodes und der echte Install.
   - Ein Upgrade von einer Version auf die nächste (`MajorUpgrade`) ist auf dem Runner nicht probiert.
   - UAC, SmartScreen und ein Konto ohne Adminrechte sind auf dem Runner nicht prüfbar, weil der Runner Adminrechte hat.
   - Ein echter Release-Lauf für `kind` module und data über `_release-windows.yml` steht aus; er wird erst nach den Pin-Runden wirksam.

7. **Signatur bleibt Nutzerentscheid.** Die MSI sind unsigniert. Ob die kostenlose Signatur über SignPath genutzt wird, entscheidet der Nutzer (siehe „Von freesynergy-32 gemeldet“ oben); bis dahin zeigt Windows eine Warnung, die die Installationsanleitung ehrlich erklärt.

8. **Offen: Entscheid des Nutzers.** Adminrechte der ersten Windows-Nutzer. Die MSI installiert je Rechner nach `C:\Program Files\FreeSynergy` und braucht dafür einmal die UAC-Bestätigung. Ohne Adminrechte bräuchte es eine Installation je Person, das wäre ein eigener Entscheid. Der Entwurf empfiehlt je Rechner.
