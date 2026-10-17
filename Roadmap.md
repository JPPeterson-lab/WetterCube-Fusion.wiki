# Roadmap

**[Deutsch](#deutsch) · [English](#english)**

<p align="center"><img src="https://raw.githubusercontent.com/JPPeterson-lab/WetterCube-Fusion/main/assets/roadmap.svg" alt="Roadmap 2026–2027: Die WetterCube-Familie" width="100%"></p>

---

## Deutsch

| Quartal | Produkt | Stand | Inhalt |
|---|---|---|---|
| Q1 2026 | **WetterCube** | veröffentlicht | Das erste smarte Wetterdisplay, der Start der Familie (ESP32-C3) |
| Q3 2026 | **WetterCubePlus** | veröffentlicht | DWD-Warnwetter, Pollen, Regenradar, WebUI und Themes (ESP32-S3, 3,5") |
| Q3 2026 | **WetterCubePlus XL** (Fork) | veröffentlicht | Die große Variante auf Basis der WetterCubePlus (ESP32-S3, 7") |
| Q1 2027 | **WetterCube Fusion** | in Entwicklung | 7-Zoll-Touch, Umweltsensoren, Home Assistant, MQTT (ESP32-P4, ESP-IDF) |
| Q3 2027 | **WetterCube Apex** | geplant | Die nächste Stufe der Familie, Details folgen |

**Fusion im Detail** (laut Teaser: größer, besser, interne Umweltsensoren, MQTT ready, inklusive aller WetterCubePlus-Funktionen):
1. **Jetzt:** Übernahme des XL-Stands (Wetter, Pollen/Allergene, Luft, Biowetter, DWD-Warnungen und Warnkarte, WebUI, OTA) in ein reines ESP-IDF-Projekt, neue Oberfläche mit Allergen-Screen. Entwicklungsziel: ESP32-S3.
2. **Erledigt (v0.6.0):** Arduino-ESP32 ist entfernt, die Firmware ist reines ESP-IDF (siehe [Entwicklung](Entwicklung)).
3. **Wenn das Board da ist:** Inbetriebnahme auf dem ESP32-P4 (MIPI-DSI-Display, Touch, WLAN über den ESP32-C6).
4. **Dann:** Umweltsensoren, Home Assistant, MQTT.

---

## English

| Quarter | Product | Status | Content |
|---|---|---|---|
| Q1 2026 | **WetterCube** | released | The first smart weather display, the start of the family (ESP32-C3) |
| Q3 2026 | **WetterCubePlus** | released | DWD severe weather, pollen, rain radar, web UI and themes (ESP32-S3, 3.5") |
| Q3 2026 | **WetterCubePlus XL** (fork) | released | The large variant based on the WetterCubePlus (ESP32-S3, 7") |
| Q1 2027 | **WetterCube Fusion** | in development | 7-inch touch, environment sensors, Home Assistant, MQTT (ESP32-P4, ESP-IDF) |
| Q3 2027 | **WetterCube Apex** | planned | The next step of the family, details to follow |

**Fusion in detail:** (1) now: the XL state taken over into a pure ESP-IDF project with the new UI and an allergen screen, development target ESP32-S3; (2) done (v0.6.0): Arduino-ESP32 removed, pure ESP-IDF; (3) once the board arrives: bring-up on the ESP32-P4; (4) then: environment sensors, Home Assistant, MQTT.
