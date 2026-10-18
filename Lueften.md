# Lüften und Raumklima

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Die **Lüften-Ampel** vergleicht die Luft in deinen Räumen mit der Außenluft und sagt, ob Lüften jetzt sinnvoll ist. Die **Warnung** ist ein eigener Punkt: Bleibt ein Raum länger zu feucht, zeigt das Gerät wie bei der Pollenwarnung einen Warnbildschirm. Beides lässt sich getrennt ein- und ausschalten (Web-Oberfläche → Anzeige → **Lüften und Raumklima**).

### Voraussetzung: Raumsensoren

Jeder Raum braucht einen **Temperatursensor (°C) und einen Feuchtesensor (%) mit demselben Raumnamen** (Seite [Sensoren](Sensoren), Spalte „Raum“; Beispiel: „Küche Temperatur“ und „Küche Luftfeuchtigkeit“, beide mit dem Raum „Küche“). Gezählt werden externe Sensoren (MQTT) mit einem Messwert, der nicht älter als 15 Minuten ist. WLAN-Signal, Akku und Laufzeit werden nicht als Feuchte genommen. Der interne Sensor im Gehäuse zählt nicht, weil ihn das Gerät selbst erwärmt. Bis zu 8 Räume werden berücksichtigt.

### Die Ampel (Streifen oben auf der Sensor-Seite)

| Anzeige | Bedeutung |
|---|---|
| 🟢 **Jetzt lüften** | Mindestens ein Raum ist feucht, die **Außenluft** würde die Raumfeuchte **um mindestens 5 Prozentpunkte senken** (gerechnet wird mit dem Wassergehalt der Außenluft, aufgeheizt auf Raumtemperatur), die Luftqualität ist nicht schlecht und die Pollenbelastung nicht hoch. Bei **Regen** steht „Lüften: Fenster kippen“ |
| 🟡 **Lüften bringt jetzt wenig** | Raum feucht, aber draußen ist es nicht trockener (Regen, Nebel, warme feuchte Luft) |
| 🟡 **Fenster besser geschlossen** | Raumluft ist in Ordnung, draußen aber ungeeignet (Luftqualität schlecht, Pollenbelastung hoch) |
| 🔴 **Lüften nötig, aber draußen ungünstig** | Raum zu feucht, aber draußen ist Lüften gerade ungünstig |
| 🟢 **Raumluft in Ordnung** | Kein Raum ist feucht; der Streifen nennt die höchste Feuchte |
| ⚪ **Lüften: keine Raumdaten** | Kein Raum hat Temperatur- und Feuchtesensor mit gleichem Raumnamen |

**Was der Streifen zeigt:** Hinter der Überschrift steht der **feuchteste Raum mit seiner Luftfeuchte** (zum Beispiel „Küche 61 % feucht“) und der **Wassergehalt der Luft** draußen und drinnen in **g/m3** (Gramm Wasser pro Kubikmeter Luft), zum Beispiel „draußen 8.1, drinnen 10.6 g/m3“. Hinter der Raumfeuchte steht, auf wie viel Prozent sie nach dem Lüften etwa sinkt („danach ca. 55 %“). Ist die Luft draußen absolut trockener, bringt Lüften Feuchte aus dem Raum, auch bei Regen und obwohl die relative Feuchte draußen hoch aussieht (kalte Luft kann wenig Wasser halten). Bei Regen rät der Streifen, das Fenster nur zu kippen.

Rechnerisch: Aus Temperatur und relativer Feuchte wird die **absolute Feuchte** (Gramm Wasser pro m³) und der **Taupunkt** berechnet (Magnus-Formel). Ein Raum zählt als „erhöht“ ab **Grenze − 5 %**, als „hoch“ ab der **Feuchte-Grenze** (Standard 65 %, einstellbar 50 bis 80 %) und als **Schimmelgefahr** ab **Grenze + 10 Punkten**. Draußen sperrt eine **schlechte Luftqualität** (europäischer AQI über 60) und eine **hohe Pollenbelastung** (nach deiner Pollenwarnung und deinen Allergenen) das Lüften.

### Kühllüften im Sommer

Ist kein Raum zu feucht, aber ein Raum **warm** (ab der einstellbaren Raumtemperatur, Standard 24 °C), meldet die Ampel: **„Fenster auf: draußen kühler“** (draußen mindestens 2 °C kühler als der wärmste Raum) oder **„Fenster und Rollläden zu“** (draußen nicht kühler). Sperren Luftqualität oder Pollen das Lüften, gilt „Fenster besser geschlossen“. Ein-/ausschaltbar unter Anzeige → Lüften und Raumklima (Kühllüften).

### Die Warnung

Ist die Warnung eingeschaltet und liegt ein Raum **15 Minuten** über der Feuchte-Grenze (bei Schimmelgefahr schon nach **5 Minuten**), erscheint ein **Warnbildschirm** (petrolblau, blinkend) mit dem Raum, der Feuchte, dem Taupunkt und einem Rat, zum Beispiel „Jetzt lüften: draußen ist es trockener“ oder „Lüften bringt jetzt wenig. Besser heizen oder entfeuchten“. Bis zu drei Räume stehen untereinander. **Antippen bestätigt** die Warnung. Sie kommt einmal je Phase wieder, wenn alle Räume mindestens 20 Minuten in Ordnung waren oder nach 6 Stunden, wenn das Problem bleibt. Die Haltezeit sorgt dafür, dass Duschen und Kochen keinen Alarm auslösen. Ist der Raum wieder in Ordnung, schließt sich der Warnbildschirm von selbst.

**Aufs Handy:** Mit eingerichtetem [ntfy](Einstellungen) und dem Schalter „Lüften-Warnung“ kommt dieselbe Warnung als Nachricht (bei Schimmelgefahr mit hoher Priorität), danach höchstens alle 6 Stunden erneut, und auf Wunsch eine Entwarnung. Die Handy-Meldung gibt es nur bei eingeschalteter Warnung.

---

## English

The **airing traffic light** compares the air in your rooms with the outside air and says whether airing makes sense now. The **warning** is a separate item: if a room stays too humid, the device shows a warning screen like the pollen warning. Both can be switched on and off separately (web interface → Anzeige → **Lüften und Raumklima**).

### Requirement: room sensors

Each room needs a **temperature sensor (°C) and a humidity sensor (%) with the same room name** (page [Sensoren](Sensoren), column "Raum"; example: "Küche Temperatur" and "Küche Luftfeuchtigkeit", both with the room "Küche"). External sensors (MQTT) with a reading not older than 15 minutes count. Wi-Fi signal, battery and uptime are not taken as humidity. The internal sensor in the case does not count because the device warms it itself. Up to 8 rooms are considered.

### The traffic light (strip at the top of the sensor page)

| Display | Meaning |
|---|---|
| 🟢 **Jetzt lüften** (air now) | At least one room is humid, the **outside air** would **lower the room humidity by at least 5 percentage points** (calculated from the water content of the outside air, warmed to room temperature), air quality is not bad and pollen load not high. In **rain** it says "Lüften: Fenster kippen" (air: tilt the window) |
| 🟡 **Lüften bringt jetzt wenig** (airing helps little) | Room humid, but outside is not drier (rain, fog, warm humid air) |
| 🟡 **Fenster besser geschlossen** (better keep windows closed) | Room air is fine, but outside is unsuitable (bad air quality, high pollen load) |
| 🔴 **Lüften nötig, aber draußen ungünstig** (airing needed, but outside unfavorable) | Room too humid, but outside is currently unfavorable for airing |
| 🟢 **Raumluft in Ordnung** (room air fine) | No room is humid; the strip shows the highest humidity |
| ⚪ **Lüften: keine Raumdaten** (no room data) | No room has temperature and humidity sensor with the same room name |

**What the strip shows:** after the heading it shows the **most humid room with its relative humidity** (for example "Küche 61 % feucht") and the **water content of the air** outside and inside in **g/m3** (grams of water per cubic meter of air), for example "draußen 8.1, drinnen 10.6 g/m3". Behind the room humidity it shows to roughly what percentage it falls after airing ("danach ca. 55 %"). If the air outside is absolutely drier, airing removes moisture from the room even in rain and even when the relative humidity outside looks high (cold air holds little water). In rain the strip advises tilting the window only.

How it is calculated: the **absolute humidity** (grams of water per m³) and the **dew point** are computed from temperature and relative humidity (Magnus formula). A room counts as "raised" from **limit − 5 %**, as "high" from the **humidity limit** (default 65 %, adjustable 50 to 80 %) and as **mold risk** from **limit + 10 points**. Outside, **bad air quality** (European AQI above 60) and **high pollen load** (according to your pollen warning and allergens) block airing.

### Cool airing in summer

If no room is too humid but a room is **warm** (from the adjustable room temperature, default 24 °C), the traffic light says **"Fenster auf: draußen kühler"** (windows open: outside at least 2 °C cooler than the warmest room) or **"Fenster und Rollläden zu"** (windows and shutters closed: outside not cooler). If air quality or pollen block airing, "Fenster besser geschlossen" applies. Switchable under Anzeige → Lüften und Raumklima (Kühllüften).

### The warning

With the warning switched on and a room **15 minutes** above the humidity limit (**5 minutes** for mold risk), a **warning screen** (petrol blue, blinking) appears with the room, humidity, dew point and advice such as "Jetzt lüften: draußen ist es trockener" (air now: it is drier outside) or "Lüften bringt jetzt wenig. Besser heizen oder entfeuchten" (airing helps little, better heat or dehumidify). Up to three rooms are listed. **Tapping confirms** the warning. It returns once per phase when all rooms were fine for at least 20 minutes, or after 6 hours if the problem stays. The hold time keeps showering and cooking from triggering an alarm. When the room is fine again, the warning screen closes by itself.

**To your phone:** with [ntfy](Einstellungen) set up and the switch "Lüften-Warnung", the same warning arrives as a message (high priority for mold risk), repeated at most every 6 hours, and an all-clear if you like. The phone message only exists while the warning is switched on.
