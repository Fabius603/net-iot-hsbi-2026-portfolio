# Reflexion 05 – Was kommt beim Tastendruck wirklich an?

## Take-away

Für den Nachttaster im Gewächshaus würde ich zuerst zählen, wie oft der Empfänger den Druck überhaupt erkennt. Im ersten Durchlauf lagen die vier angekommenen ESP-NOW-Meldungen alle unter 53 ms. Wenn ich nur diese Zeiten zeige, verschwinden sieben Tastendrücke aus der Auswertung. Für die Person am Taster wären genau die das größte Problem.

## What was good?

Bei Frame 31 steht auf beiden Seiten dieselbe Nummer mit `pressed=1`. Damit kann ich vom Sender bis zum Empfänger verfolgen, was mit dem Druck passiert ist. Das hilft mir mehr als ein Foto vom grünen Display, weil schon der laufende Zähler den Hintergrund grün färben konnte.

## What was difficult?

Dass beim Drücken oft nur Blau zu sehen war, hatte zwei mögliche Erklärungen. MQTT konnte das Grün direkt übermalen oder der ESP-NOW-Frame fehlte wirklich. Der geteilte Bildschirm löst das erste Problem. Für das zweite brauche ich die Empfangszeile und den Zustellstatus des Senders.

## Exploration and show stoppers

Für einen weiteren Versuch würde ich die Sendereihenfolge festhalten und nur den Schlafmodus von Stick B ändern. Dass alle 187 Zählerframes bei ausgeschaltetem Schlafmodus ankamen, ist ein guter Anlass, den Test mit echten Tastendrücken zu wiederholen. Dabei würde ich auch den Strombedarf des dauerhaft wachen Empfängers messen.

## Interaction with peers and instructors

Jonas und ich haben mit denselben beiden Sticks gearbeitet. Seine Tabellen enthalten auch die fehlenden Meldungen. Für meine [Auswertung](../Module05/README.md#task-4) habe ich daraus pro Druck den zeitlichen Abstand berechnet. So lässt sich beim Vergleich direkt sehen, welche Versuche zwei verwertbare Zeiten liefern.

## How did you verify AI suggestions?

**Abgleich mit den Versuchen** – Im KI-gestützten Messplan war vorgesehen, die Bilder zwischen Tastendruck und Farbwechsel zu zählen. Die Messreihen beginnen aber erst bei einer seriellen Ausgabe. Deshalb kann ich aus ihnen keine genaue Zeit vom Drücken bis zum sichtbaren Farbwechsel ableiten. Die Berechnung in der CSV lässt sich an Druck 1 der zweiten Reihe prüfen. Aus 60,2 minus 50,0 ergeben sich 10,2 ms. Bei Druck 9 fehlt der ESP-NOW-Wert, also bleibt auch die Differenz leer.

## Help and extra work

Für die Fehlersuche waren die zusätzlichen Ausgaben im Sender hilfreich. Mit der falschen MAC sah der erste Aufruf noch erfolgreich aus. Erst danach kam `delivery FAIL`. Als Ergänzung zu Jonas’ Protokoll enthält meine [CSV](../Module05/evidence/latenzen.csv) die Differenzen für alle 14 vollständigen Paare.
