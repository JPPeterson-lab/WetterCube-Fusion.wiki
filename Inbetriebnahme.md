# Inbetriebnahme / Getting started

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

### 1. Firmware aufspielen

> **Nur Waveshare-Boards:** Der Web-Installer und die Firmware sind für das Waveshare ESP32-P4-WIFI6-Touch-LCD-7B und das Waveshare ESP32-S3-Touch-LCD-7B gedacht. Andere Boards werden nicht unterstützt und können Probleme machen.

Die Firmware wird mit dem **Web-Installer** aufgespielt, direkt aus dem Browser und ohne Entwicklungsumgebung:

1. [Web-Installer öffnen](https://jppeterson-lab.github.io/WetterCube-Fusion/) (nur **Google Chrome** oder **Microsoft Edge**, wegen WebSerial).
2. Board per **USB-C-Datenkabel** am Anschluss mit der Beschriftung **UART** („USB TO UART“) verbinden (beim P4- wie beim S3-Board), „Installieren“ wählen und den Anweisungen folgen. Wird das Board nicht erkannt: BOOT-Taste gedrückt halten, während du das Kabel ansteckst oder RESET drückst, dann loslassen.
3. **Achtung:** Die Installation löscht den Flash und damit auch **Einstellungen und WLAN-Passwort**. Wer sie behalten will, sichert vorher in der Web-Oberfläche die Einstellungen (siehe [Einstellungen](Einstellungen)).

Danach läuft alles Weitere per Update über WLAN (kein USB mehr nötig). Der Quellcode ist nicht öffentlich, ein Selbstbau der Firmware ist nicht vorgesehen.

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

### 1. Install the firmware

> **Waveshare boards only:** The web installer and the firmware are meant for the Waveshare ESP32-P4-WIFI6-Touch-LCD-7B and the Waveshare ESP32-S3-Touch-LCD-7B. Other boards are not supported and can cause problems.

The firmware is installed with the **web installer**, straight from the browser and without a development environment:

1. [Open the web installer](https://jppeterson-lab.github.io/WetterCube-Fusion/) (**Google Chrome** or **Microsoft Edge** only, because of WebSerial).
2. Connect the board with a **USB-C data cable** at the port labelled **UART** ("USB TO UART", on the P4 board as on the S3 board), choose "Install" and follow the instructions. If the board is not detected: hold the BOOT button while you plug in the cable or press RESET, then release it.
3. **Careful:** the installation erases the flash, including **settings and the Wi-Fi password**. If you want to keep them, back up your settings in the web interface first (see [Settings](Einstellungen)).

After that, everything else works through updates over Wi-Fi (no more USB needed). The source code is not public; building the firmware yourself is not intended.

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
