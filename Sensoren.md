# Sensoren

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Fusion zeigt zwei Arten von Sensoren an: den **internen Umweltsensor** im Gehäuse und **externe Sensoren im WLAN**, die per MQTT melden (z. B. ESPHome). Welche Sensoren auf dem Display erscheinen, wird in der WebUI unter **`http://wettercube-fusion.local/sensoren`** festgelegt (Karte „Sensoren“ auf der Startseite). Home Assistant ist dafür nicht nötig, nur ein MQTT-Broker.

### Interner Sensor (AHT20 + BMP280)

| | |
|---|---|
| Modul | AHT20 (Temperatur, Feuchte) + BMP280 (Druck) auf einer Platine, 4 Pins: VDD, SDA, GND, SCL |
| Anschluss | I²C-Bus des Boards (auf dem S3-Entwicklungsboard der I²C-Anschluss, SDA 8 / SCL 9), Versorgung 3,3 V |
| Adressen | AHT20 `0x38`, BMP280 `0x77` (oder `0x76`); sie kollidieren nicht mit dem Touch und dem IO-Baustein des Boards |
| Messung | alle 30 Sekunden; der BMP280 misst im Forced Mode, um die Eigenerwärmung klein zu halten |
| Anzeige | wird automatisch erkannt (alle 60 s neu gesucht) und erscheint als „Temperatur“, „Luftfeuchte“, „Luftdruck“ im Raum „Gehaeuse“ |

**Korrektur (Offset):** Im Gehäuse wird der Sensor von Display und Prozessor erwärmt, die Temperatur zeigt dann zu viel und die Feuchte zu wenig an. Pro Sensor lässt sich eine Korrektur eintragen, die zum Messwert addiert wird. Am einfachsten geht es mit **„Abgleich“**: Referenzthermometer ablesen, Wert eintragen, die Fusion berechnet den Offset selbst. Die Feuchte wird nach der Korrektur auf 0–100 % begrenzt.

**Luftdruck:** Der interne Druck wird mit der eingetragenen **Höhe über Meer** auf Meereshöhe umgerechnet, damit er mit Wetterkarten und den Wetterdaten vergleichbar ist.

### Externe Sensoren per MQTT (ESPHome), Schritt für Schritt

**Was ist das?** MQTT ist wie ein **schwarzes Brett im Heimnetz**: Deine Sensoren (z. B. ESPHome) hängen dort ihre Messwerte auf, der WetterCube liest sie ab. Das schwarze Brett (Fachwort „MQTT-Broker“) läuft meist schon in deinem Smart Home, bei Home Assistant als Zusatz **„Mosquitto broker“**. Du brauchst nur dessen **IP-Adresse**. Hast du keine solchen Sensoren, kannst du das ignorieren.

Öffne `http://wettercube-fusion.local/sensoren`. Die Seite führt dich in drei Schritten:

1. **Verbinden:** Trage die IP-Adresse ein (z. B. `192.168.178.20`) und drücke „Verbinden“. Die IP-Adresse findest du im Router unter „Heimnetz“ oder in Home Assistant unter Einstellungen → System → Netzwerk. Ein Zahlenwert klappt zuverlässiger als ein Name. Nur wenn die Zentrale ein Passwort verlangt, klappe „Ist die Zentrale mit Benutzername und Passwort geschützt?“ auf. Die Statuszeile sagt dir in einfachen Worten, ob es geklappt hat: **Verbunden**, **Anmeldung abgelehnt** (Benutzername/Passwort prüfen) oder **Nicht erreichbar** (Adresse und WLAN prüfen).
2. **Sensoren auswählen:** Sobald die Verbindung steht, erscheinen alle Sensoren, die sich im Netz melden (das kann nach dem Verbinden bis zu einer Minute dauern). Haken setzen und „Ausgewählte hinzufügen“ drücken. WLAN-Signal und Laufzeit sind ausgeblendet; „auch technische Werte zeigen“ blendet sie ein.
3. **Das zeigt der WetterCube an:** Hier siehst du die Auswahl mit Namen, Raum und aktuellem Wert. Name und Raum lassen sich ändern, mit dem Haken wird ein Sensor ausgeblendet, mit × entfernt. Mit **Kachel** legst du fest, welche Werte zusammen in einer Kachel erscheinen (siehe unten). Danach „Speichern“. Die Werte erscheinen auf der Sensor-Seite des Displays.

**Werte in einer Kachel zusammenfassen:** Trage bei mehreren Sensoren im Feld **Kachel** denselben Namen ein (z. B. „Wohnzimmer“ für Temperatur, Luftfeuchte und Luftdruck eines Raums), dann zeigt das Display sie zusammen in einer Kachel, jeder Wert mit eigenem Icon und Namen. Bleibt das Feld leer, bekommt der Sensor wie bisher eine eigene Kachel. Zwei Knöpfe sparen Tipparbeit: **Pro Raum zusammenfassen** setzt als Kachel-Namen den Raum (nur wenn der Raum mehrere Sensoren hat), **Alle einzeln anzeigen** leert alle Kachel-Felder. Beim Hinzufügen aus der Suche fasst ein Haken die Werte **desselben Geräts** automatisch zusammen (voreingestellt an, jederzeit änderbar). Die Reihenfolge der Kacheln und der Werte darin richtet sich nach der Reihenfolge der Sensoren (erweiterte Einstellungen).

Icon, Korrektur, Reihenfolge, Abgleich, Höhe und das Hinzufügen von Hand (MQTT-Thema) stehen unter „Erweiterte Einstellungen zeigen“, damit die Seite für Einsteiger übersichtlich bleibt.

**Meldet sich nichts?** ESPHome sendet nur per MQTT, wenn die Konfiguration des Sensors einen Abschnitt `mqtt:` enthält (mit der Adresse der Zentrale). Wer ESPHome ausschließlich über die Home-Assistant-API anbindet, sendet keine MQTT-Werte. Die Discovery meldet sich beim Start des Sensors; dann den Sensor einmal neu starten.

**Passwort:** Es bleibt auf dem Gerät und steht weder im Log noch in der Einstellungssicherung. Empfehlung: einen **eigenen, nur lesenden Zugang** für den WetterCube anlegen (Beispiel unten).

**Wichtig bei ESPHome:** Abweichungen, die im ESPHome-Code per Filter (`offset:`) korrigiert werden, sind in den gesendeten Werten **bereits abgezogen**. Die Korrektur in der Fusion bleibt dann bei **0**, sonst wird doppelt korrigiert. Wert und Rohwert stehen in der Tabelle nebeneinander.

Das Topic eines ESPHome-Sensors lautet im Normalfall `<Knotenname>/sensor/<name>/state` (Nutzlast: die Zahl als Text), die Erreichbarkeit `<Knotenname>/status` (`online`/`offline`). Ein Sensor ohne Meldung seit 15 Minuten oder mit `offline` gilt als nicht verfügbar.

**Beispiel für einen nur lesenden Zugang** (Mosquitto, Datei `acl`):
```
user fusion
topic read homeassistant/sensor/#
topic read +/sensor/#
topic read +/status
```

**Sicherung:** Die Sensorliste und die Broker-Adresse stehen in „Einstellungen sichern“, das Passwort nicht.

### Räume für die Lüften-Ampel

Damit die [Lüften-Ampel](Lueften) einen Raum erkennt, brauchen ein Temperatur- und ein Feuchtesensor denselben **Raum** (Spalte „Raum“). Die Ampel erscheint als Streifen oben auf der Sensor-Seite.

### Grenzwerte und Warnungen

Pro Sensor lässt sich in der Spalte **Warnen unter / über** eine untere und/oder obere Grenze eintragen (zum Beispiel Luftfeuchte über 65 %); leer lassen heißt keine Warnung. Liegt der Wert **mehr als anderthalb Minuten** jenseits der Grenze, beginnt ein Alarm: Die Kachel auf der Sensor-Seite bekommt einen **roten Rand** mit rotem Wert, die **Hinweis-Kachel des Hauptscreens** zeigt den Sensor (Raum, Name, Wert; bei mehreren „+n“) und, wenn ntfy eingerichtet ist, kommt eine **Nachricht aufs Handy** (siehe [Einstellungen](Einstellungen)). Der Alarm endet erst, wenn der Wert um eine kleine Spanne (2 % der Grenze, mindestens 0,3) innerhalb der Grenze liegt, damit er an der Grenze nicht flackert. Schweigt ein Sensor länger als 15 Minuten, gilt sein Alarm nicht mehr. Die Hinweis-Kachel lässt sich unter Anzeige → „Hinweise auf dem Hauptscreen“ abschalten. Das `/log` nennt die Zahl der Grenzwerte und aktiven Alarme.

### Sensor-Seite

Die Seite „Sensoren“ (nach der Luftqualität) zeigt je Kachel entweder einen einzelnen Sensor mit **Icon, Name, Raum, Wert und Statuspunkt** oder, wenn du Sensoren in der WebUI zusammengefasst hast, einen **Kachel-Namen mit einer Zeile je Wert** (Icon, Name, Wert). Der Statuspunkt ist grün, wenn alle Werte der Kachel aktuell sind, rot, wenn mindestens einer offline oder veraltet ist, grau, solange noch nichts empfangen wurde. Bis zu 16 Sensoren passen; ab neun Kacheln werden sie kompakt, Kacheln mit mehreren Werten dürfen höher sein. In der WebUI lässt sich pro Sensor das **Icon** wählen (Thermometer, Luftfeuchte, Luftdruck, Wind, Pollen, UV, Regentropfen, …), sonst wählt die Firmware es nach der Einheit.

**Viele Sensoren: mehrere Seiten.** Passen nicht alle Kacheln (Sensoren und Schalter) auf eine Seite, teilt sich die Sensor-Seite in **Seiten**. Wie viele Kacheln auf eine Seite kommen, stellst du in der Weboberfläche unter **Anzeige → „Sensor-Seite: Kacheln pro Seite“** ein: **12** (kompakt, Standard) oder **8** (größer und besser lesbar). Unten zwischen Home- und Weiter-Taste steht dann **„< 1 / 2 >“**: antippen blättert (nach der letzten Seite wieder zur ersten), ebenso **Wischen nach links oder rechts** auf den Kacheln. Hat ein Sensor auf einer anderen Seite einen Alarm, erscheint ein **roter Punkt** neben der Seitenanzeige. Die Reihenfolge der Kacheln bestimmst du wie bisher in der Weboberfläche, die Schalter-Kacheln stehen hinter den Sensoren.

Der Wind (Open-Meteo) steht nicht auf dieser Seite, sondern im **Wind-Container des Hauptscreens**: Ein **Pfeil dreht sich weich zur Windrichtung** (er zeigt, wohin der Wind weht), daneben stehen Richtung und Geschwindigkeit.

### Schalter-Kacheln

Hinter den Sensor-Kacheln erscheinen auf derselben Seite **Schalter-Kacheln**, mit denen du Geräte im Smart Home schaltest (Licht, Steckdose). Einrichtung und Beispiele: [Home Assistant und Schalter](Home-Assistant).

### Auf dem Display

Die Bildschirme dafür entstehen später in PicoPixel. Passende Icons (Thermometer, Luftfeuchte, Wind, Pollen, Luftdruck, UV und weitere aus den Meteocons, MIT) liegen als PNG im Repository unter `assets/icons/meteocons/`. Die Firmware liefert die sichtbaren Sensoren in der eingestellten Reihenfolge (Raum, Name, Wert, Einheit, online/offline) über `sensorenAnzeige()`.

---

## English

Fusion shows two kinds of sensors: the **internal environment sensor** in the case and **external sensors on Wi-Fi** that report via MQTT (e.g. ESPHome). Which sensors appear on the display is set in the web interface at **`http://wettercube-fusion.local/sensoren`** (card "Sensoren" on the start page). Home Assistant is not required, only an MQTT broker.

### Internal sensor (AHT20 + BMP280)

| | |
|---|---|
| Module | AHT20 (temperature, humidity) + BMP280 (pressure) on one board, 4 pins: VDD, SDA, GND, SCL |
| Connection | the board's I²C bus (on the S3 development board the I²C connector, SDA 8 / SCL 9), 3.3 V supply |
| Addresses | AHT20 `0x38`, BMP280 `0x77` (or `0x76`); they do not collide with the touch controller or the board's IO chip |
| Measurement | every 30 seconds; the BMP280 measures in forced mode to keep self-heating low |
| Display | detected automatically (searched again every 60 s) and shown as "Temperatur", "Luftfeuchte", "Luftdruck" in the room "Gehaeuse" |

**Correction (offset):** Inside the case the sensor is warmed by display and processor, so temperature reads too high and humidity too low. A correction can be entered per sensor and is added to the measured value. The easiest way is **"Abgleich"** (calibrate): read a reference thermometer, enter the value, and the Fusion computes the offset itself. Humidity is limited to 0–100 % after the correction.

**Pressure:** The internal pressure is converted to sea level using the entered **altitude**, so it is comparable with weather maps and the weather data.

### External sensors via MQTT (ESPHome), step by step

**What is it?** MQTT is like a **bulletin board in your home network**: your sensors (e.g. ESPHome) pin their readings there and the WetterCube reads them. The board (technical term "MQTT broker") usually already runs in your smart home, in Home Assistant as the add-on **"Mosquitto broker"**. You only need its **IP address**. If you have no such sensors, just ignore this.

Open `http://wettercube-fusion.local/sensoren`. The page guides you in three steps:

1. **Connect:** enter the IP address (e.g. `192.168.178.20`) and press "Verbinden". Find the IP address in your router under "Heimnetz" (home network) or in Home Assistant under Settings → System → Network. A number is more reliable than a name. Only if the hub asks for a password, open "Ist die Zentrale mit Benutzername und Passwort geschützt?". The status line tells you in plain words whether it worked: **Verbunden** (connected), **Anmeldung abgelehnt** (check user name/password) or **Nicht erreichbar** (check address and WiFi).
2. **Choose sensors:** once connected, all sensors announcing themselves on the network appear (this can take up to a minute). Tick them and press "Ausgewählte hinzufügen". WiFi signal and uptime are hidden; "auch technische Werte zeigen" shows them.
3. **What the WetterCube shows:** the selection with name, room and current value. Name and room can be edited, the tick hides a sensor, × removes it. **Kachel** (tile) decides which values appear together in one tile (see below). Then "Speichern". The values appear on the sensor page of the display.

**Combining values in one tile:** enter the same name in the **Kachel** field of several sensors (e.g. "Wohnzimmer" for the temperature, humidity and pressure of a room) and the display shows them together in one tile, each value with its own icon and name. If the field stays empty, the sensor gets its own tile as before. Two buttons save typing: **Pro Raum zusammenfassen** (combine per room) uses the room as the tile name (only if the room has several sensors), **Alle einzeln anzeigen** (show all separately) clears all tile fields. When adding from the search, a tick combines the values of the **same device** automatically (on by default, can be changed any time). The order of the tiles and of the values inside follows the sensors' order (advanced settings).

Icon, correction, order, calibration, altitude and adding by hand (MQTT topic) are under "Erweiterte Einstellungen zeigen" so the page stays simple for beginners.

**Nothing shows up?** ESPHome only sends via MQTT if the sensor's configuration has a `mqtt:` section (with the hub's address). If ESPHome is connected only through the Home Assistant API, it sends no MQTT values. Discovery is announced when the sensor starts; restart the sensor once.

**Password:** it stays on the device and appears neither in the log nor in the settings backup. Recommendation: create a **separate read-only account** for the WetterCube (example below).

**Important with ESPHome:** deviations that are corrected in the ESPHome code with a filter (`offset:`) are **already subtracted** in the values sent. The correction in the Fusion then stays at **0**, otherwise it is corrected twice. Value and raw value are shown side by side in the table.

The topic of an ESPHome sensor is normally `<node name>/sensor/<name>/state` (payload: the number as text), availability `<node name>/status` (`online`/`offline`). A sensor with no message for 15 minutes or reporting `offline` is treated as unavailable.

**Backup:** the sensor list and the broker address are part of "Einstellungen sichern", the password is not.

### Rooms for the airing traffic light

For the [airing traffic light](Lueften) to recognise a room, a temperature and a humidity sensor need the same **room** (column "Raum"). The traffic light appears as a strip at the top of the sensor page.

### Limits and warnings

In the column **Warnen unter / über** (warn below / above) you can enter a lower and/or upper limit per sensor (for example humidity above 65 %); leaving it empty means no warning. If the value is beyond the limit for **more than a minute and a half**, an alarm starts: the tile on the sensor page gets a **red border** with a red value, the **hint tile of the main screen** shows the sensor (room, name, value; "+n" for several) and, if ntfy is set up, a **message reaches your phone** (see [Einstellungen](Einstellungen)). The alarm only ends when the value is a small margin inside the limit (2 % of the limit, at least 0.3), so it does not flicker at the limit. If a sensor is silent for more than 15 minutes, its alarm no longer applies. The hint tile can be switched off under Anzeige → "Hinweise auf dem Hauptscreen". `/log` shows the number of limits and active alarms.

### Sensor page

The "Sensoren" page (after air quality) shows per tile either a single sensor with **icon, name, room, value and status dot** or, if you combined sensors in the web UI, a **tile name with one row per value** (icon, name, value). The status dot is green when all values of the tile are current, red when at least one is offline or stale, gray while nothing has been received yet. Up to 16 sensors fit; from nine tiles they become compact, tiles with several values may be taller. The web UI lets you pick the **icon** per sensor (thermometer, humidity, pressure, wind, pollen, UV, raindrop, …), otherwise the firmware picks it by unit.

**Many sensors: several pages.** If not all tiles (sensors and switches) fit on one page, the sensor page splits into **pages**. How many tiles go on one page, you set in the web interface under **Anzeige → "Sensor-Seite: Kacheln pro Seite"**: **12** (compact, default) or **8** (larger and easier to read). At the bottom between the home and next buttons you then see **"< 1 / 2 >"**: tapping turns the page (after the last page back to the first), and so does **swiping left or right** on the tiles. If a sensor on another page has an alarm, a **red dot** appears next to the page indicator. You set the order of the tiles in the web interface as before, the switch tiles come after the sensors.

The wind (Open-Meteo) is not on this page but in the **wind container of the main screen**: an **arrow turns smoothly to the wind direction** (it points where the wind blows), with direction and speed next to it.

### Switch tiles

After the sensor tiles, the same page shows **switch tiles** with which you switch devices in your smart home (light, socket). Setup and examples: [Home Assistant and switches](Home-Assistant).

### On the display

The screens for this will be designed in PicoPixel later. Matching icons (thermometer, humidity, wind, pollen, pressure, UV and more from the Meteocons, MIT) are in the repository as PNG under `assets/icons/meteocons/`. The firmware provides the visible sensors in the chosen order (room, name, value, unit, online/offline) through `sensorenAnzeige()`.
