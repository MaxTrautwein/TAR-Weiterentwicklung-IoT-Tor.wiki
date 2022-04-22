Für die grundlegende Bedienung empfehle ich die offizelle [Youtube playlsit von Node-Red](https://www.youtube.com/watch?v=veiNb6Y0ERg&list=PLyNBB9VCLmo1hyO-4fIZ08gqFcXBkHy-6&index=2). _(das Wichtigste findet sich in Video 2 - 9)_

Im weiteren gehe ich davon aus, dass Ihnen die oberen grundlegenden Funktionsweisen bereits bekannt sind.

# Mehr als nur ein Eingangs-Port

[[/images/MultiInputSample.png|beispielbild]]

Die grundlegende Erweiterung dieses Projekts ist die Unterstützung von mehr als nur einem Eingangs Ports in Node-Red.
Diese Erweiterung öffnet die Tür zur intuitiven Implementierung von grundlegenden Logik-Bausteinen.

# Ein & Ausgänge

Zur Kommunikation zwischen dem Editor und der Hardware wird [MQTT](https://mqtt.org/) verwendet.
Nachrichten in MQTT werden in _Gruppen_ genannt `Topics` versand. Dabei sind die _Informationen_, genannt `Payload`, als Text formatiert.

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

Die oben gezeigte Beispielnachricht sagt aus, dass `Schalter1` geschlossen wurde.
Zur Verarbeitung mit logischen Verknüpfungen muss diese Nachricht in `True` / `False` Wertigkeiten übersetzt werden.

Dazu können die IO Nodes verwendet werden:

[[/images/IOnodesOverview.png|Eingans Ausgangsnode]]

Die Funktion dieser Nodes basiert auf einer hardware Config Datei.
Diese sollte ihnen zur Verfügung gestellt werden. 
<br/> Bsp.: [DevSetup.json](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Configs/Setup/DevSetup.json)

_(Alternativ erfahren Sie [hier](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Setup-Hardware-Config-File) wie sie einen solche Datei erstellen können)_

## Einfügen der Configuration node
Beim erstmaligem Einfügen von einer IO Node muss eine `hardware-config` erstellt werden.
Dazu wird das oben beschriebene `.json` Dokument benötigt.

<details>
<summary>
Schritt für Schritt Anleitung hier.
</summary>

Öffnen sie das Konfigurationsfenster der Input oder Output node

[[/images/addConfigPrompt.png|Konfig Fenster Eingansnode]]

Und klicken sie auf das Stift Symbol um eine neue Konfigurationsnode hinzuzufügen.

[[/images/editConfigNode.png|Konfig Fenster hardware-config node]]

in das Feld `Config` fügen Sie dann den Inhalt der Datei `*.json` ein.
Durch den Klick auf hinzufügen ist der Prozess abgeschlossen.

Für alle weiteren Fälle können Sie nun die Datei aus dem dropdown Menü auswählen.
</details>

## Input Node

Input Nodes Setzen Nachrichten welche über MQTT versendet werden in `True`/`False` Zustände um.
Sie werden verwendet um Eingabegeräte wie z.b.: Schalter oder Taster an das System anzubinden

## Output Node

Output nodes ermöglichen die Umsetzung von `True`/`False`Wertigkeiten auf MQTT Nachrichten.
Sie werden verwendet um Verschiedene Ausgaben wie z.b.: Motoren, Relais oder Lampen zu Steuren.

# Erste Schritte & Experimentier Vorlagen

Lesen, sehen und hören ist gut, aber durch selbstständiges experimentieren lernt man immer noch am meisten.

### Beispiele zum Importieren
Die unten genannten Beispiele können Sie ganz einfach in ihr Setup importieren.

[[/images/Import_main_ano.png|Import_main]]

1. Hauptmenü in der oberen rechten Ecke öffnen
2. Auf `Import` Klicken

Es öffnet sich der folgende Import Dialog:
[[/images/Import_view.png|Import_view]]

Nun haben Sie die Wahl zwischen zwei Optionen um die Vorlage zu importieren.
- Wenn Sie sich die Vorlage heruntergeladen haben, so können Sie diese über den Knopf `Datei für Import auswählen` auswählen.
- Alternativ können Sie den Inhalt der Vorlage in ihre Zwischenablage kopieren und in dem rötlich gefärbten Feld in der Mitte einfügen.

Mit dem Klick auf `Import` in der rechten unteren Ecke wird das Beispiel ihrem Editor hinzugefügt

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

Beispiele zum Einstig in MQTT Kommunikation.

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
