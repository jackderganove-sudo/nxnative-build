# nxnative-build

Baut mit [nxnative](https://github.com/seedds/nxnative) eine IPA für iPhone/iPad – ohne eigenen Mac,
auf den Apple-silicon-Runnern von GitHub Actions (Image `xcode-27`, Xcode 27.2).

Das Repo ist öffentlich, damit die macOS-Runner kostenlos sind. Darin liegen nur der Workflow und diese
Anleitung: Spiele, Updates, prod.keys und fertige IPAs liegen ausschließlich im eigenen Google Drive,
die Drive-Zugangsdaten als Secret (in Logs automatisch geschwärzt). Es werden keine Artefakte hochgeladen;
Fehler-Logs landen ebenfalls im Drive.

Nur für Spiele, die man selbst besitzt, und eigene Keys.

## Einmalig einrichten

1. **rclone-Zugang zu Google Drive** (auf dem Linux-PC):
   ```bash
   sudo pacman -S rclone
   rclone config          # n → Name: gdrive → Storage: drive → alles Standard → Browser-Login
   rclone config show gdrive
   ```
   Die Ausgabe (Abschnitt `[gdrive]`) kopieren.
2. **Secrets anlegen:** Repo → Settings → Secrets and variables → Actions → New repository secret
   - `RCLONE_CONF` = Inhalt des `[gdrive]`-Abschnitts
   - `PROD_KEYS` = Inhalt der prod.keys (optional – sonst wird `prod.keys` aus dem Spiel-Ordner
     oder aus dem Drive-Ordner `nxnative` geholt)
3. **Spiel in Drive:** pro Spiel ein eigener Ordner (z. B. `nxnative`, `Pokemon`) mit der Spiel-NSP
   und dem passenden Update-NSP. Groß-/Kleinschreibung des Ordnernamens beachten.

## Bauen

Actions → **IPA bauen** → Run workflow → bei `drive_folder` den Ordnernamen eintragen.
Nach 30–90 Minuten liegt die IPA in Drive unter `<ordner>/fertig/`.

- `romfs: bundle` – alles in einer IPA (Standard)
- `romfs: separate` – kleine IPA plus `romfs.img`, die man per Dateien-App in den App-Ordner kopiert
  (für große Spiele wie Zelda, wenn der iPad-Speicher knapp ist)

Installieren mit Feather, Sideloadly, AltStore oder LiveContainer; „Increased Memory Limit“ aktivieren,
falls angeboten. Bei einem Fehler landen die Build-Logs in Drive unter `<ordner>/logs/`.
