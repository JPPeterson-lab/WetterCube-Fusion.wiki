# Entwicklung

**Der Quellcode von WetterCube Fusion ist nicht öffentlich.** Dieses Projekt wird in einem privaten Repository entwickelt; hier gibt es die fertige Firmware, die Anleitung, den Änderungsverlauf und die Möglichkeit, Fehler und Wünsche zu melden.

### Firmware installieren

- **Erstinstallation:** Board per USB anschließen und den [Web-Installer](https://jppeterson-lab.github.io/WetterCube-Fusion/) in Chrome oder Edge öffnen. Die Installation löscht den Flash, also auch Einstellungen und WLAN-Daten.
- **Update:** über die Update-Kachel auf dem Gerät (WLAN) oder per Datei: `firmware.bin` aus den [Releases](https://github.com/JPPeterson-lab/WetterCube-Fusion/releases) in der Web-Oberfläche hochladen (Reiter System). Wie das Gerät sich bei Problemen selbst hilft, steht unter [Wiederherstellung](Wiederherstellung).

### Fehler melden und Wünsche äußern

Bitte als [Issue](https://github.com/JPPeterson-lab/WetterCube-Fusion/issues) mit Version, Gerät und möglichst dem Text von `http://wettercube-fusion.local/log`.

### Technik in Kürze

Die Firmware ist reines ESP-IDF 5.5 (ohne Arduino), die Oberfläche nutzt LVGL 8, die Wetterdaten kommen von Open-Meteo und dem DWD. Lizenzen der verwendeten Komponenten: [CREDITS](https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/CREDITS.md).

---

# Development

**The source code of WetterCube Fusion is not public.** The project is developed in a private repository; here you find the ready-made firmware, the guide, the change history and a place to report bugs and wishes.

### Installing the firmware

- **First installation:** connect the board via USB and open the [web installer](https://jppeterson-lab.github.io/WetterCube-Fusion/) in Chrome or Edge. The installation erases the flash, including settings and Wi-Fi data.
- **Update:** with the update tile on the device (Wi-Fi) or from a file: upload `firmware.bin` from the [releases](https://github.com/JPPeterson-lab/WetterCube-Fusion/releases) in the web interface (System tab). How the device helps itself when something goes wrong is described under [Wiederherstellung](Wiederherstellung).

### Reporting bugs and wishes

Please open an [issue](https://github.com/JPPeterson-lab/WetterCube-Fusion/issues) with version, device and ideally the text of `http://wettercube-fusion.local/log`.

### Technology in short

The firmware is pure ESP-IDF 5.5 (no Arduino), the UI uses LVGL 8, weather data comes from Open-Meteo and the DWD. Licences of the components used: [CREDITS](https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/CREDITS.md).
