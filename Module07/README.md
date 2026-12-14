# Modul 7 – IoT-Frameworks: Anforderungen, Geräte und der Quickstart

**14.12.2026 · Aufgaben 1–4 · Stretch (Home Lab) nicht bearbeitet**

Dieses Modul habe ich zusammen mit
[Jonas Prijic](https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio)
bearbeitet. Szenario: Die Stadtwerke Gütersloh wollen dreißig Knoten statt einem,
ohne Abonnement und ohne Cloud. Wir haben daraus Anforderungen abgeleitet. Danach
hat jeder ein Framework auf einem M5StickS3 ausprobiert: Jonas IoTempower, ich
ESPHome. Das Ziel war für beide gleich: Ein Wert geht raus, ein Befehl kommt
rein, und danach ein Update per Funk.

## Lernziele

Aus dem Kursblatt *IoT Frameworks: Demands, Devices and the Quickstart*.

<a id="lg1"></a>
### LG1 – Anforderungen

Derive demands from a fleet case and put a reference next to each.

**Nachweise:** [Aufgabe 1](#aufgabe-1).

Jonas und ich haben zuerst getrennt Anforderungen geschrieben, ich zehn (A–J), und
dann verglichen. Sieben hatten wir beide; im Pod haben wir auf acht zusammengeführt.
Aus dem SciEbo-Dokument der Klasse haben
wir danach zwölf zusammengeführt; meine Anforderung C steht dort wörtlich. In der
[Diskussion](#diskussion-unsere-drei-stärksten) stehen für Nr. 1, 5 und 4 Nutzen,
Kosten und Folgen. Die Kosten stützen sich auf Messungen aus Aufgabe 2, etwa 13,6 s
für ein OTA gegen 40 Minuten mit der Leiter.

<a id="lg2"></a>
### LG2 – Quickstart

Run your own board through a framework quickstart: system, node, serial flash, one OTA.

**Nachweise:** [Aufgabe 2](#aufgabe-2).

Mein StickS3 lief mit ESPHome von der YAML bis zum OTA. Bewiesen hat das OTA die
erste Nachricht nach dem Neustart: Die Uptime fing wieder bei 1 an, und der
Config-Hash war ein anderer.

**Klick-Moment:** `OTA successful` heißt nur, dass der Upload geklappt hat. Erst die
Nachrichten danach zeigen, dass die neue Firmware wirklich läuft.

<a id="lg3"></a>
### LG3 – Vergleich

Compare frameworks - and an AI agent alone - against the same demands, with evidence.

**Nachweise:** [Aufgabe 2](#aufgabe-2), [Aufgabe 3](#aufgabe-3).

ESPHome und Jonas' IoTempower liefen am selben Broker. ESPHome bringt Last Will,
Version und Safe Mode mit, kennt aber den StickS3 nicht. IoTempower kennt das
Board, sendet aber keinen Last Will. In der Agenten-Spalte steht dagegen, was man
selbst verlangen und prüfen muss; die Board-Fakten fürs Display musste auch der
Agent erst aus M5GFX heraussuchen.

**Klick-Moment:** Das Display, das bei IoTempower eine Zeile ist, waren bei mir
70 Zeilen YAML und ein Blick in den Quelltext von M5GFX.

<a id="lg4"></a>
### LG4 – Lücken

Name the gaps your project has to close.

**Nachweise:** [Aufgabe 4](#aufgabe-4).

Die drei Lücken unseres Projekts sind Nr. 5 (Ausfall melden), Nr. 4 (gleicher
Firmware-Stand) und Nr. 12 (Monatsbericht). Alle drei liegen nicht auf dem Gerät,
sondern auf dem Server. Wir würden auf ESPHome setzen und einen Flottenwächter und den
Monatsbericht selbst schreiben.

## Aufbau

| Teil | Wert |
| --- | --- |
| Board | M5StickS3 (ESP32-S3-PICO-1, 8 MB Flash, 8 MB PSRAM), MAC `14:c1:9f:d5:bc:bc` |
| Pod-Router und Broker | `192.168.14.1:1883`, WLAN `iotempire12` |
| Knoten | `pod12-fabius`, IP `192.168.14.21` (DHCP) |
| Framework | ESPHome 2026.11.3 mit ESP-IDF 5.5.6, installiert mit `uv tool install esphome` |
| Konfiguration | [`esphome/pod12-fabius.yaml`](esphome/pod12-fabius.yaml) |
| Zugangsdaten | `esphome/secrets.yaml`, nicht in Git; Vorlage: [`secrets.example.yaml`](esphome/secrets.example.yaml) |
| Belege | Mitschnitte in [`evidence/`](evidence/), Terminal-Screenshots in [`pictures/`](pictures/) |

<a id="aufgabe-1"></a>
## Aufgabe 1 – Die Anforderungen schreiben

**Beweist:** [LG1](#lg1)

Jonas und ich haben die Anforderungen zuerst getrennt aufgeschrieben und dann
verglichen. Seine Liste steht in seinem Portfolio:
[aufgabe-1-anforderungen.md](https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/main/Module07/aufgabe-1-anforderungen.md).
Beide haben wir für den Standardfall der Stadtwerke Gütersloh geschrieben.

### Meine Anforderungen

| Nr. | Was wird bei 30 Geräten schwierig? | Anforderung | Priorität | Referenz |
| --- | --- | --- | --- | --- |
| A | **Zeit** – WLAN, Broker und Topic stehen im Code. Schon eine Änderung bindet den Techniker für 30 × 40 Minuten, also 20 Stunden ohne Fahrzeit. | Einstellungen zentral verteilen und Firmware aus der Ferne aktualisieren. | Must | MQTT Retain, Kursblatt Anhang A „Rollout and OTA“ |
| B | **Personal** – Für Kellerzugang und Schlüssel braucht es zwei Abteilungen. Im Denkmal darf niemand bohren. | Vor der Montage Zugang, Halterung und Reparaturweg pro Standort festlegen. | Must | Standortcheckliste nach dem Stadtwerke-Fall |
| C | **Zeit** – Nur 28 Namen antworten. Klone teilen sich einen Namen und ein Ersatzgerät übernimmt den alten. | Geräte-ID und Messstelle getrennt führen und Doppelbelegungen melden. | Must | MQTT Client-ID und Topic-Hierarchie aus Modul 4 |
| D | **Zeit** – Nach einer Woche offline liefert ein Gerät wieder Zahlen, rechnet aber mit dem alten Grenzwert. | Aktive Konfiguration und Alter der letzten Meldung je Gerät prüfen. | Must | Anhang A „Desired state, observed state, drift“ |
| E | **Personal** – Der frühere Dienstleister kennt das WLAN-Passwort. Ein unkoordinierter Wechsel kann alle Geräte aussperren. | Zugangsdaten außerhalb von Git halten und kontrolliert wechseln können. | Must | Kursbeispiel `system.conf` |
| F | **Geld** – Es gibt kein Abo-Budget. Die Stadt verbietet Cloud-Endpunkte und das Herstellerdashboard läuft nur in der Cloud. | Messwerte und Dashboard vollständig lokal betreiben. | Must | Lokaler MQTT-Broker und Node-RED |
| G | **Know-how** – Beim Modbus-Zähler von 1998 und beim Gateway sind Register, Einheiten und lokale Schnittstelle zu klären. | Beide Quellen in ein gemeinsames Datenformat übersetzen. | Must | Modbus-Registertabelle und Node-RED-Bridge aus Modul 4 als Entwurfsmuster |
| H | **Zeit und Geld** – Im April muss der Oktoberbericht noch erklärbar sein. Fünf Jahre Archiv sind bisher unbeziffert. | Für jeden Monatsbericht Messzeit, Gerät, Firmware und Konfigurationsstand archivieren. | Must | Git-Version und MQTT-Statusmeldung |
| I | **Personal** – Der Techniker geht im Frühjahr in Rente. Danach muss eine Vertretung Geräte austauschen können. | Austausch und Wiederherstellung mit der Vertretung einmal durchspielen. | Should | Anhang A „Recovery ladder“ |
| J | **Geld** – Handyalarm, Foyerkarte und Tourenplanung brauchen Entwicklungszeit und laufende Pflege. | Als ersten Zusatz eine Wartungsliste nach Bezirk erzeugen. | Nice | Node-RED und CSV-Export |

### Vergleich mit Jonas' Liste

| Meine | Jonas | Gemeinsam oder unterschiedlich |
| --- | --- | --- |
| A Ferne Konfiguration und OTA | 2 Änderung per Funk | gleich |
| B Standortcheckliste | – | nur bei mir: Zugang und Montage vorher klären |
| C Geräte-ID und Messstelle getrennt | 1 Eindeutige Identität | gleich; ich trenne zusätzlich Gerät und Messstelle, damit ein Ersatzgerät nicht den alten Namen erbt |
| D Aktive Konfiguration und Alter der Meldung | 3 Ist-Zustand mit Version, 4 Zeitstempel und Last Will | meine D deckt beide teilweise ab |
| E Zugangsdaten außerhalb von Git | 5 Zugangsdaten pro Gerät, Broker-Anmeldung | gleich; Jonas verlangt zusätzlich die Anmeldung am Broker |
| F Lokal betreiben | 6 Lokal, Fernzugriff über Overlay | gleich; Jonas nennt zusätzlich das Overlay |
| G Gemeinsames Datenformat für Zähler und Gateway | 7 Bridge mit Registerkarte und Plausibilität | gleich; Jonas prüft zusätzlich unplausible Werte |
| H Archiv je Monatsbericht | – (bei ihm Satz m, aber keine eigene Anforderung) | nur bei mir |
| I Austausch mit der Vertretung üben | 8 Canary, Rollback, USB | ähnlich; ich setze beim Personal an, Jonas bei der Technik |
| J Wartungsliste nach Bezirk | 9 Alarm aufs Handy | beide „Nice“, aber verschiedene Wünsche |
| – | 10 Batterietaster im Denkmal | nur bei Jonas |

Sieben Anforderungen hatten wir beide, nur anders formuliert. Die Unterschiede
zeigen, wo wir hingeschaut haben: Ich habe stärker an Betrieb und Nachweis gedacht
(Standortcheckliste, Archiv für den Rat, Übung mit der Vertretung), Jonas stärker an
die Technik (Last Will, Broker-Anmeldung, Plausibilitätsprüfung, Overlay).

### Im Pod auf acht zusammengeführt

Im Pod haben wir die Anforderungen auf acht zusammengeführt. Die netten Wünsche
fallen weg, Begründung und Referenz bleiben stehen. Die Tabelle mit Stufe und
Referenz steht bei
[Jonas](https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/main/Module07/aufgabe-1-anforderungen.md#schritt-2--im-pod-auf-acht-zusammengeführt);
daraus ist auch unser Abschnitt für das SciEbo-Dokument entstanden.

| # | Anforderung (kurz) | Stufe | meine |
| --- | --- | --- | --- |
| 1 | Eindeutige Identität, Duplikate erkennen | Must | C |
| 2 | Änderung per Funk statt mit der Leiter | Must | A |
| 3 | Bestätigter Ist-Zustand mit Firmware-Version, Soll und Ist vergleichen | Must | D |
| 4 | Zeitstempel und Lebenszeichen mit Last Will | Must | D |
| 5 | Zugangsdaten pro Gerät, nicht in Git, Broker mit Anmeldung | Must | E |
| 6 | Lokal, ohne Cloud, Fernzugriff über ein Overlay | Must | F |
| 7 | Bridge für Bestandsgeräte mit Registerkarte und Plausibilitätsprüfung | Should | G |
| 8 | Canary, Rollback und USB als Rückweg | Should | I |

Von meinen Anforderungen sind B (Standortcheckliste), H (Archiv je
Monatsbericht) und der Wunsch J nicht unter den acht. H kam über das SciEbo-Dokument als Nr. 12
trotzdem in die Liste der Klasse.

### Die zwölf der Klasse

Im gemeinsamen [SciEbo-Dokument](https://hsbi.sciebo.de/s/LKHSXgT3tYjK56b) hat
jeder Pod Anforderungen eingetragen und mit „x“ markiert, wenn er dieselbe hatte.
Text gesichert in
[evidence/sciebo-framework-demands-2026-12-14.md](evidence/sciebo-framework-demands-2026-12-14.md).
Eine nummerierte Liste gab es dort nicht. Wir haben die 20 Einträge zusammengeführt,
nach Stimmen sortiert und 1–12 nummeriert:

| Nr. | Anforderung der Klasse | x | entspricht meiner |
| --- | --- | --- | --- |
| 1 | Firmware per Funk aktualisieren, auch viele Geräte, ohne Leiter und Kabel | 8 | A |
| 2 | Zugangsdaten nicht in Code und Git, altes WLAN-Passwort wechselbar | 8 | E |
| 3 | Lokal ohne Cloud und Abo, passende Lizenzen | 5 | F |
| 4 | Alle Geräte auf demselben Firmware-Stand | 5 | H (teilweise) |
| 5 | Ausfall automatisch melden, fehlende Geräte sehen | 5 | D (teilweise) |
| 6 | Geräte-ID und Messstelle getrennt, Doppelbelegungen melden | 4 | C (wörtlich) |
| 7 | Verschiedene Quellen in ein gemeinsames Schema übersetzen | 4 | G |
| 8 | Konfiguration (Broker, Topics, Schwellwerte) aus der Ferne ändern | 3 | A |
| 9 | Fernwartung ohne Kellerzugang | 3 | B (teilweise) |
| 10 | Dokumentation, mit der das System ohne den Techniker läuft | 2 | I (teilweise) |
| 11 | Veraltete Messwerte erkennen, auch wenn das Gerät verbunden ist | 1 | D |
| 12 | Monatsbericht für den Stadtrat | 1 | H |

Meine Anforderung C steht wörtlich im Dokument und hat vier Stimmen. Nicht in die
zwölf gekommen ist meine Wartungsliste nach Bezirk (J); sie stand nicht im
Dokument. Die ausführliche Zuordnung mit den Originaleinträgen steht bei
[Jonas](https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/main/Module07/aufgabe-1-anforderungen.md#die-zwölf-der-klasse).
Die zwölf sind die Zeilen der Matrix in [Aufgabe 3](#aufgabe-3).

### Einordnung: Gerät, Server oder Organisation

| Wo es läuft | Nr. |
| --- | --- |
| Auf dem Gerät | 1 Firmware per Funk, 2 Zugangsdaten, 8 Konfiguration aus der Ferne, 9 Fernwartung |
| Auf dem Server | 3 lokal ohne Cloud, 4 gleicher Firmware-Stand, 5 Ausfall melden, 6 Geräte-ID und Messstelle, 7 gemeinsames Schema, 11 veraltete Werte, 12 Monatsbericht |
| Organisatorisch | 10 Dokumentation für die Vertretung |

Einige Punkte haben zwei Seiten: Bei Nr. 2 und Nr. 6 liefert das Gerät die Daten,
aber den Wechsel der Passwörter und die Zuordnung zur Messstelle muss jemand
organisieren. Auffällig ist, dass die meisten Anforderungen auf dem Server liegen.
Genau dort liegen später auch unsere drei Lücken.

### Diskussion: unsere drei stärksten

Ich habe Nr. 1, 5 und 4 der Klasse genommen. Jonas hat in seiner
[Diskussion](https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/main/Module07/aufgabe-1-anforderungen.md#diskussion--unsere-drei-stärksten)
die Pod-Nummern 3, 4 und 1 gewählt, in der Liste der Klasse Nr. 4, 5 und 6. Nr. 4
und 5 stehen also bei uns beiden; statt der Identität (Nr. 6) steht bei mir das OTA.
Die Kosten sind mit dem abgeschätzt, was wir in [Aufgabe 2](#aufgabe-2) gemessen
haben.

**1 – Firmware per Funk**
- *Was bringt sie?* Eine Änderung braucht keine Leiter mehr. Bei 30 Geräten und
  40 Minuten pro Einsatz spart das etwa 20 Stunden pro Änderung, ohne Fahrzeit.
- *Was kostet sie?* Mit einem Framework wenig: Das OTA hat bei mir 13,6 s
  gedauert, einschließlich Build. Der erste Flash bleibt seriell, also einmal mit
  Kabel pro Gerät. Ein Rollout auf alle 30 mit Canary und Rückweg ist nicht
  eingebaut, den müssten wir selbst planen.
- *Was, wenn sie fehlt?* Jede Änderung heißt wieder Kellerschlüssel und Techniker.
  Auch das WLAN-Passwort, das der Dienstleister kennt (Nr. 2), ließe sich nur mit
  30 Besuchen wechseln.

**5 – Ausfall melden**
- *Was bringt sie?* Ein toter Knoten fällt auf, statt dass nur seine Nachrichten
  ausbleiben.
- *Was kostet sie?* Auf dem Gerät nichts extra: ESPHome hat 24 s nach dem
  Ausschalten `status offline` geschickt. Auswerten muss das aber ein Dienst auf dem
  Server, der die Soll-Liste kennt und Alarm gibt. Das ist Programmierarbeit, für die
  wir mit ntfy aus Modul 4 schon einen Baustein haben.
- *Was, wenn sie fehlt?* Dann geht es wie bei Jonas' IoTempower-Knoten: ausgeschaltet,
  und auf dem Broker kam nichts. Bei 30 Knoten merkt niemand, dass nur noch 28
  antworten.

**4 – Gleicher Firmware-Stand**
- *Was bringt sie?* Man sieht, welches Gerät ein Update nicht bekommen hat, und
  kann dem Rat sagen, welche Firmware den Oktober-Bericht erzeugt hat.
- *Was kostet sie?* Die Rohdaten liefert ESPHome schon: Nach dem OTA wechselte der
  Config-Hash von `0x426a0211` auf `0x055a74d3`. Den Soll-Hash pro Gerät
  festzuhalten und alle 30 zu vergleichen, müssen wir selbst schreiben.
- *Was, wenn sie fehlt?* Genau der Fall aus dem Szenario: Ein Knoten ist eine Woche
  offline, kommt mit dem alten Schwellwert zurück, und die Zahlen sehen trotzdem
  richtig aus.

Zwei der drei sind später auch unsere Lücken ([Aufgabe 4](#aufgabe-4)): Das Gerät
liefert die Daten, der Teil auf dem Server fehlt.

<a id="aufgabe-2"></a>
## Aufgabe 2 – Quickstart mit ESPHome

**Beweist:** [LG2](#lg2), [LG3](#lg3)

### Quickstart-Log

| Schritt | Befehl | Ergebnis | Dauer |
| --- | --- | --- | --- |
| Installation | `uv tool install esphome` | `esphome version` → 2026.11.3 | < 1 min |
| Konfiguration prüfen | `esphome config pod12-fabius.yaml` | `Configuration is valid!` | Sekunden |
| Erstes Kompilieren | `esphome compile pod12-fabius.yaml` | `pod12-fabius.bin`, 814 KB, Flash 20,7 %, RAM 30,0 % | **12 min 17 s** |
| Serielles Flashen | `esphome upload pod12-fabius.yaml --device /dev/cu.usbmodem1101` | `Hash of data verified`, Reset per RTS | 7 s |
| Erste Nachricht | `mosquitto_sub -h 192.168.14.1 -t 'pod12-fabius/#' -v` | `pod12-fabius/status online` | direkt nach dem Booten |
| Befehl rein | `mosquitto_pub … -t pod12-fabius/switch/merker/command -m ON` | Board meldet `state ON` zurück | < 1 s |
| OTA | `esphome run pod12-fabius.yaml --device 192.168.14.21 --no-logs` | `OTA successful` | 13,6 s inkl. Build |
| Display nachgerüstet | zweites OTA mit Display-Konfiguration | „Fabius“ steht auf dem Display | |

Das erste Kompilieren war so langsam, weil ESPHome beim ersten Mal das ganze
ESP-IDF 5.5.6 lädt, dazu den Xtensa-Compiler, cmake und ninja. Jeder weitere
Build kam aus dem Cache. Das OTA einschließlich Kompilieren hat danach nur noch
13 Sekunden gedauert.

![Erster Build nach 12:16 min, danach serielles Flashen in 7 s](pictures/01-esphome-build-und-flash-2026-12-14.png)

### Ein Wert raus

Gleich nach dem seriellen Flashen hat der Knoten auf dem Broker veröffentlicht:

```text
pod12-fabius/status online
pod12-fabius/binary_sensor/taste_a/state OFF
pod12-fabius/sensor/wlan-signal/state -9
pod12-fabius/sensor/uptime/state 5
pod12-fabius/sensor/esphome-version/state 2026.11.3 (config hash 0x426a0211, built 2026-12-14 10:02:52 +0100)
pod12-fabius/sensor/ip/state 192.168.14.21
pod12-fabius/switch/merker/state OFF
```

![mosquitto_sub auf pod12-fabius/#: Status, Taste, WLAN-Signal, Uptime, Version und Schalter](pictures/02-broker-pod12-fabius-2026-12-14.png)

Taste A ist `GPIO11`, invertiert und mit Pull-up. Das ist derselbe Pin, den das
Kursblatt in Anhang B für den S3 nennt (`BUTTON_A` 11).

### Ein Befehl rein

Der StickS3 hat keine einfache LED. Darum habe ich als Befehlsziel einen
Template-Schalter `merker` angelegt. Das Board schreibt ins Log, sobald der
Befehl ankommt, und meldet seinen neuen Zustand zurück:

```text
10:19:45  mosquitto_pub -h 192.168.14.1 -t pod12-fabius/switch/merker/command -m ON
pod12-fabius/switch/merker/command ON
pod12-fabius/debug [D][main:135]: Befehl angekommen: merker ON
pod12-fabius/switch/merker/state ON
```

![Befehl ON an merker: Das Board loggt den Befehl und meldet state ON zurück](pictures/03-befehl-merker-2026-12-14.png)

Dass der Befehl angekommen ist, sieht man an `state`, nicht an `command`. Das ist
dieselbe Trennung zwischen Soll und Ist wie bei unserer Anforderung 3. Bei
ESPHome heißen die Topics immer gleich: `…/command` für den Befehl, `…/state` für
die Antwort. Bei Jonas' IoTempower-Display war das anders, dort hört das Gerät auf
das Topic ohne `/set`, und eine Nachricht an `…/set` verschwand ohne Fehler.

### Ein OTA

| Knoten | Änderung | Befehl | Zeit | Erste Nachricht nach dem Neustart |
| --- | --- | --- | --- | --- |
| `pod12-fabius` | Uptime-Intervall 30 s → 10 s | `esphome run pod12-fabius.yaml --device 192.168.14.21 --no-logs` | Start 10:20:01, `OTA successful` 10:20:14 | 10:20:19 `pod12-fabius/sensor/uptime/state 1` |

Die Nachrichten auf dem Broker während des Updates:

```text
10:20:01 pod12-fabius/sensor/uptime/state 155
10:20:01 pod12-fabius/sensor/esphome-version/state 2026.11.3 (config hash 0x426a0211, built 2026-12-14 10:02:52 +0100)
10:20:14 pod12-fabius/status offline
10:20:19 pod12-fabius/status online
10:20:19 pod12-fabius/sensor/uptime/state 1
10:20:19 pod12-fabius/sensor/esphome-version/state 2026.11.3 (config hash 0x055a74d3, built 2026-12-14 10:20:01 +0100)
10:20:25 pod12-fabius/sensor/uptime/state 11
```

![OTA successful nach 13,6 s, danach offline, online, Uptime 1 und neuer Config-Hash](pictures/04-esphome-ota-2026-12-14.png)

Drei Dinge zeigen, dass die neue Firmware läuft: Die Uptime beginnt wieder bei 1,
der Config-Hash hat sich von `0x426a0211` auf `0x055a74d3` geändert, und die
Uptime kommt jetzt alle 10 s statt alle 30 s. `OTA successful` allein hätte nur
bedeutet, dass der Upload geklappt hat. Der Will `offline` kam 5 Sekunden vor
`online`. So lange war der Knoten beim Neustart weg.

### Taste drücken und Stick ausschalten

Mitschnitt: [klicktest-und-ausschalten-2026-12-14.log](evidence/klicktest-und-ausschalten-2026-12-14.log).

Taste A dreimal gedrückt. ESPHome meldet nur die Änderung, keine Wiederholung:

```text
11:06:40 pod12-fabius/binary_sensor/taste_a/state ON
11:06:40 pod12-fabius/binary_sensor/taste_a/state OFF
11:06:42 pod12-fabius/binary_sensor/taste_a/state ON
11:06:43 pod12-fabius/binary_sensor/taste_a/state OFF
11:06:47 pod12-fabius/binary_sensor/taste_a/state ON
11:06:47 pod12-fabius/binary_sensor/taste_a/state OFF
```

Danach Kabel ab und Stick über die Seitentaste ausgeschaltet:

```text
11:08:28 pod12-fabius/sensor/uptime/state 2495
11:08:52 pod12-fabius/status offline
11:09:44 pod12-fabius/status online
11:09:44 pod12-fabius/sensor/uptime/state 5
```

24 s nach der letzten Nachricht hat der Broker den Last Will verschickt. So lange
wartet er bei MQTT etwa das Anderthalbfache des Keepalive-Intervalls. Jonas'
IoTempower-Knoten hat beim selben Test gar nichts gemeldet, weil IoTempower keinen
Last Will setzt.

Komisch war, dass beide Sticks grün weiterblinkten, obwohl das Display aus war.
Vermutlich ist das die Lade-Anzeige des Power-Chips. Geprüft haben wir das nicht.

### Das Display nachgerüstet

ESPHome kennt den StickS3 nicht, er läuft als generischer `esp32-s3-devkitc-1`.
Für das Display musste ich deshalb alles selbst eintragen. Die Werte stammen aus
dem Quelltext von M5GFX, also der Bibliothek, die wir in Modul 5 benutzt haben:

| Teil | Wert |
| --- | --- |
| Panel | ST7789V, 135 × 240, Versatz 52/40, Farben invertiert |
| SPI | SCLK `GPIO40`, MOSI `GPIO39`, CS `GPIO41`, DC `GPIO45`, Reset `GPIO21` |
| Hintergrundlicht | `GPIO38` |
| Spannung fürs Display | über den Power-Chip M5PM1 auf dem internen I²C-Bus (`0x6E`, SDA `GPIO47`, SCL `GPIO48`) |

Der schwierige Teil war die Spannung. Das Display bekommt erst Strom, wenn der
M5PM1 seinen Ausgang GPIO2 einschaltet. Dafür gibt es in ESPHome keine Komponente.
Ich habe die fünf Registerzugriffe aus `sticks3_power_on` in M5GFX
(`board_detect/m5/pmic_ops.hpp`) als `on_boot`-Lambda nachgebaut, mit Priorität
700, damit sie vor dem Display-Treiber laufen. Danach ging das Update per OTA
raus. Der Knoten kam mit `uptime 5` zurück, und auf dem Display stand „Fabius“.

Mit Display wuchs die YAML von 79 auf 149 Zeilen.

| Mein Stick: „Fabius“ per OTA (ESPHome) | Jonas' Stick: „Jonas“ per MQTT (IoTempower) |
| --- | --- |
| ![StickS3 mit ESPHome, groß und mittig steht „Fabius“](pictures/05-display-fabius-2026-12-14.jpg) | ![StickS3 mit IoTempower, oben in der Ecke steht klein „Jonas“](pictures/06-display-jonas-2026-12-14.jpg) |

Bei mir steht der Name fest in der YAML. Ihn zu ändern heißt also, eine neue
Firmware per OTA aufzuspielen. Bei Jonas ist das Display ein MQTT-Gerät: Ein
Text an `pod12-node1/console` erscheint ohne neue Firmware.

### Die Weboberfläche: ESPHome Device Builder

Wir haben alles mit `esphome` im Terminal gemacht. Das Dashboard, das man von
ESPHome kennt, gibt es in Version 2026.11 nicht mehr eingebaut:

```text
$ esphome dashboard .
ERROR The built-in dashboard has been removed from ESPHome. Install and run ESPHome Device Builder instead
```

Der Nachfolger ist ein eigenes Paket. Installiert und gestartet haben wir ihn so:

```bash
uv tool install 'esphome-device-builder[esphome]'
esphome-device-builder --host 127.0.0.1 --port 6052 .
```

Ohne `[esphome]` startet er nicht, er braucht ESPHome in seiner eigenen Umgebung
und bringt dafür ESPHome 2026.12.0b4 mit. Er hat meinen Knoten sofort aus der YAML
erkannt und als online angezeigt. Im Editor sieht man links den Aufbau als
Formular und rechts die YAML. Über „Update“ ginge das OTA mit einem Klick.

| Geräteübersicht | Editor mit der YAML |
| --- | --- |
| ![Device Builder mit der Karte „Pod 12 Fabius“, Status Online](pictures/07-esphome-device-builder-2026-12-14.png) | ![Editor: links Grundkonfiguration und Komponenten, rechts pod12-fabius.yaml mit der PM1-Lambda](pictures/08-esphome-device-builder-editor-2026-12-14.png) |

Zwei Dinge, die uns aufgefallen sind:

- Der Device Builder öffnet neben der Weboberfläche einen zweiten Port, 6055 auf
  allen Netzwerkkarten, für entfernte Builds. Im Pod-Netz sollte man ihn nicht
  dauerhaft laufen lassen.
- Er legt eigene Dateien in den Konfigurationsordner, darunter einen Schlüssel
  (`.device-builder-peer-link-key.bin`). Die haben wir nach dem Test gelöscht und
  `.device-builder*` in die `.gitignore` aufgenommen.

Bei IoTempower ist die Oberfläche ein Menü im Terminal (`iot menu`), siehe
[Jonas' Modul 7](https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/main/Module07/README.md).

### Was ESPHome für mich geschrieben hat

Aus 79 Zeilen YAML hat ESPHome ein ESP-IDF-Projekt erzeugt:
`.esphome/build/pod12-fabius/src/main.cpp` hat 580 Zeilen, dazu kommen 23
Komponenten mit 65 C++-Dateien und etwa 41 000 Zeilen Code. Das hätte ich sonst
selbst schreiben müssen:

- WLAN-Verbindung mit Reconnect und Fallback-Logik
- MQTT-Client mit Reconnect, Birth- und Will-Nachricht (`status online/offline`)
- Home-Assistant-Discovery für jede Entität (`discovery: true`)
- Entprellung der Taste (`delayed_on_off: 10ms`)
- OTA-Server mit Passwort und `safe_mode`: Startet die neue Firmware mehrmals
  nicht, bleibt der Knoten im abgesicherten Modus erreichbar
- Watchdog, mDNS, Logger über MQTT (`pod12-fabius/debug`)
- Version und Config-Hash in einer Nachricht

Selbst entscheiden musste ich: Board und Flash-Größe, den Pin der Taste, das
Topic-Präfix, was „Befehl rein“ auf einem Board ohne LED heißt, und alles rund
um das Display.

### Stolperstellen

- **Erster Build:** 12 Minuten, weil das Framework geladen wird. Im Kurs lohnt es
  sich, `esphome compile` vorher zu Hause einmal laufen zu lassen.
- **Warnung im Log:** `mqtt took a long time for an operation (110 ms), max is 50 ms`.
  Das kam nur beim ersten Verbinden, als alle Discovery-Nachrichten auf einmal
  rausgingen.
- **Display ohne Board-Unterstützung:** Pins, Panel-Versatz und die Spannung über
  den M5PM1 musste ich aus dem M5GFX-Quelltext heraussuchen. Ohne das Einschalten
  über den Power-Chip bleibt das Display dunkel, auch wenn der Treiber richtig
  eingestellt ist.

### Pod-Bericht (eine Minute)

ESPHome lief vom YAML bis zum OTA ohne eine Zeile C++. Das Framework hat WLAN,
MQTT mit Last Will, Discovery, OTA mit Passwort und Safe Mode erzeugt. Das hätten
wir in Modul 5 alles von Hand geschrieben. Das Board selbst kennt es nicht: Für
das Display des StickS3 brauchte ich 70 Zeilen YAML und eine Lambda mit
Registerzugriffen.

<a id="aufgabe-3"></a>
## Aufgabe 3 – Die Frameworks bewerten

**Beweist:** [LG3](#lg3)

Zeilen sind die zwölf Anforderungen der Klasse aus dem SciEbo-Dokument. ✔ erfüllt ·
◐ teilweise · ✘ nein · `?` nicht überprüft. Die IoTempower-Spalte stammt von Jonas'
Knoten. Getestet heißt: mit unseren zwei Sticks am Pod-Broker. Die Agenten-Spalte
begründen wir [unten](#die-spalte-ki-agent-allein).

| # | Anforderung der Klasse | ESPHome | IoTempower | KI-Agent allein |
| --- | --- | --- | --- | --- |
| 1 | Firmware per Funk, viele Geräte | ✔ `esphome run --device 192.168.14.21`, `OTA successful`, 13,6 s; mehrere Geräte nur nacheinander pro YAML, nicht getestet | ✔ `deploy` per OTA, `Authenticating...OK`, 38 s; alle Knoten eines Systems mit `deploy` im Systemordner (`bin/deploy`), mit mehreren Knoten nicht getestet | ◐ ArduinoOTA mit Passwort lässt sich verlangen. Prüfen: erster Flash seriell, dann jedes Gerät einzeln; Rollout auf 30 und Rückweg bei kaputter Firmware muss man selbst bauen |
| 2 | Zugangsdaten nicht in Code und Git, WLAN-Passwort wechselbar | ◐ `!secret` und `secrets.yaml` per `.gitignore`; neues Passwort heißt neues OTA pro Gerät, nicht getestet | ◐ `system.conf` und `key.txt` per `.gitignore`; neues WLAN-Passwort heißt neues `deploy` auf alle Knoten, nicht getestet | ◐ Prompt: Zugangsdaten aus einer Datei außerhalb von Git lesen. Prüfen: Code und Prompt auf Klartext-Passwort durchsuchen; Passwortwechsel heißt neue Firmware pro Gerät |
| 3 | Lokal ohne Cloud und Abo, passende Lizenz | ✔ dasselbe; MIT (Python) und GPLv3 (C++) | ✔ Build, OTA und MQTT nur im Pod-Netz; MIT | ◐ Die Firmware läuft lokal, der Agent selbst meist nicht. Prüfen: keine Cloud-Bibliothek, Lizenz jeder eingebundenen Bibliothek |
| 4 | Alle Geräte auf demselben Firmware-Stand | ◐ `esphome-version/state` mit Config-Hash pro Gerät; ein Vergleich über alle Geräte fehlt | ✘ keine Version in den Nachrichten, der Stand ist von außen nicht zu sehen | ✘ Jeder Prompt erzeugt eigenen Code. Version oder Hash in der Nachricht muss man verlangen; prüfen: dieselbe Meldung auf allen 30 Knoten |
| 5 | Ausfall automatisch melden, fehlende Geräte sehen | ◐ `status offline` 24 s nach dem Ausschalten; den Alarm daraus muss man selbst bauen | ✘ kein Last Will; beim Ausschalten kam nichts auf dem Broker | ◐ Last Will und Keepalive muss man ausdrücklich verlangen. Prüfen: Stick ausschalten, `status offline` auf dem Broker abwarten |
| 6 | Geräte-ID und Messstelle getrennt, Doppelbelegungen melden | ◐ `name:` ist Topic und Hostname, MAC steht in der Discovery; Duplikate `?` | ◐ Ordnername ist Knotenname und Topic (`pod12-node1`), keine Trennung von Messstelle; Duplikate `?` | ◐ Prompt: Geräte-ID aus der MAC, Messstelle aus der Konfiguration. Doppelbelegung erkennt die Firmware allein nicht; prüfen: zwei Boards mit demselben Image |
| 7 | Verschiedene Quellen in ein Schema übersetzen | `?` (`modbus_controller` vorhanden, nicht getestet) | `?` | ◐ Modbus-Code ist schnell geschrieben, die Registerkarte muss man liefern. Prüfen: Werte gegen die Anzeige am Zähler |
| 8 | Konfiguration aus der Ferne ändern | ◐ nur über neue Firmware (OTA) getestet; Werte zur Laufzeit per MQTT `?` | ◐ nur über neue Firmware (`deploy`) getestet; Werte zur Laufzeit per MQTT `?` | ◐ Schwellwert als Retained-Topic verlangbar. Prüfen: Gerät während der Änderung offline nehmen und danach den aktiven Wert abfragen |
| 9 | Fernwartung ohne Kellerzugang | ◐ dasselbe | ◐ OTA im Pod-Netz; von außen nur über ein Overlay (Modul 3), nicht getestet | ◐ dasselbe wie 1; Zugang von außen nur über das Overlay |
| 10 | Dokumentation, die ohne den Techniker trägt | ◐ YAML mit Kommentaren beschreibt das Gerät vollständig; Pflege bleibt bei uns | ◐ `setup.cpp` liest sich wie eine Geräteliste; `README.rst` pro Knoten als Vorlage, Pflege bleibt bei uns | ✘ Dokumentation ist der Prompt-Verlauf; ohne feste Beschreibungsform kann die Vertretung den Knoten kaum nachbauen |
| 11 | Veraltete Messwerte erkennen | ◐ Uptime alle 10 s und Last Will; Zeitstempel nur mit eigener `time:`-Komponente `?` | ◐ Zustand kommt alle 5 s, ein Ausbleiben fällt auf; Zeitstempel in der Nachricht ✘ | ◐ NTP und Zeitstempel verlangbar. Prüfen: Zeitstempel in der Nachricht gegen die Broker-Zeit |
| 12 | Monatsbericht für den Stadtrat | ✘ dasselbe | ✘ keine Aufgabe der Firmware; braucht Server und Speicher | ✘ dasselbe; keine Aufgabe der Firmware |

Lizenz: ESPHome ist für den Python-Teil MIT und für den C++-Teil GPLv3. Liefert
eine Firma Geräte mit ESPHome-Firmware aus, muss sie den Quelltext der Firmware
mitgeben. IoTempower ist MIT, dort reicht der Lizenzhinweis.

### Die Spalte „KI-Agent allein“

Die Spalte steht für einen Prompt pro Knoten: Der Agent schreibt Arduino- oder
ESP-IDF-Code, wir flashen. Als Beleg steht in jeder Zeile, was man verlangen und
was man danach prüfen muss. Bewertet haben wir sie an unserem ESPHome-Lauf, bei dem
Claude Code die YAML geschrieben hat:

- Die Board-Fakten musste der Agent erst heraussuchen. Pins, Panel-Versatz und die
  Einschaltfolge des M5PM1 standen nur im M5GFX-Quelltext. Ohne Framework wäre das
  für jedes Teil so, nicht nur für das Display.
- Eine Aussage war falsch: Zuerst hieß es, das Display bleibe dunkel, weil es keine
  Komponente für den Power-Chip gebe. Mit der Lambda lief es dann doch. Bei 30
  Knoten muss man jede solche Aussage am Gerät prüfen.
- Last Will, Safe Mode und die Versionsmeldung kamen bei ESPHome ohne Nachfrage mit.
  Ein Agent baut sie nur ein, wenn man daran denkt, sie zu verlangen.

Was ein Framework zum Prompt dazugibt: Jeder Knoten entsteht aus derselben
Beschreibung, die Topics folgen einem festen Schema, und Bausteine wie OTA mit Safe
Mode sind schon getestet. Mit einem Prompt pro Knoten entstehen 30 verschiedene
Programme, die man alle einzeln prüfen muss. Der Agent ist am stärksten zusammen mit
dem Framework, so wie bei unserem Display.

**Diskussion „Welche Schicht kauft ihr ein?“** Die Firmware-Schicht, also WLAN,
MQTT und OTA. Den Server-Teil für die Flotte schreiben wir selbst
([Aufgabe 4](#aufgabe-4)).

<a id="aufgabe-4"></a>
## Aufgabe 4 – Eure Lückenliste

**Beweist:** [LG4](#lg4)

Ausgangspunkt ist die Matrix aus [Aufgabe 3](#aufgabe-3). Gesucht sind Anforderungen,
die keine Spalte erfüllt oder nur mit Arbeit, die wir selbst erledigen würden. Wir
haben die drei genommen, die für die Stadtwerke am meisten zählen und bei denen beide
Frameworks am deutlichsten aufhören.

### Die drei Lücken

| Nr. | Anforderung der Klasse | Was die Frameworks liefern | Was fehlt |
| --- | --- | --- | --- |
| 5 | Ausfall automatisch melden, fehlende Geräte sehen (5 x) | ESPHome: `status offline` 24 s nach dem Ausschalten. IoTempower: nichts, der Knoten verstummt nur. | Jemand muss `status` auswerten, gegen die Liste der Soll-Geräte abgleichen und Alarm geben. Ein Gerät, das nie angekommen ist, hat auch keinen Last Will. |
| 4 | Alle Geräte auf demselben Firmware-Stand (5 x) | ESPHome: Version und Config-Hash pro Gerät (`esphome-version/state`). IoTempower: keine Version in den Nachrichten. | Ein Vergleich über alle 30 Geräte: Welches hat den Soll-Stand, welches nicht? Genau der Fall des Knotens, der nach einer Woche mit dem alten Schwellwert zurückkam. |
| 12 | Monatsbericht für den Stadtrat (1 x) | Bei beiden nichts. Firmware veröffentlicht, sie speichert nichts. | Messwerte speichern, pro Monat zusammenfassen und dazuschreiben, welche Firmware sie erzeugt hat. Das ist die Frage des Rats: „Welche Firmware hat den Oktober-Bericht erzeugt?“ |

Bewusst nicht gewählt: Nr. 7 (Modbus und Hersteller-Gateway) ist auch eine Lücke,
aber dafür gibt es schon unsere Bridge aus Modul 6 (`bridge_robust.py`). Nr. 11
(veraltete Messwerte) hängt an derselben Lösung wie Nr. 5 und fällt dort mit ab.

### Das Framework, auf das wir setzen würden

**ESPHome**, weil Last Will, Version mit Config-Hash und Safe Mode eingebaut sind und
damit zwei der drei Lücken schon die Rohdaten haben. Den Preis haben wir gesehen: Der
M5StickS3 wird nicht unterstützt, das Display waren 70 Zeilen YAML, und der C++-Teil
ist GPLv3.

### Was wir selbst schreiben, und was nicht

| Selbst schreiben | Nicht selbst schreiben |
| --- | --- |
| Eine **Soll-Liste** in Git: pro Gerät Name, Messstelle und erwarteter Config-Hash. Daraus ergibt sich auch die Trennung von Geräte-ID und Messstelle (Nr. 6). | WLAN, MQTT mit Reconnect, OTA, Last Will und Versionsmeldung auf dem Gerät: macht ESPHome. |
| Einen **Flottenwächter** auf dem Server (Node-RED oder ein kleines Python-Skript): abonniert `+/status` und `+/sensor/esphome-version/state`, vergleicht mit der Soll-Liste und meldet „offline“, „fehlt“ und „falscher Stand“, etwa über ntfy wie in Modul 4. | Den Broker: Mosquitto auf dem Pod-Router aus Modul 2. |
| Den **Monatsbericht**: Messwerte und Config-Hash speichern (z. B. SQLite), einmal im Monat als Tabelle oder PDF ausgeben. | Dashboard und Automationen: Node-RED oder Home Assistant, das ESPHome per Discovery schon findet. |

## Vorbereitung für die Kursbesprechung

Der [Sprechzettel](sprechzettel.md) fasst Demo, Pod-Bericht, Matrix und Projekt-Kickoff zusammen.

## Reflexion

[Reflexion 7](../Reflections/ref07.md)

## Hilfsmittel und KI-Nutzung

KI habe ich beim Formulieren der Texte verwendet.