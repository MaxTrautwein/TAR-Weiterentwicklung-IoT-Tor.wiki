Dieser Quick-Start Guide richtet sich an Lehrkräfte, welche lernen möchten
wie sie ihr Lernsystem einrichten können.

# Ein Lernsystem vorbereiten

Ein Lernsystem besteht grundsätzlich aus:
- **einem** Controller (Raspberry PI, Docker Container)
- **einem oder mehreren** Lern-Objekt(en)

## Contoller
Der Controller bietet mehrere Dienste an.
- MQTT Brocker -> Für die Kommunikation mit den Lern-Objekt(en)
- Node-Red -> Benutzer Oberfläche

## Lern-Objekt
Als Lern-Objekt können verschiedene elektronische Geräte verwendet werden.
<br>Die **einzigste Bedingung** ist dass das gerät über MQTT Kommunizieren kann.

Sollte die option bestehen, so empfehle ich die Verwendung von [Tasmota](https://tasmota.github.io/docs/) hierfür. Eine Referenz für das Tasmota Setup finden sie [hir](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Tasmota-Setup).

Sollten sie Tasmota nicht verwenden können oder wollen, dann müssen sie selbst mit ihrem gewähltem system die MQTT Kommunikation mit dem [Controller](#contoller) umsetzen.

Beispiele für Lern-Objekte:
- IoT Tor
- Bienenstock Überwachung
- IoT Gartenanlage
- Smart Lampe
- Co2 Überwachung
