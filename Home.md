# WetterCube Fusion Wiki

<p align="center"><img src="https://raw.githubusercontent.com/JPPeterson-lab/WetterCube-Fusion/main/assets/wettercube-fusion-logo.svg" alt="WetterCube Fusion" width="520"></p>

<p align="center"><a href="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/teaser/wettercube-fusion-teaser.mp4"><img src="https://raw.githubusercontent.com/JPPeterson-lab/WetterCube-Fusion/main/assets/teaser/teaser-poster.jpg" alt="Teaser ansehen / watch the teaser" width="360"></a><br><sub>▶ Teaser (30 s): Größer · Besser · Interne Umweltsensoren · MQTT ready · Inkl. aller WetterCubePlus-Funktionen</sub></p>

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

WetterCube Fusion ist die nächste Stufe der WetterCube-Familie: ein großes **7-Zoll-Wetterdisplay**, gebaut **ausschließlich mit ESP-IDF** und zugeschnitten auf das **Waveshare ESP32-P4-WIFI6-Touch-LCD-7B** (1024×600, MIPI-DSI, kapazitiver Touch, WLAN über den ESP32-C6). Es führt den WetterCubePlus XL weiter und bekommt später Umweltsensoren, Home Assistant und MQTT. Wetter, Vorhersage, Pollen und Allergene, Luftqualität, DWD-Warnungen mit Warnkarte, Biowetter, Web-Oberfläche und Update direkt am Gerät. Auf **Deutschland** ausgelegt (DWD-Daten, deutsche Anzeige).

> **Status:** in Entwicklung (Alpha), der Quellcode ist nicht öffentlich. Bis das P4-Board eintrifft, läuft derselbe Code auf dem Waveshare ESP32-S3-Touch-LCD-7B (ebenfalls 1024×600).

| Seite | Inhalt |
|---|---|
| [Roadmap](Roadmap) | Die WetterCube-Familie 2026–2027 |
| [Hardware](Hardware) | Zielboard (P4), Entwicklungsboard (S3), Stromversorgung |
| [Inbetriebnahme](Inbetriebnahme) | Installation, Erstkonfiguration |
| [Einstellungen](Einstellungen) | Web-Oberfläche, Menü am Display, Standardwerte |
| [Screens und Funktionen](Screens-und-Funktionen) | alle Bildschirme (inkl. Allergene), Hinweis-Kachel, Datenquellen |
| [Sensoren](Sensoren) | interner Umweltsensor, ESPHome/MQTT, Korrektur |
| [Home Assistant und Schalter](Home-Assistant) | Werte in Home Assistant, Schalter-Kacheln, `/api/status` |
| [WetterCube Next](WetterCube-Next) | kleine Zusatzdisplays (CYD), Schnittstelle `/api/next` |
| [Lüften und Raumklima](Lueften) | Lüften-Ampel, Taupunkt, Warnung bei zu feuchten Räumen |
| [Speicherkarte](Speicherkarte) | Verlauf der Sensoren und Dauer-Log auf microSD |
| [Wiederherstellung](Wiederherstellung) | Notfall-App: Firmware erneuern, Werksreset, Rollback nach fehlgeschlagenem Update |
| [Updates (OTA)](Updates-OTA) | Update-Symbol, Installieren, Notfall per USB |
| [Diagnose und Fehlersuche](Diagnose-und-Fehlersuche) | das `/log` lesen, typische Probleme |
| [Entwicklung](Entwicklung) | Hinweis zum Quellcode (nicht öffentlich), Fehler melden |

Weiterführend: [README](https://github.com/JPPeterson-lab/WetterCube-Fusion#readme) · [Changelog](https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/CHANGELOG.md) · Vorgänger: [WetterCubePlus XL](https://github.com/JPPeterson-lab/WetterCubePlus-XL) · [WetterCubePlus](https://github.com/JPPeterson-lab/WetterCubePlus) · [WetterCube](https://github.com/JPPeterson-lab/WetterCube)

---

## English

WetterCube Fusion is the next step of the WetterCube family: a large **7-inch weather display**, built **exclusively with ESP-IDF** and tailored to the **Waveshare ESP32-P4-WIFI6-Touch-LCD-7B** (1024×600, MIPI-DSI, capacitive touch, Wi-Fi through the ESP32-C6). It continues the WetterCubePlus XL and will later get environment sensors, Home Assistant and MQTT. Weather, forecast, pollen and allergens, air quality, DWD warnings with a warning map, Biowetter, a web interface and on-device updates. Designed for **Germany** (DWD data, German display language).

> **Status:** in development (alpha), the source code is not public. Until the P4 board arrives, the same code runs on the Waveshare ESP32-S3-Touch-LCD-7B (also 1024×600).

| Page | Content |
|---|---|
| [Roadmap](Roadmap) | The WetterCube family 2026–2027 |
| [Hardware](Hardware) | target board (P4), development board (S3), power supply |
| [Getting started](Inbetriebnahme) | installation, first setup |
| [Settings](Einstellungen) | web interface, on-device menu, defaults |
| [Screens and features](Screens-und-Funktionen) | all screens (incl. allergens), hint tile, data sources |
| [Sensors](Sensoren) | internal environment sensor, ESPHome/MQTT, correction |
| [Home Assistant and switches](Home-Assistant) | values in Home Assistant, switch tiles, `/api/status` |
| [Airing and room climate](Lueften) | airing traffic light, dew point, warning for rooms that are too humid |
| [Memory card](Speicherkarte) | sensor history and permanent log on microSD |
| [Recovery](Wiederherstellung) | recovery app: renew firmware, factory reset, rollback after a failed update |
| [Updates (OTA)](Updates-OTA) | update icon, installing, emergency via USB |
| [Diagnostics and troubleshooting](Diagnose-und-Fehlersuche) | reading `/log`, common problems |
| [Development](Entwicklung) | note on the source code (not public), reporting bugs |

More: [README](https://github.com/JPPeterson-lab/WetterCube-Fusion#readme) · [Changelog](https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/CHANGELOG.en.md)
