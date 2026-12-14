# Modul 5 – Wireless Technologies & ESP-NOW Micro-Networking

Am 4. Dezember 2026 haben Jonas Prijic und ich zwei M5StickS3 über ESP-NOW und MQTT verbunden. Für meine Auswertung nutze ich die Fotos, seriellen Auszüge und Messreihen aus [Jonas’ Versuchsbericht][J]. Die Auswertung vergleicht beide Wege pro Tastendruck.

[Aufgabenblatt](../materialien/hsbi-networking-iot-10d/modules/05-wireless-technologies-and-espnow.md)

## Lernziele

<a id="lg1"></a>
### LG1 – Linkbudget

Place the bands and their costs: 2.4 GHz vs sub-GHz, range, duty cycle, interference.

**Nachweise** · [Linkbudget](#linkbudget) und [Funkwahl](#funkwahl)

Bei einem Prozent Duty Cycle bleiben rechnerisch 36 Sekunden Sendezeit pro Stunde. Die 62,79 dB Reserve nach einem Kilometer helfen beim Empfang, verlängern aber die erlaubte Sendezeit nicht.

<a id="lg2"></a>
### LG2 – Funkwahl

Choose a radio per greenhouse job and defend each choice in one sentence.

**Nachweis** · [Vier Funkentscheidungen](#funkwahl)

Beim Tor ändern sich die Anforderungen je nach Richtung. Für die Rückmeldung „Tor zu“ reicht ein gelegentliches Telegramm. Für die direkte Bedienung würde ich erst die Reaktionszeit am Tor testen.

<a id="lg3"></a>
### LG3 – Direktfunk

Send ESP-NOW frames and name what the stack skipped.

**Nachweise** · [Task 3](#task-3)

Bei Frame 31 lässt sich der Tastendruck auf beiden Sticks wiederfinden. Dafür reicht die MAC-Adresse auf dem gemeinsamen Kanal. Erst für die Weiterleitung an den Broker braucht Stick B eine IP-Verbindung.

<a id="lg4"></a>
### LG4 – Latenz

Bridge ESP-NOW into MQTT and measure the difference against Wi-Fi/MQTT.

**Nachweise** · [Task 2](#task-2) und [Task 4](#task-4)

In der zweiten Reihe liegen die Meldungen desselben Tastendrucks im Median 10,2 ms auseinander. Für vier der 14 Tastendrücke fehlt der direkte Empfang. Diese vier gehen nur in den MQTT-Median ein.

## Study log

### Task 1 – Answer the challenge

**Lernziele** · [LG1](#lg1), [LG2](#lg2)

#### Stichpunkte zu den vier Leitfragen

Leitfragen aus dem Kursblatt zu [#112 LoRa und LoRaWAN](https://www.youtube.com/watch?v=hMOwbNUpDQA) · [#172 ESP-NOW im Vergleich mit LoRa](https://www.youtube.com/watch?v=6NsBN42B80Q)

1. **Was bringt LoRa, was kostet es?** Ein hoher Spreading Factor verbessert die Empfindlichkeit. Das Signal bleibt länger in der Luft, die Datenrate sinkt. Das passt zu kurzen, seltenen Messwerten.
2. **Was sagt das Linkbudget?** Es gibt an, wie viel Dämpfung der Funkweg verträgt, bevor das Signal unter die Empfindlichkeit des Empfängers fällt. Sendeleistung und Antennengewinne erhöhen das Budget, Kabelverluste verringern es. LoRa gewinnt bei der Empfindlichkeit durch die Spreizung. [Semtech](https://www.semtech.com/design-support/faq/faq-lora)
3. **Was fällt bei ESP-NOW weg?** Für den direkten 2,4-GHz-Frame braucht der Sender weder einen Access Point noch einen IP-Verbindungsaufbau. Sender und Empfänger müssen auf demselben Kanal sein. Wenn die Anwendung eine Empfangsbestätigung braucht, muss sie diese selbst vorsehen. [Espressif](https://docs.espressif.com/projects/esp-idf/en/v4.4/esp32/api-reference/network/esp_now.html)
4. **Wofür gehen die rund 155 dB drauf?** Im Modell ist die Freiraumdämpfung der größte Verlust. Im Gewächshaus kommen etwa Abschattung durch Gelände, Bauten oder nasse Pflanzen und mögliche Polarisationsverluste hinzu. Antennengewinne an beiden Enden helfen, Kabel und Stecker kosten etwas Budget.

#### Linkbudget

Mit den Werten aus dem Kursblatt beträgt die maximal zulässige Pfaddämpfung `14 + 2 + 2 − 1 − (−137) = 154 dB`. Das Empfangssignal nach 1 km im Freiraum liegt bei `14 + 2 + 2 − 1 − 91,21 = −74,21 dBm`. Zur Empfindlichkeitsgrenze bleiben `62,79 dB`, also rund `10,4` Distanzverdopplungen bei `6,02 dB` je Verdopplung.

Aus `154 = 32,44 + 20 · log10(868) + 20 · log10(d_km)` folgen rechnerisch rund **1.379 km im Freiraum**. Der Funkweg am Boden hat zusätzliche Verluste durch Hindernisse und eine teilweise verdeckte Fresnelzone. Auch Antennenhöhe und Erdkrümmung begrenzen die Sicht. Die **2–15 km** im Kursblatt sind ein Richtwert für LoRaWAN mit Gateway. Die tatsächliche Reichweite hängt vom Standort ab.

#### Funkwahl

Wi-Fi, BLE und ESP-NOW nutzen hier 2,4 GHz und teilen das Band mit anderen Sendern. LoRaWAN nutzt im Beispiel 868 MHz. Bei gleicher Entfernung ist die Freiraumdämpfung dort rund 8,8 dB geringer als bei 2,4 GHz. Für das Teilband 868,0–868,6 MHz nennt das Kursblatt 1 % Duty Cycle. Die tatsächliche Reichweite, Stromaufnahme und Latenz hängen vom Aufbau ab.

| Job | Funk | Ausschlaggebende Bedingung | Vor Ort offen |
| --- | --- | --- | --- |
| Bodenfeuchte im Tunnel | LoRaWAN | Ein knapper Messwert alle paar Minuten nutzt wenig Airtime und lässt sich aus einem entfernten Tunnel an ein Gateway senden. | Gateway-Empfang im nassen Tunnel und Airtime bei der tatsächlich nötigen Datenrate. |
| Tor am entfernten Ende | ESP-NOW für die Bedienung vor Ort | Ein naher Taster kann den Torcontroller direkt ansprechen. Für die Fernmeldung hatte ich in der Vorbereitung LoRaWAN vorgesehen. | Reichweite bis zum Tor, Rückbestätigung und zulässige Verzögerung. |
| Knopfzellen-Taster | ESP-NOW | Wenige Bytes können direkt zum nahen Empfänger gehen. Der Sender kann zwischen den Betätigungen schlafen. Die 50–100 m aus dem Kursblatt sind eine Testannahme. | Aufwachzeit, Spitzenstrom der Knopfzelle und Empfang am entferntesten Einsatzort. |
| Innentemperatur neben dem Router | 2,4-GHz-Wi-Fi mit MQTT | Bei kurzer Strecke und angenommener Stromversorgung kann der Knoten direkt am vorhandenen Broker publizieren. | Stromversorgung und RSSI am Montagepunkt. |

Alle vier Entscheidungen sind vorläufig. Die Entfernungen, der Strombedarf und die Dämpfung im Gewächshaus sind ungemessen.

<a id="task-2"></a>
## Task 2 – First contact: the screen obeys MQTT

[LG2](#lg2) · [LG4](#lg4)

Mit `screen-mqtt` bekam Stick A die Adresse `192.168.14.16` auf Kanal 1. Der Broker lief auf dem OpenWrt-Router. Mit dem ersten Befehl wurde das [Display grün][Bild]. Der zweite zeigt die Rückmeldung beim Druck auf A.

```sh
mosquitto_pub -h 192.168.14.1 -t stick-a/led/set -m green
mosquitto_sub -h 192.168.14.1 -v -t 'stick-a/button'
# stick-a/button pressed
```

Beim absichtlichen Tippfehler `stick-a/led/sett` endete der Publisher mit Code 0. Der Stick schrieb weiter `[alive]` und änderte die Farbe nicht. Das zusätzliche t fiel erst beim Vergleich mit dem abonnierten Topic auf. Mit der falschen Brokeradresse `192.168.14.99` scheiterte schon der Publisher mit `Error: Bad file descriptor` und Code 1.

<a id="task-3"></a>
## Task 3 – Two boards, one frame

[LG3](#lg3) · [LG4](#lg4)

Beide Sticks liefen auf Kanal 1. Zuerst haben wir den Empfänger B gestartet und seine MAC `AC:27:6E:D2:85:DC` als `PEER_MAC` beim Sender A (`70:04:1D:D5:EA:84`) eingetragen. ESP-NOW schickt den Frame direkt an B, ohne IP, TCP oder Broker. Die serielle Ausgabe nach der Änderung der Sendereihenfolge zeigt denselben Tastendruck auf beiden Seiten (gekürzt aus [Jonas’ Log][J]).

```text
tx  sent #31 pressed=1 -> ESP_OK
tx    delivery ok
rx  recv #31 pressed=1 temp=21.5
rx  [mqtt-in] espnow/button = pressed
```

Die 21,5 °C sind ein Testwert. Für die Fehlersuche haben wir den Rückgabewert und die spätere Zustellmeldung getrennt betrachtet. Bei allen drei Tests blieb der Empfangszähler stehen.

| Absichtlicher Fehler | Ausgabe am Sender | Einordnung |
| --- | --- | --- |
| MAC endet auf DD statt DC | `ESP_OK`, danach `delivery FAIL` | Der Sender hat den Auftrag angenommen. Die Bestätigung vom Ziel blieb aus. |
| Peer auf Kanal 6 bei aktivem Kanal 1 | `ESP_ERR_ESPNOW_ARG`, dazu `Peer channel is not equal to the home channel` | Schon die lokale Peer-Konfiguration passt nicht zum Funkkanal. |
| 300 statt 12 Byte | `ESP_ERR_ESPNOW_ARG`, dazu `Invalid argument!` | Die verwendete Version lehnte die Länge direkt ab. |

### Warum der Bildschirm meistens blau war

Auf dem [Foto mit dem Zähler][Zaehler] ist der Empfänger schon grün. Im ursprünglichen Sketch löste auch ein regelmäßiger Zählerframe mit `pressed=0` diese Farbe aus. Beim Tastendruck konnte MQTT die ganze Fläche blau übermalen. An der Farbe allein ließ sich also kaum erkennen, ob der direkte Tastendruck ankam.

In der geänderten Anzeige steht oben Grün für `pressed=1` und unten Blau für MQTT. Der Zähler aktualisiert nur den Text. Nach 1,5 Sekunden wird die Anzeige wieder schwarz. Zusätzlich sendet A jetzt zuerst per ESP-NOW und wartet auf die Zustellmeldung oder maximal 100 ms, bevor MQTT an die Reihe kommt. Das verändert auch den Zeitvergleich.

<a id="task-4"></a>
## Task 4 – Bridge and measure

[LG4](#lg4)

Auf Stick B war `BRIDGE 1` bereits aktiv. Mit `mosquitto_sub -h 192.168.14.1 -v -t '#'` waren zwei aufeinanderfolgende Frames am Broker zu sehen.

```text
stick-b/espnow {"seq":386,"pressed":0,"celsius":21.5}
stick-b/espnow {"seq":387,"pressed":0,"celsius":21.5}
```

Hier veröffentlicht B die empfangenen Frames. Beim Zeitvergleich sendet A zusätzlich selbst auf `espnow/button`. B abonniert dieses Topic. Blau zeigt damit den zweiten Weg von A über den Broker zu B.

### Auswertung der 25 Tastendrücke

Ein Python-Skript am Laptop hat die beiden seriellen USB-Ausgaben mit derselben Uhr erfasst. Start war die Senderzeile `button: espnow + mqtt`. Die Endpunkte waren `recv #n pressed=1` und `[mqtt-in] espnow/button` am Empfänger. Firmware, Puffer und USB beeinflussen die Zeiten. Der ursprünglich geplante Vergleich per Zeitlupe entfiel.

[Einzelwerte und berechnete Differenzen](evidence/latenzen.csv) · Leere Felder bedeuten fehlenden Empfang. Die Mediane pro Weg berücksichtigen alle jeweils vorhandenen Werte.

| Reihe | ESP-NOW angekommen | Median ESP-NOW | MQTT angekommen | Median MQTT | Median der paarweisen Differenzen (MQTT − ESP-NOW) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original, MQTT zuerst | 4/11 | 31,65 ms | 11/11 | 55,7 ms | 1,45 ms |
| Geänderte Reihenfolge und Anzeige | 10/14 | 80,8 ms | 14/14 | 147,4 ms | 10,2 ms |

Bei Druck 12 der zweiten Reihe kam ESP-NOW nach 14,6 ms und MQTT nach 1.158,4 ms an. Der Abstand betrug 1.143,8 ms. Bei Druck 8 standen beide Zeilen bei 79,7 ms. Für die Frage, wie lange nach der ESP-NOW-Zeile die MQTT-Meldung folgte, vergleiche ich jeweils die beiden Werte derselben Zeile. Die Differenz der getrennten Mediane wäre in Reihe 2 mit 66,6 ms deutlich größer und würde unterschiedliche Gruppen vergleichen.

In beiden Reihen war der WLAN-Schlafmodus am Empfänger noch aktiv. Beim anschließenden Test mit regelmäßigen Zählerframes fehlten zunächst 10 von 96 Frames. Mit `WiFi.setSleep(false)` kamen in zwei Durchgängen 93 von 93 und 94 von 94 an. Ob damit auch alle Tastendrücke ankommen, bleibt offen. Dafür fehlt eine dritte Reihe unter denselben Bedingungen.

## Reflexion

[Was der Zähler über den Tastendruck verrät](../Reflections/ref05.md)

## Hilfsmittel und KI-Nutzung

KI habe ich beim Formulieren der Texte verwendet.

[J]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/84023d0047959c478f694604e5da15c27624ea2b/Module05/README.md
[Bild]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/84023d0047959c478f694604e5da15c27624ea2b/Module05/pictures/03-screen-mqtt-gruen-2026-12-04.jpeg
[Zaehler]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/84023d0047959c478f694604e5da15c27624ea2b/Module05/pictures/05-original-empfaenger-gruen-85-2026-12-04.jpeg
