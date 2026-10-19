# Wiederherstellung

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Wenn das Gerät nicht mehr richtig läuft, ein Update schiefgegangen ist oder jemand beim Update den Strom gezogen hat, hilft die **Notfall-App**. Sie ist ein kleines eigenes Programm in einem geschützten Bereich des Geräts, den ein Update nie überschreibt. Gewählt wird **am Display** mit großen Tasten und einfachen Erklärungen, **ohne Rechner**. Es ändert sich nichts, bevor du es ausgewählt und bestätigt hast.

### Zwei Schutzstufen

1. **Automatisch, ohne dein Zutun:**
   - Ein **Strom-Aus mitten im Update** ist folgenlos: Das Update wird in den *anderen* Speicherplatz geschrieben, die laufende Firmware bleibt unberührt.
   - Eine neue Firmware gilt erst nach **60 Sekunden gesundem Betrieb** als gültig. Startet sie nicht, hängt sie oder wird der Strom gezogen, läuft nach dem nächsten Neustart **automatisch die vorherige Version**. Das Display meldet einmalig „Update zurückgenommen“.
2. **Die Notfall-App** für alles andere. Sie startet nur,
   - wenn **keine gültige Firmware** mehr vorhanden ist (der Bootloader fällt dann von selbst auf sie zurück),
   - wenn du sie **in der Web-Oberfläche** startest (Reiter *System*, Karte *Wiederherstellung*),
   - wenn du beim **Start den Bildschirm berührst** (auf dem Bootscreen steht kurz „Zum Wiederherstellen jetzt den Bildschirm berühren“),
   - wenn du nach **drei Abstürzen in Folge** im Hinweis „Das Gerät stürzt immer wieder ab“ auf *Wiederherstellung öffnen* tippst (der Hinweis fragt nur, er ändert nichts).

### Das Menü am Display

Oben steht, **warum** die Wiederherstellung geöffnet wurde, unten der Zustand (Speicherkarte gefunden? Firmware-Datei geprüft? Sicherung der Einstellungen vorhanden?).

| Taste | Was passiert |
|---|---|
| **Firmware wiederherstellen** | Du wählst die Firmware (Speicherkarte oder aus dem Gerät), sie wird installiert. **Einstellungen, WLAN und Sensoren bleiben erhalten.** |
| **Komplett zurücksetzen** | Neue Firmware **und** Werkszustand: WLAN, Sensoren und alle Einstellungen werden gelöscht. Vorher eine zweite Bestätigung mit Hinweis auf die Sicherung auf der Karte. |
| **Nur Einstellungen löschen** | Die Firmware bleibt, WLAN und alle Einstellungen werden gelöscht. |
| **Normal starten** | Ohne Änderungen die vorhandene Firmware starten. |

**Quellen für die Firmware:**
- **Von der Speicherkarte:** die Datei `notfall/firmware.bin`. Sie wird vor jeder Nutzung geprüft (Firmware-Abbild, richtiger Chip, richtiges Projekt, Länge, SHA-256-Summe). Zeigt die Taste „nicht nutzbar“, steht der Grund darunter.
- **Aus dem Gerät (Platz A/B):** Nach einem Update liegt die vorherige Version noch im anderen Speicherplatz. Sie lässt sich ohne Karte wieder starten.

### So sieht die Notfall-App aus

Die Aufnahmen stammen von der Notfall-App auf dem Gerät (halbe Auflösung); die Angaben zu Versionen und Sicherungen sind Beispieldaten.

<table>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_pruefung.png?raw=true" width="400"><br><sub>Start: prüft Speicherkarte und Firmware</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_start.png?raw=true" width="400"><br><sub>Hauptmenü der Notfall-App</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_quelle_firmware.png?raw=true" width="400"><br><sub>Firmware wählen (Speicherkarte oder Gerät)</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_quelle_komplett.png?raw=true" width="400"><br><sub>Quelle für „Komplett zurücksetzen“</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_bestaetigen_firmware.png?raw=true" width="400"><br><sub>Rückfrage: Firmware wiederherstellen</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_bestaetigen_zuruecksetzen.png?raw=true" width="400"><br><sub>Rückfrage: alles zurücksetzen</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_fortschritt.png?raw=true" width="400"><br><sub>Installation läuft</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_fertig.png?raw=true" width="400"><br><sub>Fertig</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_fehler.png?raw=true" width="400"><br><sub>Fehler (hier: beschädigte Datei)</sub></td>
  </tr>
</table>

### Die Speicherkarte macht es einfach

Mit einer microSD-Karte im Gerät passiert die Vorsorge **von selbst** (siehe [Speicherkarte](Speicherkarte)):
- Nach jedem **gesunden Start** kopiert sich die laufende Firmware als **„letzte gute Version“** nach `notfall/firmware.bin` (nur bei einer neuen Version, im Hintergrund in kleinen Stücken).
- Bei jeder Änderung der Einstellungen wird eine **Sicherung ohne Passwörter** nach `notfall/einstellungen.json` geschrieben. Nach einem Werksreset lässt sie sich in der Web-Oberfläche (*System*, „Einstellungen von der Karte wiederherstellen“) einspielen. WLAN-Zugang und MQTT-Passwort müssen neu eingegeben werden.

Du kannst auch selbst eine `firmware.bin` (aus den Releases) in den Ordner `notfall` der Karte legen.

### Firmware aus einer Datei installieren

Reiter *System*, Karte *Firmware-Update*: eine `firmware.bin` hochladen. Die Datei wird vor dem Schreiben geprüft, die neue Firmware läuft zuerst „auf Probe“ (siehe oben).

### Grenzen

- Ist der **Bootloader** oder die **Partitionstabelle** zerstört (praktisch nur nach einem abgebrochenen USB-Flash), hilft nur der Rechner: [Web-Installer oder `bash build.sh flash`](Updates-OTA).
- Die Notfall-App wird **nur per USB** installiert (Teil des vollständigen Flashens). Geräte mit älterer Partitionierung brauchen einmal ein vollständiges USB-Flashen, die Einstellungen bleiben dabei erhalten.

---

## English

If the device no longer runs properly, an update went wrong, or someone pulled the power during an update, the **recovery app** helps. It is a small program of its own in a protected area of the device that an update never overwrites. You choose **on the display** with big buttons and simple explanations, **without a computer**. Nothing changes before you have selected and confirmed it.

### Two levels of protection

1. **Automatic, without you doing anything:**
   - **Losing power in the middle of an update** is harmless: the update is written to the *other* slot, the running firmware is untouched.
   - A new firmware only counts as valid after **60 seconds of healthy operation**. If it does not start, hangs, or the power is pulled, the **previous version runs automatically** after the next restart. The display shows "Update zurückgenommen" (update rolled back) once.
2. **The recovery app** for everything else. It only starts
   - when **no valid firmware** is left (the bootloader then falls back to it by itself),
   - when you start it **in the web interface** (tab *System*, card *Wiederherstellung*),
   - when you **touch the screen at startup** (the boot screen briefly shows "Zum Wiederherstellen jetzt den Bildschirm berühren"),
   - when, after **three crashes in a row**, you tap *Wiederherstellung öffnen* in the notice "Das Gerät stürzt immer wieder ab" (the notice only asks, it changes nothing).

### The menu on the display

At the top it says **why** the recovery was opened, at the bottom the state (memory card found? firmware file checked? settings backup present?).

| Button | What happens |
|---|---|
| **Firmware wiederherstellen** (restore firmware) | You choose the firmware (memory card or from the device), it is installed. **Settings, WiFi and sensors are kept.** |
| **Komplett zurücksetzen** (reset completely) | New firmware **and** factory state: WiFi, sensors and all settings are deleted. A second confirmation first, with a note about the backup on the card. |
| **Nur Einstellungen löschen** (only delete settings) | The firmware stays, WiFi and all settings are deleted. |
| **Normal starten** (start normally) | Start the existing firmware without changes. |

**Sources for the firmware:**
- **From the memory card:** the file `notfall/firmware.bin`. It is checked before every use (firmware image, correct chip, correct project, length, SHA-256 sum). If a button says "nicht nutzbar" (not usable), the reason is written below it.
- **From the device (slot A/B):** after an update the previous version is still in the other slot. It can be started again without a card.

### What the recovery app looks like

The pictures come from the recovery app on the device (half resolution); version and backup details are sample data.

<table>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_pruefung.png?raw=true" width="400"><br><sub>Start: checks memory card and firmware</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_start.png?raw=true" width="400"><br><sub>Main menu of the recovery app</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_quelle_firmware.png?raw=true" width="400"><br><sub>Choose firmware (memory card or device)</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_quelle_komplett.png?raw=true" width="400"><br><sub>Source for “Komplett zurücksetzen” (full reset)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_bestaetigen_firmware.png?raw=true" width="400"><br><sub>Confirmation: restore firmware</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_bestaetigen_zuruecksetzen.png?raw=true" width="400"><br><sub>Confirmation: reset everything</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_fortschritt.png?raw=true" width="400"><br><sub>Installation in progress</sub></td>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_fertig.png?raw=true" width="400"><br><sub>Done</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/JPPeterson-lab/WetterCube-Fusion/blob/main/assets/screens/notfall_fehler.png?raw=true" width="400"><br><sub>Error (here: damaged file)</sub></td>
  </tr>
</table>

### The memory card makes it easy

With a microSD card in the device the preparation happens **by itself** (see [Memory card](Speicherkarte)):
- After every **healthy start** the running firmware copies itself as the **"last good version"** to `notfall/firmware.bin` (only for a new version, in the background in small pieces).
- Whenever the settings change, a **backup without passwords** is written to `notfall/einstellungen.json`. After a factory reset it can be restored in the web interface (*System*, "Einstellungen von der Karte wiederherstellen"). WiFi access and the MQTT password have to be entered again.

You can also put a `firmware.bin` (from the releases) into the card's `notfall` folder yourself.

### Install firmware from a file

Tab *System*, card *Firmware-Update*: upload a `firmware.bin`. The file is checked before writing, and the new firmware runs "on probation" first (see above).

### Limits

- If the **bootloader** or the **partition table** is destroyed (practically only after an aborted USB flash), only a computer helps: [web installer or `bash build.sh flash`](Updates-OTA).
- The recovery app is installed **via USB only** (part of the full flash). Devices with the older partitioning need one full USB flash, the settings are kept.
