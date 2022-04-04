# eletechsup N4D8B08 - 8I50 Multifunction RS485 Relay Board

[[/images/eletechsup_N4D8B08.jpg|eletechsup N4D8B08]]

## Allgemeines
Für die Kommunikation mit dem Modul wird Modbus-RTU Verwendet.

Für Informationen über die einzelnen Befehle empfehle ich https://www.simplymodbus.ca/FAQ.htm.
Diese Seite enthält detaillierte Informationen über die einzelnen Befehle.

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

Für die Aufgeführten Befehle wird angenommen, dass das Modul die Adresse `0x01` besitzt.

## Register
<table>
      <tbody>
        <tr>
          <td>Register address</td>
          <td>Register contents</td>
          <td>Number of bytes</td>
          <td>Register value</td>
        </tr>
        <tr>
          <td>0x0001 - 0x0008<br>
          </td>
          <td>Output port<br>
            status<br>
          </td>
          <td>2<br>
          </td>
          <td>0x0000 Relay Close<br>
            0x0001 Relay Open<br>
          </td>
        </tr>
        <tr>
          <td>0x0081 - 0x0088<br>
          </td>
          <td>Input port<br>
            status<br>
          </td>
          <td>2<br>
          </td>
          <td>0X0000 Input Off<br>
            0X0001 Input On<br>
          </td>
        </tr>
        <tr>
          <td>0x00FD<br>
          </td>
          <td>I/O Linking <br>
          </td>
          <td>2<br>
          </td>
          <td>0x0000 Unrelated<br>
            0x0001 Self-locking relationship (default)<br>
            0x0002 Interlocking relationship<br>
            0x0003 Momentary relationship<br>
            Other values are the same as 0<br>
          </td>
        </tr>
        <tr>
          <td>0x00FE<br>
          </td>
          <td>Baud rate<br>
          </td>
          <td>2<br>
          </td>
          <td>0:1200<br>
            1:2400 <br>
            2:4800<br>
            3:9600（default）<br>
            4:19200<br>
            5: Factory reset<br>
          </td>
        </tr>
      </tbody>
    </table>


## Bekannte Befehle für das Modbus Modul

Die hier aufgelisteten Befehle sind ohne CRC. Sollten Sie diese manuell über ein Terminalprogramm  senden wollen, so müssen sie noch den 16 bit CRC manuell berechnen.

## 0x01 Read Coil Status
Scheint nicht unterstützt 

## 0x02 Read Input Status
Scheint nicht unterstützt 

## 0x03 Lese Register

Nachricht Aufbau:
```
[1 Byte Adresse] [1 Byte Funktion] [2 Byte Register Start] [2 Byte Register anzahl]
```
`[1 Byte Adresse]` Die adresse des Moduls --> `0x01`
<br/>`[1 Byte Funktion]` die Funktion --> `0x03`
<br/>`[2 Byte Register Start]` Das erste Register welches ausgelesen werden soll
<br/>`[2 Byte Register anzahl]` Die anzahl der zu lesenden register

Aufbau der Antwort:
```
[1 Byte Adresse] [1 Byte Funktion] [2 Byte Mystery] [2 Byte Register] 
```
`[1 Byte Adresse]` Die adresse des Moduls --> `0x01`
<br/>`[1 Byte Funktion]` die Funktion --> `0x03`
<br/>`[2 Byte Mystery]` ??? immer `0x02 0x00`
<br/>`[2 Byte Register]` ??? --> An: `0x01 0x79` | Aus: `0x00 0xB8`

### Relais Status
Register `0x00 0x00` bis `0x00 0x08`

### Input Register:
Register `0x00 0x81` bis `0x00 0x87`

### Spezielles:
<table>
      <tbody>
        <tr>
          <td>Name</td>
          <td>Register Start</td>
          <td style="height: 20px;">Register anzahl</td>
        </tr>
        <tr>
          <td>I/O Linking</td>
          <td>0x00 0xFD </td>
          <td>0x00 0x01</td>
        </tr>
        <tr>
          <td>Baud Lesem<br>
          </td>
          <td>0x00 0xFE<br>
          </td>
          <td>0x00 0x01<br>
          </td>
        </tr>
      </tbody>
    </table>


Beispiele:
```
Lese Status Relais 1
Tx: 0x01 0x03 0x00 0x01 0x00 0x01

Rx Wenn Relais 1 An:
0x01 0x03 0x02 0x00 0x01 0x79

Rx Wenn Relais 1 Aus:
0x01 0x03 0x02 0x00 0x00 0xB8
```

## 0x04 Read Input Registers
Scheint nicht unterstützt 

## 0x05 Force Single Coil 
Scheint nicht unterstützt 

## 0x06 Set Register

Nachricht Aufbau:
```
[1 Byte Adresse] [1 Byte Funktion] [2 Byte Register] [2 Byte Wert]
```
`[1 Byte Adresse]` Die adresse des Moduls --> `0x01`
<br/>`[1 Byte Funktion]` die Funktion --> `0x06`
<br/>`[2 Byte Register]` Auswahl des Relais `0x00 0x01` bis `0x00 0x08` für Relais 1 bis Relais 8 
<br/><br/>

### `[2 Byte Wert]`
<table>
      <tbody>
        <tr>
          <td>Name</td>
          <td>Bytes</td>
          <td>Bemerkung</td>
        </tr>
        <tr>
          <td>Anschalten</td>
          <td>0x01 0x00</td>
          <td>Relais bestromen</td>
        </tr>
        <tr>
          <td>Ausschalten</td>
          <td>0x02 0x00</td>
          <td>Relais Spannungsfrei</td>
        </tr>
        <tr>
          <td>Toggle</td>
          <td>0x03 0x00</td>
          <td>Toggle</td>
        </tr>
        <tr>
          <td>Latch</td>
          <td>0x04 0x00</td>
          <td>Nur dieses Relais</td>
        </tr>
        <tr>
          <td>Momentary</td>
          <td>0x05 0x00</td>
          <td>Puls für ~1 sekunde</td>
        </tr>
        <tr>
          <td>Puls für n sekunden</td>
          <td>
            <pre><code>0x06 [1 Byte Sekunden als hex]
    5s  --> 0x06 0x05
    10s --> 0x06 0x0A</code></pre>
          </td>
          <td><br>
          </td>
        </tr>
      </tbody>
</table>

### Spezielles
<table>
      <tbody>
        <tr>
          <td>Name</td>
          <td>Register</td>
          <td style="height: 20px;">Bytes</td>
          <td>Bemerkung</td>
        </tr>
        <tr>
          <td>Alle Relais An</td>
          <td>0x00 0x00</td>
          <td>0x07 0x00</td>
          <td>Alle Relais bestromen</td>
        </tr>
        <tr>
          <td>Alle Relais Aus</td>
          <td>0x00 0x00</td>
          <td>0x08 0x00</td>
          <td>Alle Relais Spannungsfrei</td>
        </tr>
        <tr>
          <td>I/O Unrelated<br>
          </td>
          <td>0x00 0xFD<br>
          </td>
          <td>0x00 0x00<br>
          </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>I/O Toggle<br>
          </td>
          <td>0x00 0xFD </td>
          <td>0x00 0x01</td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>I/O Latch </td>
          <td>0x00 0xFD </td>
          <td>0x00 0x02 </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>I/O Momentary </td>
          <td>0x00 0xFD </td>
          <td>0x00 0x03 </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>Baud 1200<br>
          </td>
          <td>0x00 0xFE<br>
          </td>
          <td>0x00 0x00<br>
          </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>Baud 2400</td>
          <td>0x00 0xFE </td>
          <td>0x00 0x01 </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>Baud 4800</td>
          <td>0x00 0xFE </td>
          <td>0x00 0x02 </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>Baud 9600</td>
          <td>0x00 0xFE </td>
          <td>0x00 0x03 </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>Baud 19200</td>
          <td>0x00 0xFE </td>
          <td>0x00 0x04 </td>
          <td><br>
          </td>
        </tr>
        <tr>
          <td>Factory Reset<br>
          </td>
          <td>0x00 0xFE </td>
          <td>0x00 0x05 </td>
          <td>Factory Reset<br>
          </td>
        </tr>
      </tbody>
    </table>


### Beispiele:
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

## 0x0F Force Multiple Coils

Scheint nicht unterstützt

## 0x10 Schreibe Mehrere

Pending Check
>0X10 function code (only supports 0x0001-0x0008 registers)

>Open all：01 10 00 01 00 08 10 01 00 01 00 01 00 01 00 01 00 01 00 01 00 01 00 89 3A

>Close Channels1-4：01 10 00 01 00 04 08 02 00 02 00 02 00 02 00 CB 5A

>Close Channels 5-8：01 10 00 05 00 04 08 02 00 02 00 02 00 02 00 3A 95



## Quellen / Weitere Referenzen

https://www.mikrocontroller.net/topic/465944 Enthält einige informationen. Jedoch sind nicht alle punkte funktional auf dem bord welches ich in verwendung habe.