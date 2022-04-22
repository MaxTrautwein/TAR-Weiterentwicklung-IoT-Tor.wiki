# Generell

Die `Setup Config Datei` ist eine `.json` Datei, welche die Ein- und Ausgänge in einen Setup (z.b.: IoT Tor , IoT Garden , ...) definiert.

Die Datei muss nur ein mal pro neuem Setup erstellt werden und kann dann immer im gleichen Zustand verteilt werden.


[Dies ist ein Beispiel einer solchen Setup Config Datei.](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Configs/Setup/DevSetup.json)

_`.json` wurde als Dateiformat gewählt, da dies für die Verwendung mit javascript am geeignetsten ist sowie da `.json` sehr leicht verständlich ist._

# Verwendungszwecke

- `hardware-config` Node
- (Geplant) Webinterface
- (Geplant) Simulation

# Aufbau

Auf der obersten Ebene befinden sich 3 Einträge:

- Name (Wert: string) _enthält den Namen des Setups z.b.: IoT Tor_
- Input (Wert: Array of Object) _Liste aller Eingänge (Sensoren, Taster, ...)_
- Output (Wert: Array of Object) _Liste aller Ausgänge (LED's, Motoren, ...)_

## Definition Eingang / Ausgang

<table border="1">
      <tbody>
        <tr class="header">
          <td>Name</td>
          <td>Optional / Pflicht</td>
          <td>&nbsp;Beschreibung</td>
        </tr>
        <tr>
          <td>Name</td>
          <td>Pflicht</td>
          <td>Name des Ein- / Ausgangs<br>
          </td>
        </tr>
        <tr>
          <td>Description</td>
          <td>Pflicht</td>
          <td>Nähere beschreibung des Ein- / Ausgangs </td>
        </tr>
        <tr>
          <td>Topic</td>
          <td>Pflicht </td>
          <td>Topic auf welcher empfangen / gesendet werden soll<br>
          </td>
        </tr>
        <tr>
          <td>Topic_alt</td>
          <td>Abhängig vom Interpreter</td>
          <td>Topic auf welcher alternativ empfangen / gesendet werden soll<br>
          </td>
        </tr>
        <tr>
          <td>Interpreter</td>
          <td>Pflicht </td>
          <td>Interpreter welcher verwendet werden soll (Auswahl aus liste)<br>
          </td>
        </tr>
        <tr>
          <td>payload</td>
          <td>Abhängig vom Interpreter</td>
          <td>Daten welche der Interpreter senden soll<br>
          </td>
        </tr>
        <tr>
          <td>payload_alt</td>
          <td>Abhängig vom Interpreter</td>
          <td>Alternatives payload</td>
        </tr>
        <tr>
          <td>arg</td>
          <td>Abhängig vom Interpreter</td>
          <td>Übergibt parameter an den Interpreter</td>
        </tr>
        <tr>
          <td>crc</td>
          <td>Abhängig vom Interpreter</td>
          <td>Zur Prüfung ob die Antwort von der erwarteten Anfrage stammt</td>
        </tr>
        <tr>
          <td>TruePattern</td>
          <td>Abhängig vom Interpreter</td>
          <td>Array von Bytes formatiert als Hex. Wenn zutreffend dann wird <code>True</code> übertragen</td>
        </tr>
        <tr>
          <td>FalsePattern</td>
          <td>Abhängig vom Interpreter</td>
          <td>Array von Bytes formatiert als Hex. Wenn zutreffend dann wird <code>False</code> übertragen</td>
        </tr>
        <tr>
          <td>PatternPos</td>
          <td>Abhängig vom Interpreter</td>
          <td>Beschreibt die Startposition ab welcher der Pattern gelten soll im <code>Data</code> Array der 
<a href="https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Tasmota-ModbusBridge#rx-antworten-empfangen">Modbus-Bridge rx Nachricht.</a></td>
        </tr>
      </tbody>
</table>

## Interpreter

### Eingänge

- `PulseTrue`
    <br>Sendet einen `True` Puls (`True` `False`) wenn eine beliebige Nachricht auf der `Topic` empfangen wird.
    <br>Verwendungszweck ButtonTopic `1` (https://tasmota.github.io/docs/Buttons-and-Switches/#buttontopic)
- `SwitchModeOnOFF`
    <br>Sendet `True` und `False` je nach Schalterstellung.
    <br>Die Schalternummer wird über `arg` festgelegt.
    <br>Ebenfalls muss die korrekte `Topic` auf welcher gelauscht wird eingestellt sein.
    <br>Verwendungszweck SwitchMode `1` & `2` (https://tasmota.github.io/docs/Buttons-and-Switches/#switchmode)
- `ModbusMatchData`
    <br>Sendet `True` und `False` je nach zutreffen der Muster.
    <br>Nur Nachrichten bei welchen der `LastRequest` Wert mit dem des `crc` übereinstimmen werden geprüft.
    <br>Mithilfe der `PatternPos` kann bestimmt werden ab welcher Position verglichen werden soll. Dabei steht einen `0` für ab der Ersten stelle im Array.
    <br>Verwendungszweck Auswerten von Modbus Nachrichten bei welchen anhand ihres Inhalts nicht direkt klar ist was diese bedeuten. (https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/wiki/Tasmota-ModbusBridge)

### Ausgänge

- `DoubleOnTrue`
    <br>Sendet das `payload` zwei mal auf der vorgegebenen `Topic` sofern `True` empfangen wird.
- `SingleOnTrue`
    <br>Sendet das `payload` ein mal auf der vorgegebenen `Topic` sofern `True` empfangen wird.
- `TrueFalseMessage`
    <br>Sendet das `payload` auf der vorgegebenen `Topic` wenn `True` empfangen wird.
    _<br>Sollte `Topic_alt` definiert sein, dann werden die daten der `payload_alt` auch darüber gesendet._
    <br>Wenn `False` empfangen wird, dann wir `payload_alt` auf der vorgegebenen `Topic` gesendet.

### Keiner der Interpreter passt ?
Sollte keiner der hier beschriebenen Interpreter für ihre Anwendung passend sein, so können [Sie hier eine Anfrage für einen zusätzlichen Interpreter  stellen.](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/issues/new/choose)