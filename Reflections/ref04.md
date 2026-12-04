# Reflexion 4 – MQTT im Detail und Integration

## Take-away

**What do you want to remember? What would be your advice to your past self?**

Ich würde am Anfang kurz prüfen, ob Node-RED mit der aktuellen VPN-Verbindung erreichbar ist und ob die Dashboard-Nodes schon da sind. Beides hat uns Zeit gekostet. Beim nächsten Dashboard würde ich auch anzeigen, wie alt der letzte Messwert und der Verbindungsstatus sind. Im Retain-Test bekam ein neuer Subscriber sofort `online`, obwohl der Test-Publisher bereits getrennt war.

## What was good?

**Which measurement, circuit, or explanation worked well — and why?**

Die Rückmeldung über `hvac` hat den Schaltversuch nachvollziehbar gemacht. Nach `ON` stand im nächsten Messwert `hvac: ON`. Die Temperatur schwankte auch durch die Simulation. Am Schaltzustand konnte man direkt sehen, dass der Befehl ausgeführt wurde. [Sender-Log][Sender-Log].

## What was difficult?

**Where did you struggle? What was the root cause?**

Es hat eine Weile gedauert, bis Jonas das Firmen-VPN ausgeschaltet hatte. Wir kamen bis zum Router, aber Ping und HTTP zu Node-RED liefen in den Timeout. Nach dem Ausschalten kamen alle vier Ping-Antworten zurück. Auch die Charts in Node-RED haben uns aufgehalten. In der Palette fehlten zuerst die Dashboard-Nodes. Nach der Installation konnten wir Gauge und Diagramm einbauen. [VPN-Test][VPN-Test] · [Dashboard-Aufbau][Dashboard-Aufbau].

## Exploration and show stoppers

**Was there any good or fun “struggling” or exploration? Anything where you should reach out to peers or instructors?**

Beim Abschalten der Schnittstellen wurde sichtbar, wie leicht das Diagramm täuscht. Während der Broker aus war, verband das Dashboard die MQTT-Werte vor und nach der Lücke mit einer Geraden. Die CoAP-Kurve zeigte dazwischen einen Abfall und einen weiteren Anstieg. Beim nächsten Vergleich würde ich fehlende Werte als Lücke anzeigen und den stillen WLAN-Ausfall gezielt messen. [Schnittstellen unterbrechen][CoAP-Ausfälle].

## Interaction with peers and instructors

**Who did you work with, what did you learn from them, and what did you give back?**

Die VPN- und Chart-Probleme habe ich direkt mit Jonas Prijic gelöst. Beim VPN half der Vergleich vor und nach dem Abschalten. Bei den Charts haben wir zuerst in der Palette nachgesehen und danach die Anzeige mit Testwerten geprüft. [Austausch im Pod](../Module04/README.md#discussion-log).

## How did you verify AI suggestions?

**What did you ask an AI, and how did you check the answer against a datasheet, a measurement, a packet capture, or a live test? Where was it wrong?**

Beim Schreiben half Codex, die Erklärungen zu QoS und Last Will mit den Versuchsprotokollen abzugleichen. Im QoS-Log folgen auf `PUBLISH` bei QoS 2 die Pakete `PUBREC`, `PUBREL` und `PUBCOMP`. Beim Will stehen rund 10 ms für das harte Prozessende im Log. Die ungefähr 15 s für einen stillen WLAN-Ausfall stammen aus der Keepalive-Regel im Kursblatt und blieben im Versuch offen. [MQTT-Experimente](../Module04/README.md#mqtt-experiments).

## Help and extra work

**Who helped you, and was it valuable? Who did you help? Did you present, implement, make a PR, or fix something crucial for the class?**

Jonas hat die Logs und Flow-Exporte festgehalten. Das hat mir beim Nachvollziehen der drei Bridges geholfen. Im Protokoll sieht man zum Beispiel, dass der HTTP-Endpunkt der dritten Bridge einen ungültigen Befehl sofort abwies. Gültige Befehle erreichten die Simulation erst nach dem Aktivieren der UDP-Weiterleitung. [Bridges](../Module04/README.md#bridges).

[Sender-Log]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/evidence/sender-log-2026-11-27.txt
[CoAP-Ausfälle]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/README.md#schnittstellen-unterbrechen
[VPN-Test]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/README.md#stolperstelle-firmen-vpn
[Dashboard-Aufbau]: https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio/blob/c907cc974467f6f78ffd59e346482bef026fcf39/Module04/README.md#stolperstelle-kein-dashboard
