# Speicherkarte

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Das Board hat einen Einschub für eine **microSD-Karte (TF)**. Fusion nutzt sie, um Daten dauerhaft zu speichern. Die Karte ist **optional**: ohne Karte läuft alles wie bisher, nur ohne die Funktionen auf dieser Seite.

### Was gespeichert wird

| Inhalt | Ordner | Beschreibung |
|---|---|---|
| **Verlauf der Sensoren** | `verlauf/JJJJ-MM-TT.csv` | alle 10 Minuten ein Wert je Sensor (Räume, interner Sensor) plus die Außenwerte von Open-Meteo (Temperatur, Feuchte, Druck, Wind). Eine Datei je Tag, Spalten `zeit,id,raum,name,wert,einheit` |
| **Dauer-Log** | `log/JJJJ-MM-TT.log` | alle Meldungen des `/log`, auch über Neustarts und Abstürze hinweg |

Alte Dateien löschen sich selbst: das Log nach 30 Tagen, der Verlauf nach 400 Tagen, bei weniger als 20 MB freiem Platz zuerst die ältesten. **Zugangsdaten (WLAN, MQTT) kommen nie auf die Karte.**

### Einrichten

1. Eine microSD-Karte mit **FAT32** formatieren (bei Karten bis 32 GB meist ab Werk so).
2. Karte in den Einschub stecken. Das Gerät sucht alle 30 Sekunden nach einer Karte, ein Neustart ist nicht nötig. Eine Karte, die nicht lesbar ist, wird **nie** ungefragt formatiert.
3. Im `/log` steht dann `[Karte] erkannt: bereit, … GB frei`. In der Web-Oberfläche zeigt die Karte „Speicherkarte“ den Status.

### Dateien ansehen und herunterladen

Unter **`http://wettercube-fusion.local/karte`** (Link in der Web-Oberfläche) stehen alle Tagesdateien mit Größe, neueste zuerst. Ein Klick lädt die Datei herunter; CSV-Dateien lassen sich mit Excel oder Numbers öffnen. Die Karte muss dafür nicht aus dem Gerät.

### Hinweise

- Geschrieben wird nur alle 15 Sekunden (Log) und alle 10 Minuten (Verlauf), das schont die Karte und die Anzeige.
- Die Uhrzeit muss bekannt sein (NTP), sonst entstehen keine Verlaufsdaten.
- Karte während des Betriebs herausziehen ist möglich, danach wird sie wieder gesucht. Zum Schutz der Daten besser vorher das Gerät ausschalten.
- **Stand:** gebaut für das S3-Entwicklungsboard (SPI-Modus, Chip-Select über die IO-Erweiterung). Der Anschluss des P4-Boards (SDMMC, 4 Bit) ist vorbereitet und gebaut, aber noch nicht auf dem Board getestet.

---

## English

The board has a slot for a **microSD (TF) card**. Fusion uses it to store data permanently. The card is **optional**: without a card everything works as before, just without the features on this page.

### What is stored

| Content | Folder | Description |
|---|---|---|
| **Sensor history** | `verlauf/YYYY-MM-DD.csv` | one value per sensor every 10 minutes (rooms, internal sensor) plus the outdoor values from Open-Meteo (temperature, humidity, pressure, wind). One file per day, columns `zeit,id,raum,name,wert,einheit` |
| **Permanent log** | `log/YYYY-MM-DD.log` | all messages of `/log`, also across restarts and crashes |

Old files delete themselves: the log after 30 days, the history after 400 days, and with less than 20 MB free the oldest first. **Credentials (WiFi, MQTT) are never written to the card.**

### Setup

1. Format a microSD card with **FAT32** (usually the default for cards up to 32 GB).
2. Insert the card. The device looks for a card every 30 seconds, no restart needed. A card that cannot be read is **never** formatted without asking.
3. `/log` then shows `[Karte] erkannt: bereit, … GB frei`. In the web UI the "Speicherkarte" card shows the status.

### View and download files

At **`http://wettercube-fusion.local/karte`** (link in the web UI) all daily files are listed with size, newest first. A click downloads the file; CSV files open in Excel or Numbers. The card does not have to leave the device.

### Notes

- Writes happen only every 15 seconds (log) and every 10 minutes (history), which spares the card and the display.
- The time must be known (NTP), otherwise no history is written.
- Removing the card while running is possible, the device then looks for it again. To protect the data, switch the device off first.
- **Status:** built for the S3 development board (SPI mode, chip select via the IO expander). The P4 board connection (SDMMC, 4 bit) is prepared and built but not tested on the board yet.
