# WetterCube Next

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

**WetterCube Next** ist ein zusätzliches Modul zur Fusion, das den Fusion ergänzt und synchron mit ihm entwickelt wird: ein kleines Zusatzdisplay auf Basis eines ESP32 **CYD** („Cheap Yellow Display“, 2,8", 320×240, ESP32-2432S028), das Daten der Fusion anzeigt, etwa im Büro Temperatur und Biowetter, im Schlafzimmer Allergene und Vorhersage. Das Next gehört zum Fusion-Projekt, braucht aber eine laufende Fusion im selben Netz. Status: in Entwicklung (Version 0.1.0-alpha3). Anleitung, Web-Installer und Firmware: **[WetterCube-Next auf GitHub](https://github.com/JPPeterson-lab/WetterCube-Next)** ([Wiki](https://github.com/JPPeterson-lab/WetterCube-Next/wiki)).

### So arbeiten Fusion und Next zusammen

- Die Fusion meldet sich im Netz als mDNS-Dienst `_wettercube._tcp` (Eintrag `api=/api/next`, `v=1`) und liefert unter `/api/next` die Daten als JSON.
- Das Next findet die Fusion von selbst (oder man trägt ihre Adresse ein) und fragt alle 30 Sekunden nach. Hat sich nichts geändert, antwortet die Fusion mit `304` (spart Funk und Strom).
- Es ist **kein MQTT-Broker** nötig.

### `/api/next`

`GET /api/next?b=wetter,vorhersage&e=<etag>`

| Parameter | Bedeutung |
|---|---|
| `b` | Blöcke, durch Komma getrennt; leer = alle |
| `e` | Prüfsumme (`etag`) der letzten Antwort; unverändert → `304 Not Modified` |

Der Kopf der Antwort enthält `nacht` (der Nachtmodus der Fusion gilt gerade, `true` oder `false`), dem das Next folgen kann. Der Block `sensoren` liefert je Sensor `id`, `raum`, `name`, `wert`, `einheit`, `ok`; der Block `bio` enthält zusätzlich `sel` (die vier Kategorien der Kurzübersicht aus den Einstellungen der Fusion). Blöcke: `wetter` (Temperatur, gefühlt, Feuchte, Druck, Wind, WMO-Code und Text, Min/Max, UV, Sonne, Mond), `vorhersage` (4 Zeitpunkte), `pollen` (8 Allergene: jetzt/heute/morgen/übermorgen, Auswahl), `bio` (7 Kategorien × 5 Zeiträume), `luft`, `sensoren` (Raum, Name, Wert, Einheit), `lueften`. Der Kopf enthält `v` (Formatversion), `t` (Zeit), `tz`, `version` und `etag`.

### Einrichtung des Next

Beim ersten Start spannt es das WLAN **WetterCube-Next-Setup** auf (Adresse `192.168.4.1`). Danach stellt man in der Weboberfläche (`http://wettercube-next.local`) ein: Seiten, automatisches Weiterblättern, Helligkeit, Adresse der Fusion, Display (Vorgabe ST7789), Drehen. Antippen des Displays blättert zur nächsten Seite.

---

## English

**WetterCube Next** are small satellite displays for the Fusion: an ESP32 **CYD** ("Cheap Yellow Display", 2.8", 320×240, ESP32-2432S028) shows data from the Fusion, for example temperature and bio-weather in the office, allergens and forecast in the bedroom. Next belongs to the Fusion project but needs a running Fusion in the same network. Status: in development (version 0.1.0-alpha3). Guide, web installer and firmware: **[WetterCube-Next on GitHub](https://github.com/JPPeterson-lab/WetterCube-Next)** ([wiki](https://github.com/JPPeterson-lab/WetterCube-Next/wiki)).

- The Fusion announces itself as the mDNS service `_wettercube._tcp` (entry `api=/api/next`, `v=1`) and delivers the data as JSON under `/api/next`.
- Next finds the Fusion by itself (or you enter its address) and asks every 30 seconds. If nothing changed, the Fusion answers `304`.
- **No MQTT broker** is needed.
- `GET /api/next?b=<blocks>&e=<etag>`; blocks: `wetter`, `vorhersage`, `pollen`, `bio`, `luft`, `sensoren`, `lueften`.
- First start opens the Wi-Fi **WetterCube-Next-Setup** (`192.168.4.1`); settings in the web UI (`http://wettercube-next.local`). Tapping the display turns the page. The response carries `nacht` (the Fusion's night mode currently applies), which the Next can follow. The `sensoren` block carries a sensor `id` (the Next lets you pick which values show up in the tile "Räume"); the `bio` block carries `sel`, the four categories of the Fusion's short overview, which the Next shows as well.
