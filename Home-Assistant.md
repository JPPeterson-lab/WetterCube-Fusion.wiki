# Home Assistant und Schalter

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Der WetterCube Fusion arbeitet mit **Home Assistant** in beide Richtungen zusammen: Er **meldet** seine Werte (Außenwetter, Mond, UV, Luftqualität, Pollen, Lüften, Alarme, interner Sensor) und er **schaltet** Geräte, die du auf dem Display als Kachel anlegst. Beides läuft über deinen **MQTT-Broker** (zum Beispiel das Mosquitto-Add-on von Home Assistant), also über dieselbe Verbindung wie die Sensoren. Es braucht kein Konto und keine Cloud.

### Voraussetzung

- Ein MQTT-Broker im Heimnetz, in Home Assistant mit der **MQTT-Integration** eingebunden.
- Der WetterCube ist mit dem Broker verbunden (Web-Oberfläche → **Sensoren**, Schritt 1 „Verbinden“).

### Home Assistant: Werte des WetterCube

1. Web-Oberfläche → **Smart Home** → Karte **Home Assistant (MQTT)** → **Home Assistant melden** einschalten und speichern.
2. Nach einigen Sekunden steht in Home Assistant unter Einstellungen → Geräte & Dienste → MQTT das Gerät **WetterCube Fusion**. Die Sensoren legt Home Assistant selbst an (MQTT-Discovery), du musst nichts in YAML schreiben. Die Zeile **Stand** in der Karte zeigt, wie weit die Anmeldung ist; **Jetzt neu melden** sendet alles noch einmal.

**Diese Entitäten gibt es:**

| Gruppe | Entitäten |
|---|---|
| Wetter | Außentemperatur, gefühlte Temperatur, Tiefst- und Höchsttemperatur heute, Außenluftfeuchte, Luftdruck, Windgeschwindigkeit, Windrichtung, Wetter (Text), UV-Index jetzt und Tagesmaximum |
| Mond | Mondphase (Text), Mond beleuchtet (%) |
| Luft | Luftqualität (AQI), Feinstaub PM2.5 und PM10, Ozon, Stickstoffdioxid |
| Pollen | stärkste Pollenstufe (0 bis 3) und das Leitallergen |
| Haus | Lüften (Text der Ampel), Lüften empfohlen, Feuchte-Warnung, Sensor-Alarme (Zahl) und Sensor-Alarm (an/aus), DWD-Warnungen (Zahl) |
| Gehäuse | Temperatur, Luftfeuchte und Luftdruck des internen Sensors (nur, wenn er eingebaut ist) |

Der Zustand wird als ein JSON auf das Thema `wettercube-fusion/zustand` gesendet, bei Änderung (höchstens alle 5 Sekunden) und mindestens einmal pro Minute. Das Thema `wettercube-fusion/status` meldet **online** oder **offline** (Letzter Wille des Brokers): Ist der WetterCube aus, zeigt Home Assistant seine Entitäten als „nicht verfügbar“. Das Präfix lässt sich ändern. Sensoren, die der WetterCube per MQTT **liest** (zum Beispiel deine ESPHome-Sensoren), meldet er nicht zurück: Home Assistant kennt sie schon.

**Ausschalten** löscht das Gerät und seine Entitäten wieder aus Home Assistant.

### Ohne MQTT: `/api/status`

Dieselben Werte liefert die Adresse `http://wettercube-fusion.local/api/status` als JSON, zum Beispiel für einen REST-Sensor in Home Assistant:

```yaml
rest:
  - resource: http://wettercube-fusion.local/api/status
    scan_interval: 60
    sensor:
      - name: "WetterCube Außentemperatur"
        value_template: "{{ value_json.temp }}"
        unit_of_measurement: "°C"
```

### Schalter-Kacheln: Geräte vom Display schalten

Auf der **Sensor-Seite** des Displays erscheinen hinter den Sensoren **Schalter-Kacheln** (bis zu 8). Eine Kachel zeigt Name, Raum und einen Schalter mit „An“, „Aus“ oder „?“ (Zustand noch unbekannt). **Antippen schaltet um.** Ein grüner Rand bedeutet „an“.

**Einrichten:** Web-Oberfläche → **Schalter** (Reiter oben).

1. **Geräte aus dem Netz übernehmen:** Home Assistant meldet seine Schalter und Lichter dem Broker (MQTT-Discovery). Sie erscheinen in Schritt 1 mit Haken; **Ausgewählte hinzufügen** übernimmt Befehl-Thema, Zustand-Thema und die Texte für An und Aus.
2. **Von Hand:** unter „Schalter von Hand hinzufügen“ den Namen, das **Befehl-Thema** (dorthin sendet der WetterCube) und optional das **Zustand-Thema** (von dort kommt der Zustand zurück) eintragen, dazu die Texte für „an“ und „aus“ (Standard `ON` und `OFF`).
3. In der Liste (Schritt 2) lassen sich Name und Raum ändern, Kacheln ausblenden und mit **an** und **aus** testen. Unter „Erweiterte Einstellungen“ stehen Themen, Texte, ein JSON-Schlüssel (wenn der Zustand in einer JSON-Meldung steckt) und die Reihenfolge.

Ohne Zustand-Thema merkt sich der WetterCube nur, was er zuletzt gesendet hat. Ist der Broker nicht erreichbar, zeigt die Kachel beim Antippen kurz „kein MQTT“.

**Beispiele:**

| Gerät | Befehl-Thema | Zustand-Thema | An / Aus senden |
|---|---|---|---|
| Tasmota | `cmnd/<name>/POWER` | `stat/<name>/POWER` | `ON` / `OFF` |
| Shelly (MQTT) | `shellies/<id>/relay/0/command` | `shellies/<id>/relay/0` | `on` / `off` |
| ESPHome-Schalter | `<name>/switch/<schalter>/command` | `<name>/switch/<schalter>/state` | `ON` / `OFF` |

Die Schalter stehen in der Einstellungssicherung (Befehle und Themen, kein Passwort).

---

## English

The WetterCube Fusion works with **Home Assistant** in both directions: it **reports** its values (outside weather, moon, UV, air quality, pollen, airing, alarms, internal sensor) and it **switches** devices that you add as tiles on the display. Both run through your **MQTT broker** (for example Home Assistant's Mosquitto add-on), so over the same connection as the sensors. No account and no cloud needed.

### Requirements

- An MQTT broker in your home network, connected to Home Assistant with the **MQTT integration**.
- The WetterCube is connected to the broker (web interface → **Sensoren**, step 1 "Verbinden").

### Home Assistant: values of the WetterCube

1. Web interface → **Smart Home** → card **Home Assistant (MQTT)** → switch on **Home Assistant melden** and save.
2. After a few seconds the device **WetterCube Fusion** appears in Home Assistant under Settings → Devices & services → MQTT. Home Assistant creates the sensors itself (MQTT discovery), you do not have to write any YAML. The line **Stand** (status) in the card shows how far the registration is; **Jetzt neu melden** sends everything again.

**These entities exist:**

| Group | Entities |
|---|---|
| Weather | outside temperature, feels-like temperature, minimum and maximum temperature today, outside humidity, air pressure, wind speed, wind direction, weather (text), UV index now and daily maximum |
| Moon | moon phase (text), moon illuminated (%) |
| Air | air quality (AQI), particulates PM2.5 and PM10, ozone, nitrogen dioxide |
| Pollen | strongest pollen level (0 to 3) and the main allergen |
| House | airing (text of the traffic light), airing recommended, humidity warning, sensor alarms (count) and sensor alarm (on/off), DWD warnings (count) |
| Case | temperature, humidity and air pressure of the internal sensor (only if installed) |

The state is sent as one JSON to the topic `wettercube-fusion/zustand`, on change (at most every 5 seconds) and at least once a minute. The topic `wettercube-fusion/status` reports **online** or **offline** (the broker's last will): when the WetterCube is off, Home Assistant shows its entities as "unavailable". The prefix can be changed. Sensors the WetterCube **reads** over MQTT (for example your ESPHome sensors) are not sent back: Home Assistant knows them already.

**Switching off** removes the device and its entities from Home Assistant again.

### Without MQTT: `/api/status`

The address `http://wettercube-fusion.local/api/status` returns the same values as JSON, for example for a REST sensor in Home Assistant:

```yaml
rest:
  - resource: http://wettercube-fusion.local/api/status
    scan_interval: 60
    sensor:
      - name: "WetterCube outside temperature"
        value_template: "{{ value_json.temp }}"
        unit_of_measurement: "°C"
```

### Switch tiles: switching devices from the display

On the **sensor page** of the display, **switch tiles** (up to 8) appear after the sensors. A tile shows name, room and a switch with "An" (on), "Aus" (off) or "?" (state not known yet). **Tapping toggles it.** A green border means on.

**Setup:** web interface → **Schalter** (tab at the top).

1. **Take devices from the network:** Home Assistant reports its switches and lights to the broker (MQTT discovery). They appear in step 1 with a checkbox; **Ausgewählte hinzufügen** takes over command topic, state topic and the texts for on and off.
2. **By hand:** under "Schalter von Hand hinzufügen" enter the name, the **command topic** (where the WetterCube sends) and optionally the **state topic** (where the state comes back from), plus the texts for "on" and "off" (default `ON` and `OFF`).
3. In the list (step 2) you can change name and room, hide tiles and test with **an** and **aus**. Under "Erweiterte Einstellungen" you find topics, texts, a JSON key (if the state is inside a JSON message) and the order.

Without a state topic the WetterCube only remembers what it sent last. If the broker cannot be reached, the tile briefly shows "kein MQTT" (no MQTT) when tapped.

**Examples:**

| Device | Command topic | State topic | Send on / off |
|---|---|---|---|
| Tasmota | `cmnd/<name>/POWER` | `stat/<name>/POWER` | `ON` / `OFF` |
| Shelly (MQTT) | `shellies/<id>/relay/0/command` | `shellies/<id>/relay/0` | `on` / `off` |
| ESPHome switch | `<name>/switch/<switch>/command` | `<name>/switch/<switch>/state` | `ON` / `OFF` |

The switches are part of the settings backup (commands and topics, no password).
