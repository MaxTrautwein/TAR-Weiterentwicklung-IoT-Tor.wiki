Für die grundlegende Bedienung empfehle ich die offizelle [Youtube playlsit von Node-Red](https://www.youtube.com/watch?v=veiNb6Y0ERg&list=PLyNBB9VCLmo1hyO-4fIZ08gqFcXBkHy-6&index=2). _(das Wichtigste findet sich in Video 2 - 9)_

Im weiteren gehe ich davon aus, dass Ihnen die oberen grundlegenden Funktionsweisen bereits bekannt sind.

# Mehr als nur ein eingangs Port

[[/images/MultiInputSample.png|beispielbild]]

Die grundlegende Erweiterung dieses Projekts ist die Unterstützung von mehr als nur einem Eingangs Ports in Node-Red.
Diese Erweiterung öffnet die Tür zur intuitiven Implementierung von grundlegenden Logik Bausteinen.

# Ein & Ausgänge

Zur Kommunikation zwischen dem Editor und der Hardware wird [MQTT](https://mqtt.org/) verwendet.
Nachrichten in MQTT werden in _Gruppen_ genannt `Topics` versand. Dabei sind the _Informationen_ genannt `Payload` als text formatiert.

Beispiel:
<table border="1">
      <tbody>
        <tr>
          <td><b>Topic</b></td>
          <td> <code>stat/dev/test/RESULT</code></td>
        </tr>
        <tr>
          <td><b>Payload</b></td>
          <td> <code>{"Switch1":{"Action":"ON"}}</code></td>
        </tr>
      </tbody>
    </table>

Die oben gezeigte Beispiels Nachricht sagt aus dass `Schalter1` geschlossen wurde.
Zur Verarbeitung mit logischen Verknüpfungen muss diese Nachricht in `True` / `False` Wertigkeiten übersetzt werden.

Dazu können die IO Nodes verwendet werden:

[[/images/IOnodesOverview.png|Eingans Ausgangsnode]]

Die Funktion dieser Nodes basiert auf einer hardware Config Datei.
Diese sollte ihnen zur Verfügung gestellt werden. 
<br/> Bsp.: [DevSetup.json](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Configs/Setup/DevSetup.json)

_(Alternativ erfahren Sie [hier](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Setup-Hardware-Config-File) wie sie einen solche Datei erstellen können)_

## Einfügen der Configuration node
Beim Erstmaligem einfügen von einer IO Node muss eine `hardware-config` erstellt werden.
Dazu wird das oben beschriebene `.json` Dokument benötigt.

<details>
<summary>
Schritt für Schritt Anleitung hier
</summary>

Öffnen sie das Konfigurations Fenster der Input oder Output node

[[/images/addConfigPrompt.png|Konfig Fenster Eingansnode]]

Und klicken sie auf den Stift um eine neu hinzuzufügen.

[[/images/editConfigNode.png|Konfig Fenster hardware-config node]]

in das Feld `Config` fügen Sie dann den Inhalt der Datei `*.json` ein.
Durch den Klick auf hinzufügen ist der Prozess abgeschlossen.

Für alle weiteren Fälle können Sie nun die Datei aus dem dropdown Menü auswählen.
</details>

## Input Node

Input Nodes Setzen Nachrichten welche über MQTT versendet werden in `True`/`False` Zustände um.

Der Eingang sollte mit einer `mqtt in` node verbunden werden.
Dabei soll die node alle Topics empfangen. Um das zu erreichen kann `#` als topic eingetragen werden.

_[Details zu Wildecards können sie in der Spezifikation nachlesen.](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html#_Toc3901242)_


## Output Node

Output nodes ermöglichen die Umsetzung von `True`/`False`Wertigkeiten auf MQTT Nachrichten.

Hier sollte der Ausgang mit einer `mqtt out` node verbunden sein.


# Erste Schritte & Experimentier Vorlagen

Lesen, Sehen und Hören ist gut, aber durch selbst experimentieren lernt man immer noch am meisten.

### Beispiele Importiren
Die unten genanten Beispiele können sie ganz einfach in ihr Setup Importiren.

[[/images/Import_main_ano.png|Import_main]]

1. Hauptmenü in der oberen rechten ecke öffnen
2. Auf `Import` Klicken

Es öffnet sich der folgende Import Dialog:
[[/images/Import_view.png|Import_view]]

Nun haben sie Die Wahl zwischen zwei Optionen um die Vorlage zu Importiren.
- Wenn Sie sich die Vorlage Heruntergeladen haben, so können sie diese über den Knopf `Datei für Import auswählen` auswählen.
- Alternativ können sie den Inhalt der Vorlage in ihre Zwischenablage Kopieren und un dem rötlich gefärbten Feld in der Mitte einfügen.

Mit dem Klick auf `Import` in der Rechten unteren Ecke wird das Beispiel ihrem Editor Hinzugefügt

## Editor Nodes Beispiel

Beispiel aller hinzugefügter Nodes zum testen im Editor

https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Templates/Editor_AllNodesSample.json

[[/images/EditorNodesSample.png|EditorNodesSample]]

## Web Interface Nodes Beispiel

Beispiel aller hinzugefügter Nodes mit Steuerung über das WebInterface.
Einschließlich graphischer Darstellung des zeitlichen Verlaufs.

https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Templates/Web_AllNodesSample.json

[[/images/WebInterfaceNodesSample.png|WebInterfaceNodesSample]]

## MQTT Beispiel

Beispiele zum einstig in MQTT Kommunikation.

https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Templates/MQTT_Intro.json

[[/images/MQTTSample.png|MQTTSample]]

## eletechsup N4D8B08 Relay Board Web Interface Beispiel

Steuerung des [eletechsup N4D8B08 - 8I50 Multifunction RS485 Relay Board](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/eletechsup_RelayBoard) über ein Web Interface.
Benötigt die [Tasmota Erweiterung](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Tasmota-ModbusBridge)

https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Templates/RelayBoard_WebInterface.json

[[/images/RelayBoard.png|RelayBoard]]

## System Demo

System Demonstrations Flow.

https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Templates/SystemDemo.json

[[/images/SystemDemo.png|SystemDemo]]
