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
| **Smart Home** | Ampel-Konfiguration, Home Assistant (MQTT), ntfy |
| **System** | WLAN ändern, Firmware-Update, Einstellungen sichern und wiederherstellen, Log |

Die Reiter *Anzeige* und *Wetter & Daten* teilen sich einen Knopf **„Einstellungen speichern“**, der am unteren Rand sichtbar bleibt; „Ungespeicherte Änderungen“ weist auf noch nicht gespeicherte Eingaben hin. Die Ampel hat ihren eigenen Speichern-Knopf.

Die Einstellungen im Einzelnen:

| Bereich | Einstellung |
|---|---|
| **Standort & Region** | Stadt (ohne Umlaute), DWD-Pollenregion |
| **Warnungen** | Pollenwarnung und DWD-Wetterwarnungen ein/aus, Pollen-Warnschwelle: Gering / Mittel / Hoch (Standard) / Stark |
| **Hinweise auf dem Hauptscreen** | Sensor-Grenzwert-, Wetterumschwung-, Hitze- (mit einstellbarer Temperatur-Schwelle), Gießen-, Regen-, Frost- und UV-Hinweis der Kachel je ein/aus (Standard: alle an, Gießen aus) |
| **Lüften und Raumklima** | Lüften-Ampel auf der Sensor-Seite ein/aus, **Warnbildschirm** bei zu feuchtem Raum ein/aus (eigener Schalter), Feuchte-Grenze 50–80 %, **Kühllüften** im Sommer ein/aus mit einstellbarer Raumtemperatur (siehe [Lüften](Lueften)) |
| **Temperaturverlauf** | Regenbalken unter dem Temperaturdiagramm ein/aus (Standard: an; aus: das Diagramm wird höher) |
| **Meine Allergene** | Auswahl der Allergene: Pollenwarnung, Pollen-Ampel und die beiden Pollen auf dem Hauptscreen berücksichtigen nur die gewählten |
| **Display** | Helligkeit 10–100 %, Dimm-Timeout, **Tag- und Nachtmodus**: aus, feste Uhrzeiten (Von/Bis) oder **nach Sonnenuntergang und Sonnenaufgang** (Beginn und Ende in Minuten verschiebbar), eigene Nacht-Helligkeit 0–50 %, getrennter Schalter für ein **dunkles Design in der Nacht**, Schalter für die **Nacht-Uhr**; **Kacheln pro Seite** der Sensor-Seite (8 oder 12); auf dem ESP32-P4 Schalter für **animierte Wettersymbole** (Hauptsymbol und Nacht-Uhr, an) und für die vier Stundensymbole (aus); **Ruhezeit** ohne Warnungen auf dem Display (aus, feste Uhrzeiten oder wie der Nachtmodus) |
| **Biowetter** | DWD-Zone (A–K), Wetterfühligkeit: 4 wählbare Kategorien für die Biowetter-Kurzübersicht auf dem Hauptscreen |
| **Ampel-Konfiguration** | Modus der WetterAmpel (Temperatur / Pollen (meine Allergene) / Luftqualität) und Temperaturschwellen für Grün/Gelb/Rot, mit Live-Anzeige, was die Ampel gerade zeigt |
| **Benachrichtigung aufs Handy (ntfy)** | ein/aus, Server, Thema, optional Zugangstoken, welche Meldungen kommen (Sensor-Grenzwerte, Lüften-Warnung), Entwarnung, Testnachricht (siehe unten) |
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
| Bereich **System** (rechts neben den Einstellungen) | WLAN (Name und Stärke), IP-Adresse, Version mit Update-Stand, freier Speicher (intern und PSRAM), Laufzeit, Grund des letzten Neustarts, Speicherkarte, Sensoren und MQTT; aktualisiert sich alle 2 Sekunden |

### Standardwerte (nach Neuinstallation mit gelöschtem Flash)

| Einstellung | Standard |
|---|---|
| Helligkeit | 80 % |
| Dimm-Timeout | 3 Minuten |
| Nachtmodus | aus (bei „Feste Uhrzeiten“ 22:00 bis 06:00, bei „Sonne“ 30 Minuten nach Sonnenuntergang bis Sonnenaufgang; Nacht-Helligkeit 10 %, dunkles Design aus) |
| Pollenwarnung / DWD-Warnungen | an |
| Pollen-Warnschwelle | Hoch |
| Hinweise (Sensor-Grenzwert, Regen, Frost, UV) | alle an |
| Benachrichtigung (ntfy) | aus (Server ntfy.sh, Meldungen: Sensor-Grenzwerte, mit Entwarnung) |
| Home Assistant (MQTT) | aus (Themen-Präfix `wettercube-fusion`) |
| Lüften-Ampel / Lüften-Warnung / Feuchte-Grenze | Ampel an / Warnung aus / 65 % |
| Kühllüften / Raum gilt als warm ab | an / 24 °C |
| Hitze-Hinweis ab / Wetterumschwung / Gießen | 27 °C / an / aus |
| Nacht-Uhr | aus |
| Ruhezeit (keine Warnungen auf dem Display) | aus (bei „Feste Uhrzeiten“ 22:00 bis 07:00) |
| Sensor-Seite: Kacheln pro Seite | 12 |
| Allergene | alle acht gewählt |
| Ampel | Modus Temperatur, Grün 15–19 °C, Gelb 20–24 °C, Rot 25–99 °C |
| Biowetter-Zone | A |

Alle Einstellungen bleiben bei Firmware-Updates erhalten. Sie gehen nur verloren, wenn der gesamte Flash gelöscht wird (z. B. Web-Installer oder „Erase All Flash“). Tipp: Vorher **Einstellungen herunterladen**, danach mit **Wiederherstellen** wieder einspielen (nur das WLAN muss neu eingerichtet werden).

### Ruhezeit

Unter **Anzeige → Display** legst du eine **Ruhezeit** fest, in der das Display keine Warnungen zeigt, damit nachts nichts blinkt oder aufleuchtet: **Aus**, **Feste Uhrzeiten** (Von/Bis, auch über Mitternacht) oder **Wie der Nachtmodus** (gleicher Zeitraum wie die Nacht, gilt nur bei eingeschaltetem Nachtmodus). In der Ruhezeit erscheinen weder die Warnbildschirme (Pollen, Lüften) noch die Hinweis-Kachel oder der Button „DWD Warnung“, und nichts blinkt. Bei Beginn schließt sich ein offener Warnbildschirm. Gilt eine Warnung nach der Ruhezeit noch, wird sie wie gewohnt gezeigt. **Handy-Meldungen (ntfy) laufen weiter**; ihren Ton stellst du am Handy ein. Unter dem Auswahlfeld steht, welche Zeiten gelten und ob gerade Ruhezeit ist.

### Tag- und Nachtmodus

Unter **Anzeige → Display** wählst du den Nachtmodus: **Aus**, **Feste Uhrzeiten** (Von/Bis) oder **Nach Sonnenuntergang und Sonnenaufgang**. Im Sonnenmodus beginnt die Nacht eine einstellbare Zahl Minuten nach dem Sonnenuntergang (Standard 30) und endet eine einstellbare Zahl Minuten nach dem Sonnenaufgang (Standard 0, auch negative Werte sind möglich). Die Sonnenzeiten holt das Gerät mit den Wetterdaten; solange sie fehlen, gelten die festen Uhrzeiten. Unter dem Auswahlfeld steht, welche Zeiten heute gelten. Nachts wird das Display auf die Nacht-Helligkeit gedimmt und hellt nur durch die Uhrzeit wieder auf. Mit der **Nacht-Uhr** (eigener Schalter) zeigt das Display nachts statt des Hauptscreens nur eine große, gedimmte Uhr mit Datum, Wettersymbol und Außentemperatur; Antippen zeigt den Hauptscreen, nach 45 Sekunden ohne Berührung kehrt die Nacht-Uhr zurück, Warnbildschirme werden nicht verdeckt. Ein **eigener Schalter** („Nachts dunkles Design“) stellt in der Nacht zusätzlich das dunkle Design ein und danach wieder das vorherige; eine Umstellung von Hand während der Nacht bleibt bis zum nächsten Übergang erhalten.

### Benachrichtigung aufs Handy (ntfy)

**ntfy** ist ein kostenloser Dienst, der Nachrichten aufs Handy schickt. Einrichtung: App **ntfy** installieren (Android oder iPhone), auf „+“ tippen und ein **Thema** eintragen, am besten einen langen, nicht erratbaren Namen (zum Beispiel `wettercube-k7x2m9q4`). Dasselbe Thema steht in der WebUI unter **Smart Home → Benachrichtigung aufs Handy**; mit **Testnachricht senden** prüfst du den Weg. Das Thema wirkt wie ein Passwort und steht **nicht in der Einstellungssicherung und nicht im Log**. Für geschützte Themen oder einen eigenen ntfy-Server gibt es Server-Adresse und Zugangstoken (ebenfalls nur auf dem Gerät). Gemeldet wird, was unter „Das wird gemeldet“ eingeschaltet ist, aktuell die **Sensor-Grenzwerte** und die **Lüften-Warnung** (mit Titel „Sensor-Alarm: Küche Luftfeuchtigkeit“, Wert und Grenze) und auf Wunsch die **Entwarnung**, wenn der Wert wieder normal ist. Pro Sensor kommt höchstens alle 30 Minuten ein neuer Alarm aufs Handy. Weitere Meldungen (zum Beispiel Lüften, DWD-Warnungen) nutzen später denselben Weg.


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
| **Smart Home** | traffic light configuration, Home Assistant (MQTT), ntfy |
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
| **Display** | brightness 10–100 %, dim timeout, **day and night mode**: off, fixed times (from/to) or **after sunset until sunrise** (start and end shiftable in minutes), own night brightness 0–50 %, separate switch for a **dark theme at night** |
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
| **System** area (right of the settings) | Wi-Fi (name and strength), IP address, version with update state, free memory (internal and PSRAM), uptime, reason for the last restart, memory card, sensors and MQTT; refreshes every 2 seconds |

### Defaults (after a fresh install that erased the flash)

| Setting | Default |
|---|---|
| Brightness | 80 % |
| Dim timeout | 3 minutes |
| Quiet hours (no warnings on the display) | off (with "fixed times" 22:00 to 07:00) |
| Sensor page: tiles per page | 12 |
| Home Assistant (MQTT) | off (topic prefix `wettercube-fusion`) |
| Night mode | off (with "fixed times" 22:00 to 06:00, with "sun" 30 minutes after sunset until sunrise; night brightness 10 %, dark theme off) |
| Pollen warning / DWD warnings | on |
| Pollen threshold | high |
| Hints (rain, frost, UV) | all on |
| Allergens | all eight selected |
| Traffic light | mode temperature, green 15–19 °C, yellow 20–24 °C, red 25–99 °C |
| Biowetter zone | A |

All settings are kept across firmware updates. They are only lost when the entire flash is erased (e.g. web installer or "Erase All Flash"). Tip: first use **Einstellungen herunterladen**; afterwards **Wiederherstellen** brings them back (only the Wi-Fi has to be set up again).

### Quiet hours

Under **Anzeige → Display** you set **quiet hours** during which the display shows no warnings, so nothing blinks or lights up at night: **off**, **fixed times** (from/to, also across midnight) or **same as night mode** (same period as the night, only applies while night mode is on). During quiet hours neither the warning screens (pollen, ventilation) nor the hint tile or the "DWD Warnung" button appear, and nothing blinks. An open warning screen closes when quiet hours begin. If a warning still applies after the quiet hours, it is shown as usual. **Phone notifications (ntfy) keep working**; set their sound on the phone. Below the selection it shows which times apply and whether it is quiet time right now.

### Day and night mode

Under **Anzeige → Display** you choose the night mode: **off**, **fixed times** (from/to) or **after sunset until sunrise**. In sun mode the night starts an adjustable number of minutes after sunset (default 30) and ends an adjustable number of minutes after sunrise (default 0, negative values are possible). The device gets the sun times with the weather data; while they are missing, the fixed times apply. Below the selection it shows which times apply today. At night the display is dimmed to the night brightness and only wakes up with the time of day. With the **night clock** (own switch) the display shows only a large, dimmed clock with date, weather icon and outside temperature at night instead of the main screen; tapping shows the main screen, after 45 seconds without touch the night clock returns, warning screens are not covered. A **separate switch** ("dark theme at night") also switches to the dark theme at night and back to the previous one afterwards; a change by hand during the night stays until the next transition.

### Notification to your phone (ntfy)

**ntfy** is a free service that sends messages to your phone. Setup: install the **ntfy** app (Android or iPhone), tap "+" and enter a **topic**, ideally a long name that cannot be guessed (for example `wettercube-k7x2m9q4`). Enter the same topic in the web UI under **Smart Home → Benachrichtigung aufs Handy**; **Testnachricht senden** checks the path. The topic acts like a password and is **not in the settings backup and not in the log**. For protected topics or your own ntfy server there are the server address and access token (also only on the device). What is switched on under "Das wird gemeldet" gets sent, currently the **sensor limits** and the **airing warning** (titled "Sensor-Alarm: Küche Luftfeuchtigkeit", with value and limit) and, if you like, the **all-clear** when the value is normal again. Per sensor at most one new alarm every 30 minutes reaches the phone. Further messages (for example airing, DWD warnings) will use the same path later.

