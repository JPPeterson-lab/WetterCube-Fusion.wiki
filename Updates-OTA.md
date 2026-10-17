# Updates (OTA)

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Das Gerät aktualisiert sich **über WLAN** (OTA, „over the air“), ohne USB-Kabel. Die neue Firmware wird von GitHub Pages geladen.

### Automatische Prüfung und Update-Symbol

- **Zwei Minuten nach dem Start** und danach **alle 6 Stunden** prüft das Gerät, ob eine neuere Version veröffentlicht ist (nach einem Fehler nach 1 Stunde erneut).
- Gibt es eine, erscheint links oben auf dem **Hauptscreen** ein orangefarbenes **Update-Symbol**. Es bleibt, bis aktualisiert wurde.
- Verglichen werden die Versionsnummern: Eine ältere oder gleiche veröffentlichte Version löst nichts aus.

### Update installieren

- **Am Display:** Symbol antippen, Versionen prüfen, **„Jetzt installieren“** wählen. „Später“ schließt das Fenster.
- **Per Browser:** Web-Oberfläche → *Firmware-Update* → „Auf Updates prüfen“ → „Jetzt installieren“.
- Während der Installation zeigt das Display einen **Fortschrittsbalken**. Das Gerät dabei **nicht vom Strom trennen**; es startet danach selbst neu (ca. 1 Minute).
- Das Bild läuft beim Update ruhig weiter (flash-sichere Display-Ansteuerung), das Display zeigt einen Fortschrittsbalken.
- Schlägt das Update fehl (z. B. kein Internet), zeigt das Display kurz den Fehler und das Gerät läuft mit der alten Version weiter.

Einstellungen und WLAN-Daten bleiben bei einem Update erhalten.

### Firmware aus einer Datei und Rollback

- In der Web-Oberfläche (Reiter *System*) lässt sich eine **`firmware.bin` hochladen**, zum Beispiel solange das Repository privat ist und die Update-Prüfung nichts findet. Die Datei wird vor dem Schreiben geprüft.
- Jede neue Firmware läuft zuerst **auf Probe**: Erst nach 60 Sekunden gesundem Betrieb gilt sie als gültig. Startet sie nicht oder wird der Strom gezogen, läuft nach dem nächsten Neustart **automatisch die vorherige Version** („Update zurückgenommen“). Mehr in [Wiederherstellung](Wiederherstellung).

### Hinweise

- GitHub Pages braucht nach einer Veröffentlichung manchmal einige Minuten, bis die neue Firmware ausgeliefert wird. Bei einem Download-Fehler kurz warten und erneut versuchen.
- Das Gerät bietet nur **neuere** Versionen an. Ein Zurück auf eine ältere Version geht nur, indem eine neue, höhere Version mit dem alten Stand veröffentlicht wird.

### Notfall: Firmware per USB neu aufspielen

Startet das Gerät gar nicht mehr (z. B. weil es während eines Updates vom Strom getrennt wurde), kann die Firmware mit dem [Web-Installer](https://jppeterson-lab.github.io/WetterCube-Fusion/) oder per USB (`bash build.sh flash PORT`) neu aufgespielt werden. Die Installation löscht dabei den Flash, also auch Einstellungen und WLAN-Daten.

---

## English

The device updates itself **over Wi-Fi** (OTA, "over the air") without a USB cable. The new firmware is downloaded from GitHub Pages.

### Automatic check and update icon

- **Two minutes after start** and then **every 6 hours** the device checks whether a newer version has been released (after an error it retries after 1 hour).
- If there is one, an orange **update icon** appears at the top left of the **main screen**. It stays until the update has been installed.
- Version numbers are compared: an older or identical published version triggers nothing.

### Installing an update

- **On the display:** tap the icon, check the versions, choose **"Jetzt installieren"** (install now). "Später" (later) closes the window.
- **Via browser:** web interface → *Firmware-Update* → "Auf Updates prüfen" → "Jetzt installieren".
- During installation the display shows a **progress bar**. **Do not disconnect the device from power**; it restarts by itself afterwards (about 1 minute).
- The picture keeps running calmly during the update (flash-safe display driver); the display shows a progress bar.
- If the update fails (e.g. no internet), the display briefly shows the error and the device keeps running the old version.

Settings and Wi-Fi data are kept across an update.

### Firmware from a file and rollback

- In the web interface (tab *System*) a **`firmware.bin` can be uploaded**, for example while the repository is private and the update check finds nothing. The file is checked before writing.
- Every new firmware first runs **on probation**: only after 60 seconds of healthy operation it counts as valid. If it does not start or the power is pulled, the **previous version runs automatically** after the next restart ("Update zurückgenommen"). More in [Recovery](Wiederherstellung).

### Notes

- After a release, GitHub Pages sometimes needs a few minutes to serve the new firmware. On a download error, wait a moment and try again.
- The device only offers **newer** versions. Going back to an older version requires publishing a new, higher version containing the old state.

### Emergency: reinstall the firmware via USB

If the device no longer starts at all (e.g. because it was disconnected from power during an update), the firmware can be reinstalled via USB with the [web installer](https://jppeterson-lab.github.io/WetterCube-Fusion/) or with `bash build.sh flash PORT`. The installation erases the flash, including settings and Wi-Fi data.
