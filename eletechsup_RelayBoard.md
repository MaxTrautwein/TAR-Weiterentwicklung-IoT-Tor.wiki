# eletechsup N4D8B08 - 8I50 Multifunction RS485 Relay Board

TODO Add Picture

Zu diesem Relay Board welches in China Produziert wird gibt es leider keine offizielle Dokumentation.

## Allgemeines
Für die Kommunikation mit dem Modul wird Modbus-RTU Verwendet.

Für informationen über die einzelnen Befehle empfehle ich https://www.simplymodbus.ca/FAQ.htm.
Diese seite enthält detaillierte informationen über die einzelnen befehle.

### Konfiguration
<table>
  <tr>
    <td>Baud</td>
    <td>9600</td>
  </tr>
  <tr>
    <td>Data</td>
    <td>8</td>
  </tr>
   <tr>
    <td>Stop</td>
    <td>1</td>
  </tr>
   <tr>
    <td>Parity</td>
    <td>None</td>
  </tr>
</table>

Für die Aufgeführten Befehle wir angenommen dass das Modul die Adresse `0x01` besitzt.

## Bekannte Befehle für das Modbus Modul

Die hier gelisteten befehle sind ohne CRC. Sollten sie diese manuell über ein Terminal Programm senden wollen, so müssen sie noch den 16 bit CRC Manuell Berechnen.

## 0x06 Set Register

<table>
<thead>
  <tr>
    <th>Beschreibung</th>
    <th>An/Aus</th>
    <th>Befehl</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">Relais 1</td>
    <td>An</td>
    <td>`01 06 00 01 01 00`<br></td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>`01 06 00 01 02 00`</td>
  </tr>
  <tr>
    <td rowspan="2">Relais 2</td>
    <td>An</td>
    <td>``</td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>``</td>
  </tr>
  <tr>
    <td rowspan="2">Relais 3</td>
    <td>An</td>
    <td>``</td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>``</td>
  </tr>
  <tr>
    <td rowspan="2">Relais 4</td>
    <td>An</td>
    <td>``</td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>``</td>
  </tr>
  <tr>
    <td rowspan="2">Relais 5</td>
    <td>An</td>
    <td>``</td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>``</td>
  </tr>
  <tr>
    <td rowspan="2">Relais 6</td>
    <td>An</td>
    <td>``</td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>``</td>
  </tr>
  <tr>
    <td rowspan="2">Relais 7</td>
    <td>An</td>
    <td>``</td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>``</td>
  </tr>
    <tr>
    <td rowspan="2">Relais 8</td>
    <td>An</td>
    <td>``</td>
  </tr>
  <tr>
    <td>Aus</td>
    <td>``</td>
  </tr>
</tbody>
</table>
