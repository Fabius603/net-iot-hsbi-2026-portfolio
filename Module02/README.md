# Modul 2 – Lokales Netzwerk und OpenWrt-Router

**Aufgaben 1–4 in der Vorlesung · Aufgaben 5–9 zu Hause · Nachweise vom 14.11.2026**

Dieses Modul habe ich zusammen mit
[Jonas Prijic](https://github.com/OffBeatAtze/net-iot-hsbi-2026-portfolio)
bearbeitet. In der Vorlesung haben wir OpenWrt, Extroot, den Uplink und
unser lokales Netz mit MQTT-Broker eingerichtet. Zu Hause haben wir daran
weitergearbeitet: Pakete mitgeschnitten, das Subnetz verkleinert und eine
Portweiterleitung getestet.

Die Bilder zu den ersten vier Aufgaben zeigen den später überprüften
Routerstand. Die Mitschnitte und Tests zu Hause stammen vom 14.11.2026.
In den Auswertungsbildern sind gespeicherte Messergebnisse als Tabelle
aufbereitet; die zugehörigen Rohdaten sind jeweils verlinkt.

## Lernziele

Aus dem [Kursblatt](../materialien/hsbi-networking-iot-10d/modules/02-local-networking-and-gateways.md#-learning-goals).

<a id="lg1"></a>
### LG1 – Adressierung

Configure IPv4 addressing, CIDR subnetting, default gateways, and routing tables.

**Nachweise:** [Uplink und Routing](#task-3),
[Subnetz und DHCP-Reservierung](#task-6),
[Heimnetz](#task-8).

Beim Umstellen des Pod-LANs auf `/26` habe ich verstanden, warum eine Adresse
zum Subnetz gehören und trotzdem außerhalb des dynamischen DHCP-Pools liegen
kann. Genau das war bei der reservierten `.50` der Fall.

<a id="lg2"></a>
### LG2 – Netzdienste

Inspect and diagnose the core IP plumbing services: ARP, DHCP (DORA), DNS, and
NAT.

**Nachweise:** [ARP, DHCP, DNS und MQTT](#task-5),
[DHCP-Reservierung](#task-6),
[Portweiterleitung und NAT](#task-7).

Als ich im Mitschnitt `Discover`, `Offer`, `Request` und `ACK` derselben
Anfrage zugeordnet habe, wurde mir klar, wie der Laptop zu seiner Adresse
kommt. Später konnte ich in der NAT-Tabelle nachvollziehen, wie der WAN-Port
`11883` auf den Broker-Port `1883` weitergeleitet wurde.

<a id="lg3"></a>
### LG3 – OpenWrt

Flash, configure, administer, and secure an OpenWrt edge router via SSH and the
LuCI web interface — from factory firmware to a working pod LAN with a WAN uplink
(eduroam, phone tether, or the class Wi-Fi).

**Nachweise:** [OpenWrt flashen](#task-1),
[Extroot](#task-2),
[Uplink und Routing](#task-3),
[Pod-LAN und MQTT-Broker](#task-4),
[Portweiterleitung und Firewall](#task-7),
[Router im Heimnetz](#task-8),
[OpenWrt und Hersteller-Firmware](#task-9).

Als ich nach dem Einrichten von Extroot in LuCI gesehen habe, dass der
USB-Speicher als `/overlay` eingebunden war, habe ich verstanden, wo OpenWrt
seine beschreibbaren Dateien bei knappem internem Flash ablegen kann.

<a id="lg4"></a>
### LG4 – Paketmitschnitt

Capture traffic at the choke point with `tcpdump` on the router, and read the dump
with Wireshark, `tshark`, or as text — without needing a second network adapter.

**Nachweise:** [LAN-Mitschnitt](#task-5),
[NAT-Mitschnitt](#task-7).

Beim Auswerten des `tcpdump`-Mitschnitts wurde mir der Unterschied zwischen ARP
und DNS konkret klar. Eine Anfrage suchte nach der MAC-Adresse des Gateways,
die andere löste einen Namen auf. Beides ließ sich am Router im selben
Mitschnitt sehen.

## Network plan

Unser Pod 12 nutzt das WLAN `iotempire12` auf Kanal 1 im 2,4-GHz-Band.
Der Router trennt das Pod-LAN vom vorgeschalteten Netz. Beim
Weiterleitungstest hing der Laptop per Ethernet im Pod-LAN und per WLAN
im Heimnetz.

```mermaid
flowchart LR
    L["Laptop LAN: 192.168.14.50/26"] -->|Ethernet| R["OpenWrt LAN: 192.168.14.1"]
    P["Pod-WLAN: iotempire12, 2,4 GHz"] --- R
    R -->|"homewwan, 5 GHz: 192.168.178.83/24"| F["Heimrouter: 192.168.178.1"]
    W["Laptop WLAN: 192.168.178.163/24"] --> F
    F --> I[Internet]
```

Vor Aufgabe 6 hatte das LAN die Maske `/24` und mein Laptop die Adresse
`192.168.14.139`. Danach war das LAN auf `/26` begrenzt und der Laptop
per DHCP auf `.50` reserviert. Die Router- und Brokeradresse blieb gleich.

<a id="task-6"></a>
### Aufgabe 6 – Subnetz verkleinern und einen Client reservieren

**Lernziele:** [LG1](#lg1), [LG2](#lg2)

Wir haben zuerst die möglichen Netze berechnet. Die Zahl der Adressen ergibt
sich aus den Hostbits; Netz- und Broadcast-Adresse fallen als Geräteadressen weg.

| Präfix | Maske | Netzadresse | Broadcast | Nutzbare Hosts |
| --- | --- | --- | --- | --- |
| /24 | 255.255.255.0 | 192.168.14.0 | 192.168.14.255 | .1–.254, `2^8 − 2 = 254` |
| /26 | 255.255.255.192 | 192.168.14.0 | 192.168.14.63 | .1–.62, `2^6 − 2 = 62` |
| /28 | 255.255.255.240 | 192.168.14.0 | 192.168.14.15 | .1–.14, `2^4 − 2 = 14` |

Wir haben `/26` beibehalten. Der Router bleibt auf `.1`; der dynamische
DHCP-Pool reicht jetzt von `.10` bis `.49`. Für meinen LAN-Adapter ist
`.50` als feste DHCP-Zuordnung hinterlegt. Die Adresse liegt innerhalb
des `/26`-Netzes, aber außerhalb des dynamischen Pools.

```sh
uci set network.lan.ipaddr='192.168.14.1/26'
uci set dhcp.lan.start='10'
uci set dhcp.lan.limit='40'
uci set dhcp.portfolio_laptop='host'
uci set dhcp.portfolio_laptop.name='LaptopFabius'
uci set dhcp.portfolio_laptop.mac='80:3f:5d:fb:9b:4d'
uci set dhcp.portfolio_laptop.ip='192.168.14.50'
uci commit network
uci commit dhcp
/etc/init.d/network reload
/etc/init.d/dnsmasq restart
```

Nach dem Übernehmen und Erneuern der DHCP-Adresse zeigte Windows
`192.168.14.50` mit Präfixlänge 26 an. MQTT funktionierte auch danach.
Eine DHCP-Reservierung ist keine manuell am Laptop eingetragene feste IP:
Der Laptop fragt weiter beim DHCP-Server an und erhält dort dieselbe Adresse.

![LuCI mit reservierter und tatsächlich vergebener Adresse 192.168.14.50](pictures/06-dhcp-reservierung-2026-11-14.jpg)

![Subnetzberechnung und überprüfte Client-Adresse](pictures/06-subnetz-auswertung-2026-11-14.jpg)

Das [Vorher-/Nachher-Protokoll](evidence/subnet-reservation-2026-11-14.json)
enthält die Router- und Clientwerte.

## Router baseline

| Einstellung | Geprüfter Stand |
| --- | --- |
| Modell | Cudy TR1200 v1 |
| OpenWrt | 25.12.6, Revision `r33311-981c978eff` |
| Kernel | 6.12.112 |
| LAN | `192.168.14.1/26` auf `br-lan` |
| Pod-WLAN | `iotempire12`, 2,4 GHz, Kanal 1, WPA2/WPA3 |
| Heim-Uplink | `homewwan` auf `phy1-sta1`, `192.168.178.83/24` |
| Vorgeschaltetes Gateway | `192.168.178.1` |
| Extroot | `/dev/sda1`, ext4, als `/overlay` eingebunden, rund 7,2 GiB |
| Verwaltung | LuCI auf Port 80, SSH auf Port 22 mit vorhandenem Schlüssel |
| MQTT | Mosquitto läuft auf TCP-Port 1883 |
| DHCP-Pool nach Aufgabe 6 | `.10` bis `.49` |
| Reservierter Laptop | `192.168.14.50`, MAC `80:3f:5d:fb:9b:4d` |
| Portweiterleitung nach dem Test | Entfernt; neue Verbindungen zu Port 11883 blockiert |

Die Befehlsausgaben stehen im
[Ausgangsprotokoll](evidence/router-baseline-2026-11-14.json)
und im [Abschlusstest](evidence/home-handoff-2026-11-14.json).

<a id="task-1"></a>
### Aufgabe 1 – OpenWrt flashen

**Lernziele:** [LG3](#lg3)

Wir haben den Router in der Vorlesung mit OpenWrt eingerichtet.
Für den TR1200 v1 beschreibt die Gerätedokumentation zwei Schritte:
zuerst das von Cudy akzeptierte Übergangsimage und danach ein passendes
OpenWrt-Sysupgrade-Image. Über Ethernet bleibt der Zugriff auch dann
möglich, wenn sich die WLAN-Einstellungen beim Flashen ändern.

Auf dem Laptop liegen `openwrt-tr1200-transition-firmware.bin` und
`openwrt-25.12.6-cudy_tr1200-v1-squashfs-sysupgrade-custom.bin`.
Die SHA-256 der vorhandenen Dateien wurde am 14.11.2026 nachträglich
bestimmt. Für das Custom-Sysupgrade-Image lautet sie:

```text
210ae96f049fd63094afff331ee3a6a32910e0bbb39a8e3523c53beecc102bdd
```

Das ist der Hash unserer vorhandenen Datei, kein Abgleich mit einem
unveränderten Standardimage. Beide Dateihashes stehen im
[Prüfsummenprotokoll](evidence/firmware-files-sha256-2026-11-14.json).
Für die Dokumentation wurde der Router nicht erneut geflasht.

#### Stolperstelle: Versionsnummer nicht gefunden

Nach dem Flashen haben wir die Versionsnummer zunächst nicht gefunden und
konnten deshalb nicht sicher weiterarbeiten. Erst nach Absprache mit
unserem Professor konnten wir weitermachen. In LuCI steht die Version
unter **Status → Overview → Firmware Version**. Bei der jetzigen Prüfung
zeigt der Router dort OpenWrt 25.12.6 an.

![LuCI-Systemübersicht mit Cudy-Modell und OpenWrt-Version](pictures/01-openwrt-version-2026-11-14.jpg)

<a id="task-2"></a>
### Aufgabe 2 – Speicher mit Extroot erweitern

**Lernziele:** [LG3](#lg3)

Der interne Flash ist mit 16 MiB knapp. Mit Extroot liegt der beschreibbare
Overlay-Speicher auf dem USB-Stick, während das Grundsystem im internen
Flash bleibt. Unter **System → Mount Points** ist `/dev/sda1` als
`/overlay` eingebunden. `df -h /overlay` zeigt rund 7,2 GiB statt der wenigen
MiB des internen beschreibbaren Speichers.

Der Stick muss deshalb beim Start am Router bleiben. Ohne ihn fehlt der
externe Overlay-Stand mit den dort installierten Paketen und Einstellungen.

![Mount Points mit USB-Partition auf /overlay](pictures/02-extroot-mounts-2026-11-14.jpg)

<a id="task-3"></a>
### Aufgabe 3 – Uplink und Routing

**Lernziele:** [LG1](#lg1), [LG3](#lg3)

Auf dem Router war eduroam als 5-GHz-Client konfiguriert. Zu Hause war dieses
Netz nicht erreichbar. Wir haben deshalb für das Heim-WLAN die zusätzliche
Schnittstelle `homewwan` eingerichtet. Die eduroam-Konfiguration blieb
vorhanden. Das WLAN-Kennwort wurde direkt in LuCI eingegeben.

Der Router bekam im Heimnetz per DHCP `192.168.178.83/24`. Die Standardroute
führt über `192.168.178.1`; `ip route get 1.1.1.1` wählt dafür `phy1-sta1`.
Ein Ziel im Pod-LAN bleibt dagegen auf `br-lan`.

```text
default via 192.168.178.1 dev phy1-sta1 src 192.168.178.83
192.168.14.0/26 dev br-lan src 192.168.14.1
192.168.178.0/24 dev phy1-sta1 src 192.168.178.83
```

![LuCI-Routingtabelle mit Heim-Uplink und getrenntem Pod-LAN](pictures/03-routing-heim-uplink-2026-11-14.jpg)

<a id="task-4"></a>
### Aufgabe 4 – Pod-LAN und MQTT-Broker

**Lernziele:** [LG3](#lg3)

Das Pod-LAN war zunächst als `192.168.14.0/24` eingerichtet.
`dnsmasq` vergab die Adressen per DHCP; der ursprüngliche Pool startete
bei `.100` und umfasste 150 Adressen, also `.100–.249`. Mein Laptop bekam
zunächst `.139` und verwendete `192.168.14.1` als Gateway und DNS-Server.

In der Firewall ist die Weiterleitung von LAN nach WAN erlaubt.
Die WAN-Zone verwendet Masquerading; neue eingehende Verbindungen werden
standardmäßig nicht einfach zu den LAN-Diensten durchgelassen.

Mosquitto läuft auf `192.168.14.1:1883` und ist für den Autostart aktiviert.
Für den jetzigen Test haben wir zwei getrennte MQTT-Clients auf meinem
Laptop verwendet: einen Publisher und einen Subscriber. Es waren zwei
Client-Verbindungen, kein Test mit zwei verschiedenen Laptops.

| Test | Ergebnis |
| --- | --- |
| Topic | `pod12/portfolio/lan` |
| Gesendete Nachricht | `module02-lan-151609` |
| Empfangene Nachricht | `module02-lan-151609` |
| QoS / Retain | 0 / aus |

![Mosquitto als aktivierter Autostartdienst in LuCI](pictures/04-broker-autostart-2026-11-14.jpg)

![Gespeicherte Ergebnisse des MQTT-Tests mit zwei Clients](pictures/04-mqtt-test-2026-11-14.jpg)

Der Broker erlaubt im Labortest anonyme Verbindungen ohne TLS.
Das ist keine Einstellung für einen öffentlich erreichbaren Broker.
Das [MQTT-Testprotokoll](evidence/mqtt-lan-2026-11-14.json) hält den Empfang fest.

## Study log

- **Routerzustand prüfen.** Bei der Einrichtung haben wir die OpenWrt-Version
  in LuCI geprüft und am Mountpoint `/overlay` erkannt, dass Extroot eingebunden
  war. [Einrichtung](#task-2)
- **DHCP-Reservierung verstehen.** Nach der Umstellung auf `/26` hat der Laptop
  weiter DHCP benutzt und die reservierte Adresse `.50` erhalten. Sie lag im
  Subnetz und außerhalb des dynamischen Pools. [Subnetz und DHCP](#task-6)
- **Firewallregel überprüfen.** Erst der Vorher-/Nachher-Test und die
  Verbindungstabelle zeigten, dass die Nachricht mit aktiver Freigabe über
  Port `11883` beim Broker ankam. Nach dem Entfernen der Regel war eine
  neue Verbindung wieder blockiert. [NAT-Test](#task-7)

<a id="task-9"></a>
### Aufgabe 9 – Warum OpenWrt?

**Lernziele:** [LG3](#lg3)

OpenWrt entstand 2004 aus den veröffentlichten GPL-Quellen für den
Linksys WRT54G. Der LEDE-Fork von 2016 wurde 2018 wieder mit OpenWrt
zusammengeführt. Die [Projektgeschichte](https://openwrt.org/about/history)
zeigt den Weg von der Herstellerbasis zur eigenen Routerdistribution.

Unser Beispiel ist der Cudy TR1200 v1. Die
[Geräteseite](https://openwrt.org/toh/cudy/tr1200#oem_easy_installation)
beschreibt das signierte Übergangsimage und den anschließenden
Sysupgrade-Schritt. Sie nennt Unterstützung ab 23.05.4; auf unserem
Router läuft 25.12.6. Als konkrete Einschränkung nennt die Seite fehlende
DFS-Unterstützung des 5-GHz-Chips. Modell und Hardwareversion müssen
deshalb zur jeweiligen Anleitung passen.

![Geräteseite mit Installationsweg und Versionshinweis](pictures/09-openwrt-cudy-installation-2026-11-14.jpg)

Für unseren Laborrouter ist OpenWrt sinnvoll, weil wir Pakete nachinstallieren,
mit UCI konfigurieren und per `tcpdump` nachvollziehen können, was im Netz
passiert. Bei einem Router für den täglichen Betrieb würde ich vorher
Geräteunterstützung, Wiederherstellung und Wartungsaufwand prüfen.
Die zusätzliche Kontrolle bedeutet auch, Updates und Fehlersuche selbst
zu übernehmen, statt sich auf den Herstellersupport zu verlassen.

Extroot, zusätzliche Pakete und die geskripteten DHCP- und Firewallregeln
wären in einer geschlossenen Herstelleroberfläche deutlich schwerer
umzusetzen. Herstellerfunktionen sind dafür oft bereits aufeinander
abgestimmt und leichter einzurichten. Eine FRITZ!Box mit FRITZ!OS ist
außerdem nicht einfach OpenWrt; ein unterstützter OpenWrt-Port wäre ein
anderes Betriebssystem auf dem Gerät.

## Discussion log

Nach dem Flashen haben wir mit dem Professor geklärt, wie wir den
Firmwarestand feststellen und weiterarbeiten können. Mit einem anderen Pod
haben wir in diesem Modul keine Ergebnisse besprochen.

## Vocabulary tracker

Ein Haken steht für einen Begriff, den ich hier am Aufbau oder im Mitschnitt
zuordnen kann. Die übrigen Begriffe bleiben als Überblick für die nächsten Module.

| Begriff | Bedeutung | Wo er vorkommt | ✓ | Beleg |
| --- | --- | --- | --- | --- |
| Übertragungsmedien | Kupferkabel, Glasfaser oder Funk | Ethernet zum Router, WLAN-Uplink | ✓ | [Netzwerkplan](#network-plan) und [Uplink](#task-3) |
| Leitungscodes / Modulation | Bits als Signale, etwa Manchester oder OFDM | Funkaufgaben in Modul 5 | | Nicht untersucht |
| Seriell / parallel | Bits nacheinander oder über mehrere Leitungen gleichzeitig | UART/RS-485 in Modul 6 | | Nicht untersucht |
| Synchron / asynchron | Gemeinsamer Takt oder eigene Zeichensynchronisation | UART und Funkprotokolle | | Nicht untersucht |
| Simplex / Halbduplex / Vollduplex | Eine Richtung, wechselnde Richtung oder beide gleichzeitig | Ethernet und WLAN | | Duplexverhalten nicht gemessen |
| Topologie | Bus, Stern, Ring oder Mesh | Router und MQTT-Broker als zentrale Knoten | ✓ | [Netzwerkplan](#network-plan) und [MQTT-Test](#task-4) |
| MAC-Adressen / ARP | Layer-2-Adresse und Zuordnung von IP zu MAC | Anfrage nach der Gateway-MAC | ✓ | [LAN-Mitschnitt](#task-5) |
| Kollisions- / Broadcast-Domäne | Bereich möglicher Kollisionen beziehungsweise erreichter Broadcasts | LAN-Bridge und Routergrenze | | Broadcast gesehen, Kollisionen nicht untersucht |
| Fehlererkennung | Erkennung beschädigter Daten, etwa CRC/FCS | Ethernet und spätere Feldbusse | | Keine Fehleranalyse durchgeführt |
| CSMA/CD / CSMA/CA | Kollisionserkennung beziehungsweise Kollisionsvermeidung | Ethernet-Grundlagen und WLAN | | Nicht untersucht |
| Routing / Standardgateway | Auswahl des nächsten Wegs anhand der Routingtabelle | Standardroute über den Heimrouter | ✓ | [Routingtabelle](#task-3) |
| Klassen / CIDR | Historische Adressklassen gegenüber Präfixlängen | /24, /26 und /28 | ✓ | [Subnetztabelle und Clientpräfix](#task-6) |
| Broadcast / Fragmentierung | Zustellung an alle im Netz beziehungsweise Aufteilung von Paketen | DHCP-Discover als Broadcast | | Broadcast belegt, keine Fragmentierung untersucht |
| TCP / UDP und Flusskontrolle | Bytestrom gegenüber Datagrammen; Begrenzung des Datenflusses | MQTT über TCP, DNS und DHCP über UDP | | Protokolle gesehen, Flusskontrolle nicht ausgewertet |
| Sitzung / Darstellung / Anwendung | Sitzungsaufbau, Datenformat und Anwendungsprotokoll | MQTT-Verbindung und Testnachricht | ✓ | [MQTT-Test](#task-4) und [PUBLISH-Pakete](#task-5) |
| Spanning Tree Protocol | Vermeidet Schleifen in gebrückten Layer-2-Netzen | Spätere Netzaufbauten | | Nicht untersucht |

## Captures

<a id="task-5"></a>
### Aufgabe 5 – ARP, DHCP, DNS und MQTT mitschneiden

**Lernziele:** [LG2](#lg2), [LG4](#lg4)

Für den Mitschnitt haben wir `tcpdump` installiert. OpenWrt 25.12 verwendet
dafür `apk`. Aufgenommen wurde auf der LAN-Bridge `br-lan`:

```sh
apk update
apk add tcpdump
tcpdump -U -i br-lan -s 0 -w /tmp/portfolio-lan.pcap \
  'arp or udp port 67 or udp port 68 or udp port 53 or tcp port 1883'
```

Während der Aufnahme haben wir die LAN-DHCP-Adresse freigegeben und neu
angefordert, `openwrt.org` über den Router aufgelöst und eine MQTT-Nachricht
veröffentlicht. Der Mitschnitt entstand noch vor der Verkleinerung des
Subnetzes, deshalb taucht hier die Laptop-Adresse `.139/24` auf.

| Protokoll | Beobachtung | Was sich daraus ablesen lässt |
| --- | --- | --- |
| DHCP | Discover, Offer, Request und ACK mit Transaktionskennung `0x202f3825` | Der Router bietet `.139` an und bestätigt `/24` und Gateway `.1` |
| ARP | Anfrage nach `192.168.14.1`, Antwort mit `d4:0d:ab:52:c1:a0` | Der Laptop erfährt die MAC-Adresse seines Gateways |
| DNS | Anfrage für `openwrt.org` und passende Antwort | Die Namensauflösung über den Router funktioniert |
| MQTT | PUBLISH an den Broker und Weitergabe an den Subscriber | Die Testnachricht wird tatsächlich übertragen |

Im DHCP-Discover sendet der Client von UDP-Port 68 an Port 67.
Die Antwort kommt von Port 67 an 68. Offer und ACK enthielten die Maske
`255.255.255.0` und das Gateway `192.168.14.1`.
Die MQTT-PUBLISH-Nachrichten trugen das Topic `pod12/portfolio/capture`
und die Nachricht `module02-capture-151634`.

![Auswertung des echten LAN-Mitschnitts mit DHCP, ARP, DNS und MQTT](pictures/05-protokolle-auswertung-2026-11-14.jpg)

Der [gefilterte Paketmitschnitt](evidence/lan-protocols-2026-11-14.pcap)
enthält 47 Frames aus unserem Versuch. Die
[Textauswertung](evidence/lan-protocols-2026-11-14.json) ordnet die Pakete zu.
Unbeteiligte Netzwerkadapter und fremde DNS-Abfragen sind nicht Teil der
veröffentlichten Auszüge.

## NAT and port forwarding

<a id="task-7"></a>
### Aufgabe 7 – Portweiterleitung und NAT

**Lernziele:** [LG2](#lg2), [LG3](#lg3), [LG4](#lg4)

Als Außennetz haben wir zu Hause das Heim-WLAN statt des Kurs-WLANs
verwendet. Mein Laptop blieb per Ethernet im Pod-LAN; seine WLAN-Schnittstelle
war gleichzeitig mit `192.168.178.163` im Heimnetz. Der Subscriber wurde
an diese WLAN-Adresse gebunden, der Publisher verwendete den LAN-Weg.

Die Testregel leitete TCP-Port `11883` auf der WAN-Adresse
`192.168.178.83` an `192.168.14.1:1883` weiter. Sie galt nur für die
Quelladresse `192.168.178.163`.

![Temporäre MQTT-Portweiterleitung während des Tests, Ausschnitt aus LuCI](pictures/07-portweiterleitung-aktiv-2026-11-14.jpg)

| Schritt | Ergebnis |
| --- | --- |
| Vor dem Einrichten | Neue Verbindung zu `192.168.178.83:11883` lief in den Timeout |
| Mit Testregel | Der WAN-Subscriber empfing `module02-nat-152505` vom LAN-Publisher |
| Nach dem Entfernen | Neue Verbindung zu Port 11883 lief wieder in den Timeout |

Der Mitschnitt lief hier auf `any`, mit dem Filter
`tcp port 1883 or tcp port 11883`. Weil der Broker auf dem Router selbst
läuft, zeigt die Verbindungstabelle die Zielübersetzung besonders klar:

```text
Original: 192.168.178.163:59445 → 192.168.178.83:11883
Antwort:  192.168.14.1:1883    → 192.168.178.163:59445
```

Im Mitschnitt sieht man außerdem die separate Veröffentlichung vom
LAN-Client an den Broker. Das sind zwei MQTT-Verbindungen, nicht zwei
Ansichten desselben weitergeleiteten LAN-Pakets. Auf `any` können Pakete
an mehreren Schnittstellen erscheinen und deshalb mehrfach auftauchen.

![Testergebnisse mit NAT-Zuordnung und Vorher-/Nachher-Test](pictures/07-nat-messprotokoll-2026-11-14.jpg)

Nach dem Test haben wir die Regel gelöscht. Der anonyme Broker bleibt
über diesen WAN-Port nicht erreichbar. Im eduroam-Netz wäre dieser Test
wegen möglicher Client-Isolation schwerer eindeutig auszuwerten gewesen.

![LuCI ohne Portweiterleitung nach dem Test](pictures/07-portweiterleitung-entfernt-2026-11-14.jpg)

Dazu gehören der [NAT-Mitschnitt](evidence/nat-test-2026-11-14.pcap),
der [erfolgreiche Empfang](evidence/nat-open-test-2026-11-14.json)
und der [Abschlusstest ohne Freigabe](evidence/nat-closed-test-2026-11-14.json).
Masquerading ersetzt bei ausgehenden Verbindungen die LAN-Quelladresse.
Die getestete Portweiterleitung ändert dagegen das Verbindungsziel;
die Firewall muss diesen eingehenden Zugriff zusätzlich zulassen.

Für das ausgehende Masquerading haben wir außerdem einen Ping mit der
LAN-Quelladresse `192.168.14.50` an `1.1.1.1` gesendet. Beide Antworten
kamen an. In Conntrack steht im Original die Quelladresse `.14.50`, im
Antwortweg dagegen die Zieladresse `192.168.178.83`. Das
[Ping- und NAT-Protokoll](evidence/lan-internet-nat-2026-11-14.json)
zeigt damit auch die Übersetzung einer ausgehenden LAN-Verbindung.

## Take it home

<a id="task-8"></a>
### Aufgabe 8 – Router zu Hause weiterverwenden

**Lernziele:** [LG1](#lg1), [LG3](#lg3)

Der neue Uplink läuft auf 5 GHz über das Heim-WLAN. Die zusätzliche
Schnittstelle heißt `homewwan`; eduroam musste dafür nicht gelöscht werden.
Das Heimnetz `192.168.178.0/24` überschneidet sich nicht mit unserem
Pod-Netz `192.168.14.0/26`.

![Heim-WLAN als verbundener Client auf dem 5-GHz-Radio](pictures/08-heim-wlan-verbunden-2026-11-14.jpg)

Beim Uplinkwechsel änderten sich WAN-Adresse und vorgeschaltetes Gateway.
Die LAN- und Brokeradresse blieb `192.168.14.1`; nur die LAN-Maske hatten
wir in Aufgabe 6 bewusst auf `/26` geändert.

Im Abschlusstest antwortete `1.1.1.1` zweimal, ohne Paketverlust, mit
13,828 und 14,839 ms RTT. DNS für `openwrt.org` funktionierte ebenfalls.
Die Nachricht `module02-handoff-153011` kam am MQTT-Subscriber an.
Extroot war weiterhin eingebunden und die Routeruhr zeigte das aktuelle Datum.

![Abschlusstest für Uplink, Speicher, Broker und Routing](pictures/08-heimnetz-abschlusstest-2026-11-14.jpg)

Router und USB-Stick bleiben für die weitere Arbeit zusammen.
WLAN-Zugangsdaten sind nicht Bestandteil dieser Dokumentation.
Bei einer Übergabe müssen persönliche Zugangsdaten vorher entfernt werden.

## Reflexion

Meine Erfahrungen stehen in der [Reflexion zu Modul 2](../Reflections/ref02.md).

## Hilfsmittel und KI-Nutzung

Codex half, die Lernmomente anhand der Versuche und bisherigen Notizen zu formulieren.

KI habe ich beim Formulieren der Texte verwendet.
