# nxnative-build

Baut mit [nxnative](https://github.com/seedds/nxnative) eine IPA für iPhone/iPad – ohne eigenen Mac,
auf den Apple-silicon-Runnern von GitHub Actions (Image `xcode-27`, Xcode 27.2).

**Dieses Repo muss privat bleiben.** Spiel und Keys liegen nie im Repo, sondern in Google Drive bzw. in Secrets.

## Einmalig einrichten

1. **rclone-Zugang zu Google Drive** (auf dem Linux-PC):
   ```bash
   sudo pacman -S rclone
   rclone config          # n → Name: gdrive → Storage: drive → alles Standard → Browser-Login
   cat ~/.config/rclone/rclone.conf
   ```
   Den kompletten Inhalt kopieren.
2. **Secrets anlegen:** Repo → Settings → Secrets and variables → Actions → New repository secret
   - `RCLONE_CONF` = Inhalt der rclone.conf
   - `PROD_KEYS` = Inhalt der prod.keys (optional – alternativ prod.keys in den Drive-Ordner legen)
3. **Spiel in Drive:** Ordner `nxnative` mit der Spiel-NSP und dem Update-NSP.

## Bauen

Actions → **IPA bauen** → Run workflow. Nach 30–90 Minuten liegt die IPA in Drive unter `nxnative/fertig/`.

Installieren mit Sideloadly, AltStore oder LiveContainer; „Increased Memory Limit“ aktivieren, falls angeboten.
Bei einem Fehler landen die Build-Logs in Drive unter `<ordner>/logs/`.
