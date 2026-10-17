# Inbetriebnahme / Getting started

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

> **Solange das Repository privat ist**, steht der Web-Installer nicht zur Verfügung: Die Firmware wird dann selbst gebaut und geflasht (siehe [Entwicklung](Entwicklung)). Die Schritte unten gelten, sobald der Web-Installer öffentlich ist.

### 1. Firmware aufspielen

**Variante A: Web-Installer (empfohlen, keine Entwicklungsumgebung nötig)**

1. [Web-Installer öffnen](https://jppeterson-lab.github.io/WetterCube-Fusion/) (nur **Google Chrome** oder **Microsoft Edge**, wegen WebSerial).
2. Board per **USB-C** verbinden, „Installieren“ wählen und den Anweisungen folgen.
3. **Achtung:** Die Installation löscht den Flash und damit auch **Einstellungen und WLAN-Passwort**. Wer sie behalten will, sichert vorher in der Web-Oberfläche die Einstellungen (siehe [Einstellungen](Einstellungen)).

**Variante B: selbst bauen (ESP-IDF)** – siehe [Entwicklung](Entwicklung). Danach läuft alles Weitere per Update über WLAN (kein USB mehr nötig).

### 2. Erstkonfiguration

1. Beim ersten Start (oder wenn das WLAN nicht erreichbar ist) zeigt das Display einen Hinweis und öffnet das WLAN **„WetterCube-Fusion-Setup“**.
2. Mit Handy oder PC verbinden. Der Browser öffnet das Portal automatisch, sonst `http://192.168.4.1` aufrufen.
3. WLAN-Zugangsdaten eingeben.
4. Standort (Stadt) eingeben, **ohne Umlaute** (`Munchen`, `Koln`).
5. DWD-Region / Bundesland wählen (gilt für Pollenflug und Warnungen).
6. Speichern. Das Gerät startet neu und lädt die Daten.

Danach ist das Gerät unter **`http://wettercube-fusion.local`** erreichbar.

### Wenn die WLAN-Verbindung beim Start nicht klappt

Das Gerät versucht es beim Start **zweimal**. Klappt es nicht, zeigt es den Einrichtungsmodus. Die gespeicherten Zugangsdaten bleiben erhalten, und das Gerät versucht danach **regelmäßig automatisch erneut**, sich zu verbinden. Im Zweifel das [`/log`](Diagnose-und-Fehlersuche) lesen (im Einrichtungsmodus unter `http://192.168.4.1/log`).

---

## English

> **While the repository is private** the web installer is not available: build and flash the firmware yourself (see [Development](Entwicklung)). The steps below apply once the web installer is public.

### 1. Install the firmware

**Option A: Web installer (recommended, no development environment needed)**

1. [Open the web installer](https://jppeterson-lab.github.io/WetterCube-Fusion/) (**Google Chrome** or **Microsoft Edge** only, because of WebSerial).
2. Connect the board via **USB-C**, choose "Install" and follow the instructions.
3. **Careful:** the installation erases the flash, including **settings and the Wi-Fi password**. If you want to keep them, back up your settings in the web interface first (see [Settings](Einstellungen)).

**Option B: build it yourself (ESP-IDF)** – see [Development](Entwicklung). After that, everything else works through updates over Wi-Fi (no more USB needed).

### 2. First setup

1. On first start (or if the Wi-Fi is unreachable) the display shows a hint and opens the Wi-Fi **"WetterCube-Fusion-Setup"**.
2. Connect with a phone or PC. The browser opens the portal automatically; otherwise open `http://192.168.4.1`.
3. Enter your Wi-Fi credentials.
4. Enter your location (city) **without umlauts** (`Munchen`, `Koln`).
5. Choose your DWD region / federal state (used for pollen forecast and warnings).
6. Save. The device restarts and loads the data.

Afterwards the device is reachable at **`http://wettercube-fusion.local`**.

### If the Wi-Fi connection fails at startup

At startup the device tries **twice**. If that fails it shows the setup mode. The saved credentials are kept, and the device then **automatically retries regularly**. When in doubt, read [`/log`](Diagnose-und-Fehlersuche) (in setup mode at `http://192.168.4.1/log`).
