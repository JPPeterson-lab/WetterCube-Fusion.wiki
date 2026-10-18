# Roadmap

**[Deutsch](#deutsch) · [English](#english)**

<p align="center"><img src="https://raw.githubusercontent.com/JPPeterson-lab/WetterCube-Fusion/main/assets/roadmap.png" alt="Roadmap 2026–2027: Die WetterCube-Familie" width="100%"></p>

---

## Deutsch

| Quartal | Produkt | Stand | Inhalt |
|---|---|---|---|
| Q1 2026 | **WetterCube** | veröffentlicht | Das erste smarte Wetterdisplay, der Start der Familie (ESP32-C3) |
| Q3 2026 | **WetterCubePlus** | veröffentlicht | DWD-Warnwetter, Pollen, Regenradar, WebUI und Themes (ESP32-S3, 3,5") |
| Q3 2026 | **WetterCubePlus XL** (Fork) | veröffentlicht | Die große Variante auf Basis der WetterCubePlus (ESP32-S3, 7") |
| Q1 2027 | **WetterCube Fusion** | in Entwicklung (v0.9.9-alpha7) | 7-Zoll-Touch, Umweltsensoren, Lüften, Handy-Nachrichten, MQTT, Home Assistant, Schalter-Kacheln (ESP32-P4, ESP-IDF) |
| Q1 2027 | **WetterCube Next** | **Modul zum Fusion**, in Entwicklung | Zusätzliches Modul zum Fusion, parallel zu ihm entwickelt: kleine Zusatzdisplays (ESP32 CYD, 2,8") zeigen Daten der Fusion, ohne MQTT-Broker |
| Q3 2027 | **WetterCube Apex** | geplant | Die nächste Stufe der Familie, Details folgen |

**Fusion im Detail** (laut Teaser: größer, besser, interne Umweltsensoren, MQTT ready, inklusive aller WetterCubePlus-Funktionen):
1. **Erledigt:** Übernahme des XL-Stands (Wetter, Pollen/Allergene, Luft, Biowetter, DWD-Warnungen und Warnkarte, WebUI, OTA) in ein reines ESP-IDF-Projekt (seit v0.6.0 ohne Arduino-ESP32, siehe [Entwicklung](Entwicklung)), neue Oberfläche mit Allergen-Screen.
2. **Erledigt (v0.7 bis v0.9.9-alpha7):** Umweltsensoren (intern und per MQTT), Grenzwerte mit Alarm, Lüften-Ampel mit Feuchte-Warnung, Handy-Nachrichten (ntfy), Nachtmodus nach der Sonne mit Nacht-Uhr, Ruhezeit, Speicherkarte, Rollback und Notfall-App, 32 Wettersymbole, Mondphase und UV-Index, **Home Assistant** (MQTT-Discovery, `/api/status`) und **Schalter-Kacheln** (siehe [Home Assistant und Schalter](Home-Assistant)).
3. **Vorbereitet:** Das ESP32-P4-Board wird das Hauptboard (Board-Schicht, Bau, Notfall-App, animierte Wettersymbole). **Wenn es da ist (in einigen Tagen):** Inbetriebnahme mit MIPI-DSI-Display, Touch, SD-Karte und WLAN über den ESP32-C6. Der S3-Stand bleibt als Sicherung.
4. **Dann:** auf dem P4 weiterentwickeln (mehr Speicher und Rechenleistung), 7-Tage-Vorschau, Ostsee-Seite, weitere Ideen, Weg über Beta zu den Release Candidates.

---

## English

| Quarter | Product | Status | Content |
|---|---|---|---|
| Q1 2026 | **WetterCube** | released | The first smart weather display, the start of the family (ESP32-C3) |
| Q3 2026 | **WetterCubePlus** | released | DWD severe weather, pollen, rain radar, web UI and themes (ESP32-S3, 3.5") |
| Q3 2026 | **WetterCubePlus XL** (fork) | released | The large variant based on the WetterCubePlus (ESP32-S3, 7") |
| Q1 2027 | **WetterCube Fusion** | in development (v0.9.9-alpha7) | 7-inch touch, environment sensors, airing, phone messages, MQTT, Home Assistant, switch tiles (ESP32-P4, ESP-IDF) |
| Q1 2027 | **WetterCube Next** | **module for the Fusion**, in development | Additional module for the Fusion, developed in parallel: small satellite displays (ESP32 CYD, 2.8") show Fusion data, without an MQTT broker |
| Q3 2027 | **WetterCube Apex** | planned | The next step of the family, details to follow |

**Fusion in detail:** (1) done: the XL state taken over into a pure ESP-IDF project with the new UI and an allergen screen (Arduino-ESP32 removed since v0.6.0); (2) done (v0.7 to v0.9.9-alpha7): environment sensors (internal and via MQTT), limits with alarm, airing traffic light with humidity warning, phone messages (ntfy), night mode by the sun with night clock, quiet hours, memory card, rollback and recovery app, 32 weather icons, moon phase and UV index, **Home Assistant** (MQTT discovery, `/api/status`) and **switch tiles**; (3) prepared: the ESP32-P4 board becomes the main board (board layer, build, recovery app, animated weather icons), bring-up in a few days when it arrives, the S3 state stays as a backup; (4) then: continue on the P4, 7-day forecast, further ideas, the way through beta to release candidates.
