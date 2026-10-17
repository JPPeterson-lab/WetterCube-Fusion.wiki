# Einstellungen / Settings

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Einstellungen lassen sich an zwei Stellen ändern: in der **Web-Oberfläche** (`http://wettercube-fusion.local`) und am **Menü-Screen** des Displays (Zahnrad auf dem Hauptscreen).

### Web-Oberfläche

Die Seite ist in **Reiter** sortiert. Der zuletzt geöffnete Reiter wird gemerkt, ein Reiter lässt sich auch direkt verlinken (z. B. `http://wettercube-fusion.local/#sensoren`). Oben rechts wechselt der Knopf **„☀ Hell“ / „☾ Dunkel“** das Design der Web-Seiten; die Wahl wird im Browser gemerkt (ohne Wahl gilt die Einstellung des Browsers). Das Design der Web-Oberfläche ist unabhängig vom Farbthema des Displays. Die Seiten Sensoren, Speicherkarte und WLAN haben dieselbe Navigationsleiste und dasselbe Design.

| Reiter | Inhalt |
|---|---|
| **Anzeige** | Display (Helligkeit, Dimmen, Nachtmodus), Hinweise auf dem Hauptscreen, Temperaturverlauf |
| **Wetter & Daten** | Standort & Region, Meine Allergene, Warnungen, Biowetter |
| **Sensoren** | Sensoren einrichten (Status), Speicherkarte |
| **Smart Home** | Ampel-Konfiguration |
| **System** | WLAN ändern, Firmware-Update, Einstellungen sichern und wiederherstellen, Log |

Die Reiter *Anzeige* und *Wetter & Daten* teilen sich einen Knopf **„Einstellungen speichern“**, der am unteren Rand sichtbar bleibt; „Ungespeicherte Änderungen“ weist auf noch nicht gespeicherte Eingaben hin. Die Ampel hat ihren eigenen Speichern-Knopf.

Die Einstellungen im Einzelnen:

| Bereich | Einstellung |
|---|---|
| **Standort & Region** | Stadt (ohne Umlaute), DWD-Pollenregion |
| **Warnungen** | Pollenwarnung und DWD-Wetterwarnungen ein/aus, Pollen-Warnschwelle: Gering / Mittel / Hoch (Standard) / Stark |
| **Hinweise auf dem Hauptscreen** | Regen-, Frost- und UV-Hinweis der Kachel je ein/aus (Standard: alle an) |
| **Temperaturverlauf** | Regenbalken unter dem Temperaturdiagramm ein/aus (Standard: an; aus: das Diagramm wird höher) |
| **Meine Allergene** | Auswahl der Allergene: Pollenwarnung, Pollen-Ampel und die beiden Pollen auf dem Hauptscreen berücksichtigen nur die gewählten |
| **Display** | Helligkeit 10–100 %, Dimm-Timeout, Nachtmodus (Von/Bis, eigene Nacht-Helligkeit 0–50 %) |
| **Biowetter** | DWD-Zone (A–K), Wetterfühligkeit: 4 wählbare Kategorien für die Biowetter-Kurzübersicht auf dem Hauptscreen |
| **Ampel-Konfiguration** | Modus der WetterAmpel (Temperatur / Pollen (meine Allergene) / Luftqualität) und Temperaturschwellen für Grün/Gelb/Rot, mit Live-Anzeige, was die Ampel gerade zeigt |
| **Sensoren** | eigene Seite `/sensoren`: MQTT-Broker, interner Sensor, externe Sensoren auswählen, benennen, korrigieren (siehe [Sensoren](Sensoren)) |
| **Einstellungen sichern** | „Einstellungen herunterladen“ speichert alle Einstellungen als Datei (ohne WLAN-Passwort), „Wiederherstellen“ spielt sie ein. Auch Sicherungen des WetterCubePlus werden akzeptiert |
| **WLAN** | „WLAN ändern“ für neue Zugangsdaten |
| **Firmware-Update** | Version anzeigen, auf Updates prüfen, installieren (siehe [Updates](Updates-OTA)), **„Log ansehen“** öffnet das Diagnose-Log in einem neuen Tab |

Zusätzlich liefert `/log` (auch über den Knopf „Log ansehen“) das Diagnose-Protokoll (siehe [Diagnose](Diagnose-und-Fehlersuche)) und `/api/ampel` die Daten für die WetterAmpel.

### Menü-Screen am Display

| Element | Funktion |
|---|---|
| Helligkeitsregler | stellt die Helligkeit direkt ein und speichert sie |
| Schalter Pollenwarnung / DWD-Warnungen | schaltet die jeweilige Warnung an oder aus |
| Hell/Dunkel-Umschalter | wechselt zwischen hellem und dunklem Farbthema |
| Versionsanzeige | zeigt die installierte Firmware-Version |

### Standardwerte (nach Neuinstallation mit gelöschtem Flash)

| Einstellung | Standard |
|---|---|
| Helligkeit | 80 % |
| Dimm-Timeout | 3 Minuten |
| Nachtmodus | aus (22:00 bis 06:00, Nacht-Helligkeit 10 %) |
| Pollenwarnung / DWD-Warnungen | an |
| Pollen-Warnschwelle | Hoch |
| Hinweise (Regen, Frost, UV) | alle an |
| Allergene | alle acht gewählt |
| Ampel | Modus Temperatur, Grün 15–19 °C, Gelb 20–24 °C, Rot 25–99 °C |
| Biowetter-Zone | A |

Alle Einstellungen bleiben bei Firmware-Updates erhalten. Sie gehen nur verloren, wenn der gesamte Flash gelöscht wird (z. B. Web-Installer oder „Erase All Flash“). Tipp: Vorher **Einstellungen herunterladen**, danach mit **Wiederherstellen** wieder einspielen (nur das WLAN muss neu eingerichtet werden).

---

## English

Settings can be changed in two places: the **web interface** (`http://wettercube-fusion.local`) and the **menu screen** of the display (gear on the main screen).

### Web interface

The page is sorted into **tabs**. The last opened tab is remembered, and a tab can be linked directly (e.g. `http://wettercube-fusion.local/#sensoren`). The button at the top right, **"☀ Hell" / "☾ Dunkel"** (light / dark), switches the design of the web pages; the choice is remembered in the browser (without a choice the browser setting applies). The web design is independent of the color theme of the display. The Sensors, Memory card and WiFi pages share the same navigation bar and design.

| Tab | Content |
|---|---|
| **Anzeige** (display) | display (brightness, dimming, night mode), hints on the main screen, temperature curve |
| **Wetter & Daten** (weather & data) | location & region, my allergens, warnings, Biowetter |
| **Sensoren** (sensors) | set up sensors (status), memory card |
| **Smart Home** | traffic light configuration |
| **System** | change WiFi, firmware update, backup and restore, log |

The tabs *Anzeige* and *Wetter & Daten* share one **"Einstellungen speichern"** (save settings) button that stays visible at the bottom; "Ungespeicherte Änderungen" (unsaved changes) points out inputs that are not saved yet. The traffic light has its own save button.

The settings in detail:

| Area | Setting |
|---|---|
| **Location & region** | city (no umlauts), DWD pollen region |
| **Warnings** | pollen warning and DWD weather warnings on/off, pollen threshold: low / medium / high (default) / strong |
| **Hints on the main screen** | rain, frost and UV hint of the tile, each on/off (default: all on) |
| **Temperature curve** | rain bars below the temperature chart on/off (default: on; off: the chart gets taller) |
| **My allergens** | choose the allergens: the pollen warning, the pollen traffic light and the two pollens on the main screen consider only the selected ones |
| **Display** | brightness 10–100 %, dim timeout, night mode (from/to, own night brightness 0–50 %) |
| **Biowetter (health weather)** | DWD zone (A–K), weather sensitivity: 4 selectable categories for the Biowetter summary on the main screen |
| **Traffic-light configuration** | mode of the WetterAmpel (temperature / pollen (my allergens) / air quality) and temperature thresholds for green/yellow/red, with live display of what the light currently shows |
| **Sensors** | own page `/sensoren`: MQTT broker, internal sensor, select, name and correct external sensors (see [Sensors](Sensoren)) |
| **Settings backup** | "Einstellungen herunterladen" saves all settings as a file (without the Wi-Fi password), "Wiederherstellen" restores it. Backups of the WetterCubePlus are accepted too |
| **Wi-Fi** | "WLAN ändern" to enter new credentials |
| **Firmware update** | show version, check for updates, install (see [Updates](Updates-OTA)), **"Log ansehen"** opens the diagnostic log in a new tab |

In addition `/log` (also via the button "Log ansehen") provides the diagnostic log (see [Diagnostics](Diagnose-und-Fehlersuche)) and `/api/ampel` the data for the WetterAmpel.

### Menu screen on the display

| Element | Function |
|---|---|
| Brightness slider | sets and saves the brightness directly |
| Pollen warning / DWD warnings switches | turn the respective warning on or off |
| Light/dark switch | toggles between the light and dark color theme |
| Version label | shows the installed firmware version |

### Defaults (after a fresh install that erased the flash)

| Setting | Default |
|---|---|
| Brightness | 80 % |
| Dim timeout | 3 minutes |
| Night mode | off (22:00 to 06:00, night brightness 10 %) |
| Pollen warning / DWD warnings | on |
| Pollen threshold | high |
| Hints (rain, frost, UV) | all on |
| Allergens | all eight selected |
| Traffic light | mode temperature, green 15–19 °C, yellow 20–24 °C, red 25–99 °C |
| Biowetter zone | A |

All settings are kept across firmware updates. They are only lost when the entire flash is erased (e.g. web installer or "Erase All Flash"). Tip: first use **Einstellungen herunterladen**; afterwards **Wiederherstellen** brings them back (only the Wi-Fi has to be set up again).
