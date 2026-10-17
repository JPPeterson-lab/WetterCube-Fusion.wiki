# Diagnose und Fehlersuche / Diagnostics and troubleshooting

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### Das `/log` lesen

Das Gerät führt ein kleines Protokoll im Speicher (die letzten 40 Einträge, nach einem Neustart leer). Es lässt sich im Browser öffnen:

- im Normalbetrieb: **`http://wettercube-fusion.local/log`** (auch über **„Log ansehen“** in der Karte *Firmware-Update* der Web-Oberfläche)
- im Einrichtungsmodus (Handy am Netz „WetterCube-Fusion-Setup“): **`http://192.168.4.1/log`**

| Zeile im Kopf | Bedeutung |
|---|---|
| Version | installierte Firmware |
| Freier Heap | freier interner RAM: aktuell, tiefster Stand seit dem Start und größter zusammenhängender Block. Für HTTPS werden etwa 40–50 KB am Stück gebraucht |
| PSRAM | freier externer RAM (von 8 MB), tiefster Stand, größter freier Block |
| Uptime | Minuten seit dem Start |
| LVGL-Speicher | freier Speicher im LVGL-Pool (192 KB, liegt im PSRAM) und größter freier Block |
| Letzter Neustart | Strom angeschlossen, Software-Neustart (z. B. nach Update), Absturz, Watchdog oder **Brownout** |
| WLAN beim Start | Dauer und Signalstärke oder der Fehlergrund (z. B. „Netzwerk nicht gefunden“, „Passwort?“) |
| WLAN jetzt | Netzwerk, Signalstärke und IP-Adresse |
| Standort | Stadt mit Koordinaten (0,0000 heißt: noch nicht gefunden) |
| Letzter erfolgreicher Abruf | je Quelle (Wetter, DWD-Pollen, Pollen/Luft, DWD-Warnungen, Karte, Biowetter), wie lange er her ist |
| Einstellungen | ob WLAN-Daten gespeichert sind, Ort, belegte NVS-Einträge |
| Letzte /api/ampel-Anfrage | wie lange her sich die WetterAmpel gemeldet hat |
| Update | installierte und neueste bekannte Version, letzte Prüfung |

Darunter stehen die letzten 40 Ereignisse, neueste zuerst, mit Uhrzeit (oder Sekunden seit dem Start, solange die Uhr nicht synchronisiert ist). Erfolgreiche Abrufe werden nicht einzeln protokolliert, nur Fehler und Besonderheiten:

| Eintrag | Bedeutung |
|---|---|
| `[Boot] v…, Neustart-Grund: …` | Start mit Grund des Neustarts |
| `[Karte] Dekodiere …` / `lodepng malloc fehlgeschlagen: … Bytes` / `PNG-Dekodierung fehlgeschlagen (83)` | Warnkarte: Größe und freier PSRAM vor dem Dekodieren; bei Fehler 83 steht die Größe des Blocks, der nicht mehr am Stück frei war (nach 2 Minuten erneuter Versuch) |
| `[OTA] Neue Firmware, wird nach gesundem Start als gueltig markiert` / `Start gesund: Firmware v… als gueltig markiert` | Rollback-Schutz: neue Firmware läuft auf Probe, nach 60 s gilt sie als gültig (siehe [Wiederherstellung](Wiederherstellung)) |
| `[OTA] Rollback: Version … ist nicht gestartet, die vorherige laeuft` | das letzte Update ist nicht gestartet, die vorherige Version läuft wieder |
| `Firmware-Slot: app0 (gueltig), andere Version im Slot app1: …` / `Notfall-App: Version … installiert` | Kopf des Logs: laufender Slot, Zustand, Version im anderen Slot und Zustand der Notfall-App; `Notfall-Kopie der Firmware auf der Karte: …` zeigt die „letzte gute Version“ auf der Karte |
| `[Notfall] Wechsel in die Wiederherstellung (Grund …)` / `[Notfall] … Abstürze in Folge: Hinweis …` | die Wiederherstellung wurde gestartet bzw. der Absturz-Hinweis gezeigt |
| `[Karte] erkannt: bereit, … GB frei` / `nicht erkannt` | Speicherkarte gefunden bzw. nicht vorhanden (optional, siehe [Speicherkarte](Speicherkarte)); die Zeile „Speicherkarte“ im Kopf des Logs zeigt den Status |
| `[Boot] Zuletzt aktiv vor dem Neustart: …` | nur nach einem Absturz (Panic, Watchdog, Brownout): die letzte Tätigkeit, z. B. „Karte: PNG dekodieren“ oder „Screen: Temperaturverlauf“; steht auch als Zeile „Zuletzt aktiv vor dem Neustart“ im Kopf des Logs |
| `[WLAN] verbunden nach 1.9 s, Signal -63 dBm` | WLAN steht |
| `[WLAN] Versuch 1 fehlgeschlagen: …` / `Verbindung beim Start fehlgeschlagen …` | WLAN nicht erreicht, mit Grund; danach öffnet sich das Portal und versucht es regelmäßig erneut |
| `[WLAN] Netzwerk gewechselt zu '…', Neustart` | WLAN-Wechsel über die Web-Oberfläche |
| `[WLAN] getrennt, verbinde neu` | die Verbindung riss im Betrieb ab |
| `[Start] mDNS: …`, `[WebUI] http://….local` | Name und Web-Oberfläche sind erreichbar; bei Fehlschlag steht „mDNS konnte nicht gestartet werden“ (dann nur per IP) |
| `[Portal] …` | Einrichtungsportal: Start, verbundene Geräte, Anfragen |
| `[Zeit] NTP-Synchronisation fehlgeschlagen` | die Uhrzeit konnte nicht geholt werden |
| `[Geo] Suche 'Berlin'` / `Gefunden: 52.5200, 13.4050` | Stadt wurde gefunden |
| `[Geo] Fehlgeschlagen fuer '…': kein Treffer` | Stadtname nicht gefunden (Umlaute? Tippfehler?) |
| `[Geo] Fehlgeschlagen fuer '…': HTTP -1` oder `JSON-Fehler` | keine Verbindung bzw. Antwort nicht lesbar |
| `[Config] gespeichert` / `Standort geaendert: …` | Änderungen über die Web-Oberfläche |
| `[Sicherung] … Einstellungen wiederhergestellt, Neustart` | eine Sicherung wurde eingespielt |
| `[Wetter] HTTP …, TLS …, SRAM frei …` / `JSON-Parse fehlgeschlagen` | Wetter-Abruf fehlgeschlagen, mit TLS-Fehler und Speicherstand |
| `[Pollen] …`, `[Luft] …`, `[Bio] …`, `[DWD-Warn] …`, `[Karte] …` | Abruffehler der jeweiligen Quelle mit Grund; `[Karte] 1000x…  in … ms` zeigt eine erfolgreich geladene Karte |
| `[Update] Pruefung: installiert …, verfuegbar …` | Versionsprüfung (siehe [Updates](Updates-OTA)) |
| `[OTA] Lade …`, `… Bytes geschrieben, Neustart` | Update läuft bzw. ist fertig |
| `[OTA] Fehler: …` | Update fehlgeschlagen |

### Absturz-Aufzeichnung

Stürzt das Gerät ab (Panic), merkt es sich Ursache, Aufgabe und Rücksprung-Adressen und schreibt sie beim nächsten Start ins `/log` und auf die Speicherkarte, zum Beispiel:

```
[Boot] v0.9.4, Neustart-Grund: ABSTURZ (Panic)
[Boot] Zuletzt aktiv vor dem Neustart: UI: Temperaturverlauf
[Absturz] LoadProhibited, Aufgabe 'main', Adresse 0x4200c9b5, Ausnahme 28
[Absturz] Rücksprünge: 0x4200c9b5 0x420364ae 0x420c9d1c ...
```

Wer einen Absturz melden will, kopiert die Zeilen mit `[Boot]` und `[Absturz]` in das [Issue](https://github.com/JPPeterson-lab/WetterCube-Fusion/issues). Mit den Adressen lässt sich der Absturz bis auf die Zeile im Programm zurückverfolgen. Die Aufzeichnung gibt es ab Version 0.9.4 (bei Abstürzen davor steht nur „Zuletzt aktiv vor dem Neustart“). Zum Prüfen der Aufzeichnung löst `POST /api/absturztest?ja=1` absichtlich einen Absturz aus.

### Serieller Monitor

Alle Log-Meldungen erscheinen zusätzlich im Seriellen Monitor (115200 Baud, Ausgabe über den USB-UART des Boards). Nach dem Öffnen das Board einmal neu starten, damit die Meldungen vom Start an sichtbar sind.

### Typische Probleme

| Problem | Ursache und Abhilfe |
|---|---|
| Gerät zeigt den **Einrichtungsmodus**, obwohl das WLAN eingerichtet war | Die Zugangsdaten sind noch gespeichert. Router erreichbar? 2,4-GHz-WLAN aktiv? Das Gerät versucht es von selbst erneut. Im `/log` steht der Grund unter „WLAN beim Start“ |
| Aussetzer, Neustarts | Im `/log` „Letzter Neustart: BROWNOUT“? Dann ein Netzteil mit mindestens 5 V / 2 A und ein kurzes Kabel verwenden |
| Warnkarte bleibt leer oder veraltet | Im `/log` nach `[Karte]` suchen: „Download fehlgeschlagen“ heißt, der DWD-Server war nicht erreichbar (neuer Versuch nach 2 Minuten). „PNG-Dekodierung fehlgeschlagen (83)“ bedeutet zu wenig Speicher am Stück: bis v0.3.9 im LVGL-Pool, bis v0.3.15 bei jeder Aktualisierung nach dem Start, weil die alte Karte noch im PSRAM lag. Beides ist behoben (v0.3.10, v0.3.16) |
| Wetterwerte stehen still | `/log` ansehen: Abruffehler stehen dort mit Speicherstand |
| Update-Symbol erscheint nicht | Es erscheint nur, wenn eine **neuere** Version veröffentlicht ist. In der Web-Oberfläche erzwingt „Auf Updates prüfen“ eine sofortige Prüfung |
| Update bricht mit „download error“ ab | GitHub Pages liefert die neue Firmware manchmal erst nach einigen Minuten. Kurz warten und wiederholen |
| Stadt wird nicht gefunden | Umlaute weglassen (`Munchen`, `Koln`), Namen prüfen. Im Log steht bei `[Geo]` der Grund |
| Uhrzeit falsch / Nachtmodus greift nicht | Die Zeit kommt per NTP und braucht Internet. Im `/log` „WLAN jetzt“ und `[Zeit]` prüfen |
| Ampel zeigt dauerhaft dieselbe Farbe | „Letzte /api/ampel-Anfrage“ im `/log` prüfen: deutlich über 30 s heißt, die Ampel meldet sich nicht (WLAN oder Gerät prüfen) |

---

## English

### Reading `/log`

The device keeps a small log in memory (the last 40 entries, empty after a restart). Open it in the browser:

- during normal operation: **`http://wettercube-fusion.local/log`** (also via **"Log ansehen"** in the *Firmware-Update* card of the web interface)
- in setup mode (phone on the "WetterCube-Fusion-Setup" network): **`http://192.168.4.1/log`**

| Header line | Meaning |
|---|---|
| Version | installed firmware |
| Freier Heap | free internal RAM: current, lowest since start and largest contiguous block. HTTPS needs about 40–50 KB in one piece |
| PSRAM | free external RAM (of 8 MB), lowest level, largest free block |
| Uptime | minutes since start |
| LVGL-Speicher | free memory in the LVGL pool (192 KB, located in PSRAM) and largest free block |
| Letzter Neustart | power connected, software restart (e.g. after an update), crash, watchdog or **brownout** |
| WLAN beim Start | duration and signal strength, or the failure reason (e.g. "network not found", "password?") |
| WLAN jetzt | network, signal strength and IP address |
| Standort | city with coordinates (0.0000 means: not found yet) |
| Letzter erfolgreicher Abruf | per source (weather, DWD pollen, pollen/air, DWD warnings, map, Biowetter), how long ago |
| Einstellungen | whether Wi-Fi credentials are saved, location, used NVS entries |
| Letzte /api/ampel-Anfrage | how long ago the WetterAmpel last reported |
| Update | installed and latest known version, last check |

Below are the last 40 events, newest first, with time (or seconds since start while the clock is not yet synchronized). Successful requests are not logged one by one, only errors and notable events:

| Entry | Meaning |
|---|---|
| `[Boot] v…, Neustart-Grund: …` | start with the restart reason |
| `[OTA] Neue Firmware, wird nach gesundem Start als gueltig markiert` / `Start gesund: Firmware v… als gueltig markiert` | rollback protection: the new firmware runs on probation, after 60 s it counts as valid (see [Recovery](Wiederherstellung)) |
| `[OTA] Rollback: Version … ist nicht gestartet, die vorherige laeuft` | the last update did not start, the previous version runs again |
| `Firmware-Slot: app0 (gueltig), andere Version im Slot app1: …` / `Notfall-App: Version … installiert` | top of the log: running slot, state, version in the other slot and state of the recovery app; `Notfall-Kopie der Firmware auf der Karte: …` shows the "last good version" on the card |
| `[Notfall] Wechsel in die Wiederherstellung (Grund …)` / `[Notfall] … Abstürze in Folge: Hinweis …` | the recovery was started or the crash notice was shown |
| `[Karte] erkannt: bereit, … GB frei` / `nicht erkannt` | memory card found or missing (optional, see [Memory card](Speicherkarte)); the line "Speicherkarte" at the top of the log shows the status |
| `[Boot] Zuletzt aktiv vor dem Neustart: …` | only after a crash (panic, watchdog, brownout): the last activity, e.g. "Karte: PNG dekodieren" or "Screen: Temperaturverlauf"; also shown as the line "Zuletzt aktiv vor dem Neustart" at the top of the log |
| `[WLAN] verbunden nach 1.9 s, Signal -63 dBm` | Wi-Fi is up |
| `[WLAN] Versuch 1 fehlgeschlagen: …` / `Verbindung beim Start fehlgeschlagen …` | Wi-Fi not reached, with reason; the portal opens and keeps retrying |
| `[WLAN] Netzwerk gewechselt zu '…', Neustart` | Wi-Fi change through the web interface |
| `[WLAN] getrennt, verbinde neu` | the connection dropped during operation |
| `[Start] mDNS: …`, `[WebUI] http://….local` | name and web interface are reachable; on failure "mDNS konnte nicht gestartet werden" (IP access only) |
| `[Portal] …` | setup portal: start, connected devices, requests |
| `[Zeit] NTP-Synchronisation fehlgeschlagen` | the time could not be fetched |
| `[Geo] Suche 'Berlin'` / `Gefunden: 52.5200, 13.4050` | the city was found |
| `[Geo] Fehlgeschlagen fuer '…': kein Treffer` | city name not found (umlauts? typo?) |
| `[Geo] Fehlgeschlagen fuer '…': HTTP -1` or `JSON-Fehler` | no connection / response not readable |
| `[Config] gespeichert` / `Standort geaendert: …` | changes made through the web interface |
| `[Sicherung] … Einstellungen wiederhergestellt, Neustart` | a backup was restored |
| `[Wetter] HTTP …, TLS …, SRAM frei …` / `JSON-Parse fehlgeschlagen` | weather request failed, with TLS error and memory level |
| `[Pollen] …`, `[Luft] …`, `[Bio] …`, `[DWD-Warn] …`, `[Karte] …` | request errors of the respective source with reason; `[Karte] 1000x… in … ms` shows a successfully loaded map |
| `[Update] Pruefung: installiert …, verfuegbar …` | version check (see [Updates](Updates-OTA)) |
| `[OTA] Lade …`, `… Bytes geschrieben, Neustart` | update running / finished |
| `[OTA] Fehler: …` | update failed |

### Crash record

If the device crashes (panic), it remembers the cause, task and return addresses and writes them to `/log` and the memory card at the next start, for example:

```
[Boot] v0.9.4, Neustart-Grund: ABSTURZ (Panic)
[Boot] Zuletzt aktiv vor dem Neustart: UI: Temperaturverlauf
[Absturz] LoadProhibited, Aufgabe 'main', Adresse 0x4200c9b5, Ausnahme 28
[Absturz] Rücksprünge: 0x4200c9b5 0x420364ae 0x420c9d1c ...
```

To report a crash, copy the lines with `[Boot]` and `[Absturz]` into the [issue](https://github.com/JPPeterson-lab/WetterCube-Fusion/issues). With the addresses the crash can be traced back to the line in the program. The record exists from version 0.9.4 (for earlier crashes only "Zuletzt aktiv vor dem Neustart" is shown). To check the record, `POST /api/absturztest?ja=1` triggers a crash on purpose.

### Serial monitor

All log messages also appear in the serial monitor (115200 baud, output through the board's USB-UART). After opening it, restart the board once so the messages are visible from startup.

### Common problems

| Problem | Cause and remedy |
|---|---|
| Device shows the **setup mode** although Wi-Fi was configured | The credentials are still saved. Is the router reachable? Is 2.4 GHz Wi-Fi active? The device retries by itself. The reason is in `/log` under "WLAN beim Start" |
| Glitches, restarts | Does `/log` say "Letzter Neustart: BROWNOUT"? Use a supply of at least 5 V / 2 A and a short cable |
| Warning map stays empty or outdated | Search `/log` for `[Karte]`: "Download fehlgeschlagen" means the DWD server was not reachable (it retries after 2 minutes). "PNG-Dekodierung fehlgeschlagen (83)" means too little contiguous memory: up to v0.3.9 in the LVGL pool, up to v0.3.15 on every refresh after startup because the old map was still in PSRAM. Both are fixed (v0.3.10, v0.3.16) |
| Weather values stand still | Look at `/log`: fetch errors are listed there with the memory level |
| Update icon does not appear | It only appears when a **newer** version is released. In the web interface "Auf Updates prüfen" forces an immediate check |
| Update aborts with "download error" | GitHub Pages sometimes serves the new firmware only after a few minutes. Wait a moment and retry |
| City is not found | Leave out umlauts (`Munchen`, `Koln`), check the name. The `[Geo]` entry in the log gives the reason |
| Wrong time / night mode does not kick in | The time comes via NTP and needs internet. Check "WLAN jetzt" and `[Zeit]` in `/log` |
| Traffic light always shows the same color | Check "Letzte /api/ampel-Anfrage" in `/log`: well above 30 s means the light is not reporting (check Wi-Fi or the device) |
