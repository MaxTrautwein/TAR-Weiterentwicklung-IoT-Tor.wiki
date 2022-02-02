# eletechsup N4D8B08 - 8I50 Multifunction RS485 Relay Board

[[/images/eletechsup_N4D8B08.jpg|eletechsup N4D8B08]]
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

Nachricht Aufbau:
```
[1 Byte Adresse] [1 Byte Funktion] [2 Byte Register] [2 Byte Wert]
```
`[1 Byte Adresse]` Die adresse des Moduls --> `0x01`
<br/>`[1 Byte Funktion]` die Funktion --> `0x06`
<br/>`[2 Byte Register]` Auswahl des Relais `0x00 0x01` bis `0x00 0x08` für Relais 1 bis Relais 8 

<table>
<thead>
  <tr>
    <th colspan="2"> <pre><code>[2 Byte Wert]</code></pre> 
    <br></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Aus Schalten</td>
    <td>0x02 0x00</td>
  </tr>
  <tr>
    <td>Aus Schalten</td>
    <td>0x02 0x00</td>
  </tr>
  <tr>
    <td>Puls für 1 sekunde</td>
    <td>0x05 0x00</td>
  </tr>
  <tr>
    <td>Puls für n sekunden</td>
    <td><pre><code>0x06 [1 Byte Sekunden als hex]
    5s  --> 0x06 0x05
    10s --> 0x06 0x0A</code></pre> </td>
  </tr>
  <tr>
    <td>Toggle</td>
    <td>0x03 0x00</td>
  </tr>
  
</tbody>
</table>




Beispiele:
```
Relais 1 Ein:
0x01 0x06 0x00 0x01 0x01 0x00

Relais 1 Aus:
0x01 0x06 0x00 0x01 0x02 0x00

Relais 8 Ein:
0x01 0x06 0x00 0x08 0x01 0x00

Relais 8 Aus:
0x01 0x06 0x00 0x08 0x02 0x00
```

## 0x10 Schreibe Mehrere

Scheint nicht unterstützt 

## 0x03 Lese Register
Nachricht Aufbau:
```
[1 Byte Adresse] [1 Byte Funktion] [2 Byte Register Start] [2 Byte Register anzahl]
```
`[1 Byte Adresse]` Die adresse des Moduls --> `0x01`
<br/>`[1 Byte Funktion]` die Funktion --> `0x03`
<br/>`[2 Byte Register Start]` Das erste Register welches ausgelesen werden soll
<br/>`[2 Byte Register anzahl]` Die anzahl der zu lesenden register **(es wird nur `0x00 0x001` unterstützt. d.h.: nur ein Register)**


Aufbau der Antwort:
```
[1 Byte Adresse] [1 Byte Funktion] [2 Byte Mystery] [2 Byte Register] 
```
`[1 Byte Adresse]` Die adresse des Moduls --> `0x01`
<br/>`[1 Byte Funktion]` die Funktion --> `0x03`
<br/>`[2 Byte Mystery]` ??? immer `0x02 0x00`
<br/>`[2 Byte Register]` ??? --> An: `0x01 0x79` | Aus: `0x00 0xB8`

Beispiele:
```
Lese Status Relais 1
Tx: 0x01 0x03 0x00 0x01 0x00 0x01

Rx Wenn Relais 1 An:
0x01 0x03 0x02 0x00 0x01 0x79

Rx Wenn Relais 1 Aus:
0x01 0x03 0x02 0x00 0x00 0xB8
```

## 0x05 Write Coil

Scheint nicht unterstützt 


## Quellen / Weitere Referenzen

https://www.mikrocontroller.net/topic/465944 Enthält einige informationen. Jedoch sind nicht alle punkte funktional auf dem bord welches ich in verwendung habe.