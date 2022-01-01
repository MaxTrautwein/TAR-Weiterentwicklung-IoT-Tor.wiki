# Generell

Die `Setup Config Datei` is eine `.json` Datei welche die Ein- und Ausgänge in einen Setup (z.b.: IoT Tor , IoT Garden , ...) definiert.

[Dies ist ein beispiel einer solchen Setup Config Datei.](https://github.com/MaxTrautwein/TAR-Weiterentwicklung-IoT-Tor/blob/master/Doc/Configs/Setup/DevSetup.json)

_`.json` wurde als dateiformat gewält da dies für die verwendung mit javascript am geeignetsten ist sowie da `.json` sehr leicht verständlich ist._

# Verwendungszwecke

- `hardware-config` Node
- (Geplant) Webinterface
- (Geplant) Simulation

# Aufbau

Auf der Obersten Ebene befinden sich 3 Einträge:

- Name (Wert: string) _Enthält den Namen des Setups z.b.: IoT Tor_
- Input (Wert: Array of Object) _Liste aller Eingänge (Sensoren, Taster, ...)_
- Output (Wert: Array of Object) _Liste aller Ausgänge (LED's, Motoren, ...)_

## Definition Eingang / Ausgang

<style>
        .nc {color: #6600cc;}
        .true {color: #009901;}
        .false {color: #9A0000;}
        .header {background-color: silver;font-weight:bold;}
        .rowhelp {background-color: #f9f9f9;}
</style>
<table border="1">
      <tbody>
        <tr class="header">
          <td>Name</td>
          <td>Optional / Pflicht</td>
          <td>&nbsp;Beschribung</td>
        </tr>
        <tr>
          <td>Name</td>
          <td>Pflicht</td>
          <td>Name des Ein- / Ausgangs<br>
          </td>
        </tr>
        <tr>
          <td><span class="treeIcon open" role="presentation"></span><span class="treeLabel stringLabel"data-level="2">Description</span></td>
          <td>Pflicht</td>
          <td>Nähere beschribung des Ein- / Ausgangs </td>
        </tr>
        <tr>
          <td><span class="treeIcon open" role="presentation"></span><span class="treeLabel stringLabel"data-level="2">Topic</span></td>
          <td>Pflicht </td>
          <td>Topic auf welcher empfangen / gesendet werden soll<br>
          </td>
        </tr>
        <tr>
          <td><span class="treeIcon open" role="presentation"></span><span class="treeLabel stringLabel"data-level="2">Interpreter</span></td>
          <td>Pflicht </td>
          <td>Interpreter welcher verwendet werden soll (Auswahl aus liste)<br>
          </td>
        </tr>
        <tr>
          <td><span class="treeIcon theme-twisty" role="presentation"></span><span class="treeLabel objectLabel" data-level="2">payload</span></td>
          <td>Abhängig vom&nbsp; <span class="treeIcon open" role="presentation"></span><span class="treeLabel stringLabel" data-level="2">Interpreter</span> </td>
          <td>Daten welche der Interpreter senden soll<br>
          </td>
        </tr>
      </tbody>
</table>

## Interpreter

### Eingänge

- `PulseTrue`
- `SwitchModeOnOFF`

### Ausgänge

- `DoubleOnTrue`
 <br>`payload` wird benötigt.
- `SingleOnTrue`
 <br>`payload` wird benötigt.