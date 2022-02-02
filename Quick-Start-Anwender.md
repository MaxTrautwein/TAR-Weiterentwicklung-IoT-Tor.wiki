Für die grundlegende Bedinung empfele ich die Offizelle [Youtube playlsit von Node-Red](https://www.youtube.com/watch?v=veiNb6Y0ERg&list=PLyNBB9VCLmo1hyO-4fIZ08gqFcXBkHy-6&index=2). _(das wichtigste findet sich in Video 2 - 9)_

Im weiteren gehe ich davon aus dass ihnen die oberen grundlegenden funktionsweisen breits bekannt sind.

# Mehr als nur ein eingangs Port

[[/images/MultiInputSample.png|beispiels bild]]

Die grundlegende Erweiterung dieses Projekts ist die unterstüczung von mehr als nur einem Eingangs Ports in Node-Red.
Diese Erweiterung öffnet die Tür zur intuitiven Implementirung von grundlegenden Logik bausteinen.

# Ein & Ausgänge

Zur Kommunkation zwichem dem Editor und der Hardware wird [MQTT](https://mqtt.org/) verwendet.
Nachrichten in MQTT werden in _Gruppen_ gennat `Topics` versant. Dabei sind the _Informatinen_ gennat `Payload` als text formatirt.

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

Die oben gezeigte beispiels Nachricht sagt aus dass `Schalter1` Geschlossen wurde.
Zur verarbeitung mit logischen verknüpfungen muss diese Nachricht in `True` / `False` wertichkeiten übersetzt werden.

Dazu können die IO Nodes verwendet werden
[[/images/IOnodesOverview.png|Eingans Ausgangsnode]]

Die funktion dieser Nodes barird auf einer hardware Config datei.
Diese sollte ihnen zur verfügung gestellt werden. _(Alternative erfaren sie [hir](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Setup-Hardware-Config-File) wie sie einen solche Datei erstellen können)_
