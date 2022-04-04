Dieser Quick-Start Guide richtet sich an Lehrkräfte, welche lernen möchten
wie sie ihr Lernsystem einrichten können.

# Ein Lernsystem vorbereiten

Ein Lernsystem besteht grundsätzlich aus:
- **einem** Controller (Raspberry PI, Docker Container)
- **einem oder mehreren** Lern-Objekt(en)

[[/images/TopLevel_Arch.svg|Arch]]

## Controller

[[/images/Controller.svg|Controller]]

Der Controller bietet mehrere Dienste an.
- MQTT Broker → Für die Kommunikation mit den Lern-Objekt(en)
- Node-Red → Benutzeroberfläche
- NTP Server → Um Tasmota eine Aktuelle zeit zur Verfügung zu stellen

Zum Hosten des Controllers bieten sich ihnen mehrere Optionen:
- [Direkt Installation auf Raspberry Pi](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Pi-Setup)
- [Docker Container (auch auf Raspberry Pi möglich)](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Docker-Setup)
- Direkt Installation auf anderen Linux Systemen **(nicht empfohlen)** Nutzen sie stattdessen Docker.

Um das Lern-Objekt in die Node-Red Umgebung des Controllers einzubinden wird eine Konfigurationsdatei benötigt. 
<br/>[Alle Informationen  zum Erstellen dieser finden sie hier.](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Setup-Hardware-Config-File)

## Lern-Objekt

[[/images/Lernobject.svg|Lernobject]]

Als Lern-Objekt können verschiedene elektronische Geräte verwendet werden.
<br>Die **einzigste Bedingung** ist, dass das Gerät über MQTT kommunizieren kann.

Sollte die Option bestehen, so empfehle ich die Verwendung von [Tasmota](https://tasmota.github.io/docs/) hierfür. Eine Referenz für das Tasmota Setup finden Sie [hier](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Tasmota-Setup).

Sollten Sie Tasmota nicht verwenden können oder wollen, dann müssen Sie selbst mit ihrem gewähltem System die MQTT Kommunikation mit dem [Controller](#Controller) umsetzen.

Beispiele für Lern-Objekte:
- IoT Tor
- Bienenstock Überwachung
- IoT Gartenanlage
- Smart Lampe
- Co2 Überwachung

## System Übersicht

[[/images/Netzwerk.svg|Netzwerk]]