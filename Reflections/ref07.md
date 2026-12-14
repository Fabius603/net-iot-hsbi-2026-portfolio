# Reflexion 7 – IoT-Frameworks: Anforderungen und Quickstart mit ESPHome

## Take-away

**What do you want to remember? What would be your advice to your past self?**

`OTA successful` heißt nur, dass der Upload geklappt hat. Dass die neue Firmware
läuft, habe ich erst an den Nachrichten danach gesehen: Die Uptime fing wieder bei 1
an, und der Config-Hash war ein anderer. Mein Rat an mich: Vor jedem Update den
Broker mitlaufen lassen, dann ist der Nachweis gleich da.

## What was good?

**Which measurement, circuit, or explanation worked well — and why?**

ESPHome lief von der YAML bis zum OTA ohne eine Zeile C++. Last Will,
Home-Assistant-Discovery, Version mit Config-Hash und Safe Mode kamen einfach mit.
Beim Neustart war auf dem Broker zu sehen, wie lange der Knoten weg war: `offline`
um 10:20:14, `online` um 10:20:19.

Gut war auch, dass Jonas und ich die Anforderungen zuerst getrennt aufgeschrieben
haben. Beim Vergleich hatten wir sieben gemeinsam, und die Unterschiede haben
gezeigt, worauf jeder geachtet hat. Daraus haben wir im Pod acht gemacht.

## What was difficult?

**Where did you struggle? What was the root cause?**

Der erste Build hat über 12 Minuten gedauert, weil ESPHome beim ersten Mal das ganze
ESP-IDF lädt. Danach ging ein OTA mit Kompilieren in 14 Sekunden.

Schwieriger war das Display. ESPHome kennt den M5StickS3 nicht, er läuft als
generisches ESP32-S3-Board. Das Display blieb dunkel, bis der Power-Chip M5PM1 über
I²C die Spannung freigegeben hat. Die Werte dafür standen nur im Quelltext von
M5GFX. Mit Display wuchs die YAML von 79 auf 149 Zeilen. Bei Jonas' IoTempower war
es eine Zeile.

## Exploration and show stoppers

**Was there any good or fun “struggling” or exploration? Anything where you should reach out to peers or instructors?**

Das bekannte ESPHome-Dashboard gibt es in Version 2026.11 nicht mehr eingebaut.
Der Nachfolger „Device Builder“ ist ein eigenes Paket. Er hat meinen Knoten sofort
erkannt, öffnet aber einen zusätzlichen Port im Netz und legt einen Schlüssel in den
Konfigurationsordner. Das wäre eine Frage an die Lehrkraft, ob man ihn im Pod-Netz
überhaupt laufen lassen sollte.

Zum Schluss haben wir beide Sticks ausgeschaltet. Bei mir meldete der Broker nach
24 s `status offline`, bei Jonas' IoTempower-Knoten kam nichts. Für meine
Anforderung D („Alter der letzten Meldung prüfen“) heißt das: Mit ESPHome sagt es
der Broker, bei IoTempower müsste man es selbst überwachen.

Offen ist noch, ob ESPHome zwei Knoten mit demselben Namen erkennt (meine
Anforderung C). Das haben wir nicht getestet.

## Interaction with peers and instructors

**Who did you work with, what did you learn from them, and what did you give back?**

Ich habe das Modul mit Jonas bearbeitet. In Aufgabe 2 hatte jeder sein eigenes
Board: Jonas IoTempower, ich ESPHome. Beide Knoten liefen am selben Broker, so
konnten wir die Frameworks direkt vergleichen. Von Jonas' Seite kam der Hinweis,
dass ein falsches Befehls-Topic ohne jede Fehlermeldung verschwindet. Bei ESPHome
ist das durch das feste Schema `…/command` und `…/state` übersichtlicher. Zurück kam
von mir der Last-Will-Vergleich: Erst mit meinem Knoten daneben war zu sehen, dass
bei IoTempower beim Ausschalten gar nichts auf dem Broker ankommt.

Mit den anderen Pods lief der Austausch über das gemeinsame SciEbo-Dokument. Jeder
Pod hat seine Anforderungen eingetragen und gleiche mit „x“ markiert. Meine
Anforderung C (Geräte-ID und Messstelle getrennt) steht dort wörtlich und hat vier
Stimmen bekommen. Die meisten Stimmen hatten OTA und Zugangsdaten außerhalb von Git.
Eine nummerierte Liste gab es im Dokument nicht, die Nummern 1–12 haben Jonas und ich
selbst vergeben.

## How did you verify AI suggestions?

**What did you ask an AI, and how did you check the answer against a datasheet, a measurement, a packet capture, or a live test? Where was it wrong?**

Claude Code hat ESPHome installiert, die YAML geschrieben, geflasht und die
Broker-Nachrichten mitgeschnitten. Jeder Schritt hat einen Nachweis auf dem Broker,
die Mitschnitte liegen in [`evidence/`](../Module07/evidence/). Dass „Fabius“ auf
dem Display stand, haben wir selbst angesehen und fotografiert.

Falsch war eine erste Aussage im README: Dort stand, das Display bleibe dunkel, weil
es für den Power-Chip keine Komponente gebe. Das war nicht geprüft. Später lief das
Display mit einer eigenen Lambda doch. Nicht geprüfte Punkte stehen in der Matrix
mit `?`.

Die Pinbelegung und die Einschaltfolge stehen in der YAML. Ob sie stimmen, habe ich
am Gerät gesehen: Nach dem OTA stand „Fabius“ auf dem Display.

An diesem Lauf haben wir auch die Spalte „KI-Agent allein“ in der
[Matrix](../Module07/README.md#aufgabe-3) bewertet. Er hat gezeigt, wo man einen
Agenten ohne Framework nachprüfen muss: bei Board-Fakten wie den Display-Pins und bei
Aussagen wie der zum dunklen Display.

Die Kosten in der Diskussion zu Aufgabe 1 hat Claude Code ausformuliert. Abgeglichen
sind sie mit den Mitschnitten: 13,6 s für das OTA, 24 s bis `status offline` und
der Wechsel des Config-Hashes stehen so in den Logs.

## Help and extra work

**Who helped you, and was it valuable? Who did you help? Did you present, implement, make a PR, or fix something crucial for the class?**

Geholfen hat vor allem Jonas: Seine IoTempower-Spalte und sein ausgeschalteter
Knoten waren der Vergleich, ohne den meine ESPHome-Werte allein wenig gesagt hätten.

Selbst beigetragen habe ich die ESPHome-Seite der Matrix und die
Display-Konfiguration für den StickS3 unter ESPHome, also Pins, Panel-Versatz und die
Einschaltfolge des M5PM1 ([`pod12-fabius.yaml`](../Module07/esphome/pod12-fabius.yaml)).
Das kann jeder Pod übernehmen, der einen StickS3 mit ESPHome betreiben will. Für die
Kursbesprechung gibt es einen [Sprechzettel](../Module07/sprechzettel.md) mit
Checkpoint 2, Pod-Bericht, Matrix und Projekt-Kickoff für Jonas und mich.
