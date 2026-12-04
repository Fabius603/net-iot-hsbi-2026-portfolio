# Modul 4 – MQTT im Detail und Integration

Am 27. November 2026 haben Jonas Prijic und ich eine simulierte Kühleinheit
über HTTP und MQTT an Node-RED angebunden. CoAP kam am 29. November dazu,
die drei Bridges am 30. November. Die Versuchsbelege liegen in
[Jonas’ Portfolio][Jonas].

## Lernziele

<a id="lg1"></a>
### LG1 – Protokolle

Explain the MQTT mechanisms — topic hierarchy, QoS levels, retained messages, and the Last Will and Testament — and place MQTT against CoAP and HTTP **on the wire**: what each costs in transport, latency, and security posture. The layer model itself is [Module 1's](../materialien/hsbi-networking-iot-10d/modules/01-foundations-and-masterclass.md) job, not a second lecture here.

**Nachweise** · [HTTP endpoint](#http-endpoint), [Topic plan](#topic-plan), [MQTT experiments](#mqtt-experiments), [CoAP experiment](#coap-experiment), [Protokollvergleich](#study-log).

Beim Vergleich der QoS-Logs am 27.11. wurde mir klar, warum die Bestätigung bei
QoS 2 mehr Pakete braucht: Erst nach `PUBREC` und `PUBREL` kommt `PUBCOMP`.
Beim CoAP-Versuch am 29.11. zeigte der Router-Mitschnitt, wie die UDP-Abfrage
ohne Broker per Weiterleitung zum Laptop gelangt.

<a id="lg2"></a>
### LG2 – Node-RED

Build a command-and-dashboard flow on **your pod's Node-RED on the class cluster**.

**Nachweise** · [HTTP endpoint](#http-endpoint), [Bridges](#bridges), [Sender-Log][Sender-Log].

Als der nächste Messwert nach dem `ON`-Befehl `hvac: ON` enthielt, wurde mir
klar, wie ich einen Schaltbefehl aus Node-RED prüfen kann. Der zurückgemeldete
Zustand zeigt direkt, dass die Simulation den Befehl ausgeführt hat. Die
Temperaturkurve schwankt auch aus anderen Gründen.

<a id="lg3"></a>
### LG3 – Python

Write an event-driven **integration service in Python** on your own machine with `paho-mqtt`, and a small one in **MicroPython on the router** where the service fits.

**Nachweise** · [The sender](#the-sender), [Python-Sender][MQTT-Sender], [Sender-Log][Sender-Log].

Beim Vergleich des Python-Senders mit seinem Log habe ich verstanden, was der
Callback macht. Sobald ein Befehl auf `cold/ac/set` eintrifft, setzt
`on_message` den Kompressor-Zustand, der dann im nächsten Messwert erscheint.
MicroPython auf dem Router blieb offen.

<a id="lg4"></a>
### LG4 – Simulation

**Simulate a device before it exists** — a fake AC unit with a temperature and an on/off HVAC — and then swap the simulation for another publisher without changing a line downstream.

**Nachweise** · [The sender](#the-sender), [CoAP experiment](#coap-experiment).

Als beim Wechsel von HTTP zu MQTT dieselbe Gauge und dasselbe Diagramm
weiterliefen, habe ich verstanden, welchen Teil ich beim Wechsel des Senders
wiederverwenden kann. Der Flow brauchte dafür einen MQTT-Eingang. Ein Austausch
gegen einen anderen Publisher bei identischem MQTT-Topic und JSON-Format wurde
als eigener Versuch bisher nicht belegt.

## The sender

**Lernziele** · [LG3](#lg3), [LG4](#lg4).

Ein Python-Skript simuliert die Temperatur. Die MQTT-Version veröffentlicht alle zwei Sekunden `temp` und `hvac` und schaltet den Kompressor bei einem Befehl auf `cold/ac/set`. Der MQTT-Eingang speist über einen Link dieselbe Anzeige wie der HTTP-Eingang. [HTTP-Sender][HTTP-Sender] · [MQTT-Sender][MQTT-Sender].

## HTTP endpoint

**Lernziele** · [LG1](#lg1), [LG2](#lg2).

`curl` und der Python-Sender schickten JSON per `POST /warehouse/temp`. Node-RED antwortete mit `200 OK` und zeigte die Temperatur an. Der Sender brauchte Host, Port, Pfad, Methode und JSON-Format. Für einen zweiten direkten Empfänger bräuchte er ein zweites Ziel. Beim Neustart des Senders lagen 36 Sekunden zwischen den Messwerten. Ein Versuch mit deaktiviertem HTTP-Flow ist offen. [HTTP-Versuch mit Screenshots][HTTP-Versuch].

Der Start hat länger gedauert. Mit Jonas’ Firmen-VPN war Node-RED vom Laptop aus nicht erreichbar. Nach dem Ausschalten kamen die Ping-Antworten zurück. In Node-RED fehlten zuerst die Dashboard-Nodes für Gauge und Chart. Nach der Installation konnten wir die Werte anzeigen.

## Topic plan

**Lernziel** · [LG1](#lg1).

| Topic | Inhalt | QoS | Retain |
| --- | --- | --- | --- |
| `cold/ac/env` | Temperatur und tatsächlicher Schaltzustand | 0 | aus |
| `cold/ac/set` | Befehl `ON` oder `OFF` | 1 | aus |
| `cold/ac/status` | `online` oder `offline`, einschließlich Last Will | 1 | an |

`cold/ac/#` erfasst den ganzen Zweig. Für regelmäßige Messwerte reicht QoS 0. Ein doppelt empfangener `ON`-Befehl setzt denselben Zustand erneut. Nur der Status bleibt gespeichert. Auf einem gemeinsamen Broker bekäme jeder Pod ein eigenes Präfix, etwa `pod12/`.

## MQTT experiments

**Lernziel** · [LG1](#lg1).

Bei QoS 0 ging nur `PUBLISH` raus, bei QoS 1 kam `PUBACK` nach 3 ms, bei QoS 2 ging der Austausch über `PUBREC` und `PUBREL` bis `PUBCOMP` nach 6 ms. Bei QoS 1 kann ein Client dieselbe Nachricht nach einer unterbrochenen Verbindung erneut senden, wenn ihm das `PUBACK` fehlt. [QoS-Log][QoS].

Ein neuer Subscriber erhielt das gespeicherte `online`, obwohl der Test-Publisher bereits getrennt war. Nach sauberem `DISCONNECT` kam in zwei Läufen innerhalb von je 20 Sekunden kein Will. Beim harten Prozessende erschien `offline` nach rund 10 ms. Für einen stillen WLAN-Ausfall blieb die Messung offen. Bei 10 s Keepalive wäre mit ungefähr 15 s bis zur Erkennung seit dem letzten MQTT-Paket zu rechnen. [Retain- und Will-Log][Will].

## CoAP experiment

**Lernziele** · [LG1](#lg1), [LG4](#lg4).

Im Pod-LAN antwortete `GET /cold/ac/env` direkt mit `2.05 Content`. Für Node-RED leitete der Router `5683/udp` aus dem Nebula-Overlay zum Laptop weiter. MQTT und CoAP lasen denselben simulierten Zustand. Beim Stopp des Brokers lieferte CoAP weiter Werte. Nach dem Ende der CoAP-Abfragen lief MQTT weiter. UDP spart hier den Verbindungsaufbau. Bleibt ein Paket aus, braucht die Anwendung einen Timeout und gegebenenfalls einen erneuten Versuch. [CoAP-Versuch mit Mitschnitt][CoAP].

## Bridges

**Lernziele** · [LG2](#lg2), [LG3](#lg3), [LG4](#lg4).

| Richtung | Was im Versuch passiert ist | Flow |
| --- | --- | --- |
| MQTT → ntfy | Alarm über 25 °C, Entwarnung unter 23 °C. Zustandswechsel statt jeder Messung, mit mindestens 30 s zwischen Sendeversuchen. | [JSON][Bridge1] |
| ntfy → MQTT | Node-RED fragte alle 10 s ab und leitete `AN` und `AUS` als MQTT-Befehle ins Pod-Netz weiter. Der erste Befehl kam im ntfy-Topic nicht an. Beim direkten Senden dorthin reagierte der Sender. | [JSON][Bridge2] |
| HTTP → CoAP | Ein POST wurde pro Schaltbefehl zu einem CoAP-PUT. Bei ausgeschalteter Weiterleitung lief curl nach 15 s in einen Timeout. Mit aktiver Regel kamen `200` und der neue Zustand zurück. | [JSON][Bridge3] |

Ein Timeout im dritten Flow könnte den Ausfall als HTTP-Fehler sichtbar machen. Bei der Alarm-Bridge wäre ein Puffer sinnvoll, falls ntfy ausfällt und die Temperatur bis zur Wiederverbindung schon wieder gesunken ist. [Bridge-Protokoll][Bridges-Log].

## Study log

**Lernziel** · [LG1](#lg1). Das gemeinsame [Lernprotokoll führt Jonas][Lernprotokoll]. Beim Will-Test erklärt das gemeinsame Status-Topic, warum im Dashboard vorübergehend `offline` stand, obwohl die Simulation weiterlief.

HTTP und MQTT liefen in diesem Aufbau über TCP. Der HTTP-Sender wartete jeweils auf die Antwort, wodurch zwischen seinen Werten 2 bis 6 s lagen. MQTT lieferte im Versuch ungefähr alle 2 s. Die Wege und die Senderlogik unterschieden sich, deshalb lässt sich daraus keine allgemeine Protokolllatenz ableiten. CoAP über UDP eignet sich für einen kleinen batteriebetriebenen Sensor mit seltener Kommunikation. Für laufende Telemetrie an mehrere Empfänger passt MQTT besser. Im Labor liefen HTTP, CoAP und MQTT im geschützten Netz ohne eigene Transportverschlüsselung. Für ein reales Lager würde ich HTTPS für die API, DTLS oder OSCORE für CoAP und TLS, Geräteanmeldung und Topic-Rechte für MQTT verwenden.

## Discussion log

- **Jonas, VPN** – Der Router war erreichbar. Für Node-RED haben wir nach dem Abschalten des VPNs den Ping wiederholt.
- **Jonas, Charts** – Wir haben in der Node-RED-Palette nach den Dashboard-Nodes gesucht. Nach der Installation konnten wir die Temperatur als Verlauf anzeigen.

## Reflexion

[Reflexion zu Modul 4](../Reflections/ref04.md).

## Hilfsmittel und KI-Nutzung

KI habe ich beim Formulieren der Texte verwendet.

[Jonas]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/README.md
[HTTP-Sender]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/code/sender_http.py
[MQTT-Sender]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/code/sender_mqtt.py
[Sender-Log]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/evidence/sender-log-2026-11-27.txt
[HTTP-Versuch]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/README.md#http-endpunkt
[QoS]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/evidence/qos-2026-11-27.txt
[Will]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/evidence/retain-will-2026-11-27.txt
[CoAP]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/README.md#coap-experiment
[Bridge1]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/flows/bridge1-mqtt-ntfy.json
[Bridge2]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/flows/bridge2-ntfy-mqtt.json
[Bridge3]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/flows/bridge3-http-coap.json
[Bridges-Log]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/evidence/bridges-2026-11-30.txt
[Lernprotokoll]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/README.md#lernprotokoll
