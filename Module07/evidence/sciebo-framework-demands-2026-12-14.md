# Framework Demands

https://hsbi.sciebo.de/s/LKHSXgT3tYjK56b

[Bild aus dem SciEbo-Dokument entfernt]


Let’s try to add here as bullet points, demand --- reference --- x-up (I had the same demand – so if we have lots of x’s we see that’s important)

- Alle Firmwares sollen auf dem gleichen Stand sein/same versions (security updates) --- Anforderungen an die Konsistenz der Firmware-Versionen --- xxxxx 


- Secrets out of code/git --- system.conf outside the repo and not inside node sketch  --- xxxxxxx

- Broker IP und Topics und Firmware sollen dynamisch veränderbar sein --- Anforderungen an die OTA-Aktualisierbarkeit der Firmware-Einstellungen --- x

- Change thresholds and configuration on all 30 devices remotely without visiting the substations. --MQTT configuration messages---xx

- Operate locally without cloud dependencies or subscription fees/use the “right” open source/commercial licenses --- Local Mosquitto MQTT broker running on our OpenWrt router --- xxxxx

- One scheme for every vendor's data/standardization of access to sensors and actors --- Sensor data from different vendors --- x


- Firmware-Update ohne Leiter und Kabel --- deploy per OTA (IoTempower), ESPHome OTA --- xxx

- It should be possible to flash several devices over the air/OTA (without going to  each to program it) --- something built into wall, cannot even be reached but wirelessly --- xxxxx

- Geräte-ID und Messstelle getrennt führen und Doppelbelegungen melden --- MQTT Client-ID und Topic-Hierarchie aus Modul 4/id mechanism --- xxxx


- Read data from different sources (Modbus, vendor gateway, etc.) --- Translation layer --- xxx-up


- We want an automated error message when a node goes offline for whatever reason --- implement a unique last will for each node/heartbeat mechanism --- xxxx

- ***Do not hard code passwords in the code, and change the old Wi-Fi password that the contractor still knows --- x**

- demand6 --- reference6 --- x-up

- Das System so dokumentieren, dass es auch ohne den Techniker läuft --- Config im git / Readme / … --- x

- Some type of framework documentation (best AI readable) that enforces some of these other demands --- x

- Nach dem EInbau sollte niemand mehr Zugang zum Keller brauchen (Fernwartung) --- Overlay-Netzwerk, OTA --- xxx

- Sehen welche Geräte offline sind und welche fehlen --- MQTT Last Will --- x 

- System for the monthly report --- Petra Summer wants a monthly report for the city council --- x

- Detect outdated sensor readings even when the device is still connected --- MQTT timestamps and timeout monitoring (Module 6) --- x

- keep the possibility open to add additional sensors --- plan accordingly --- 




Space 1 for initial edits:

[Bild aus dem SciEbo-Dokument entfernt]


Space 2 for initial edits:

[Bild aus dem SciEbo-Dokument entfernt]


Space 3 for initial edits:


