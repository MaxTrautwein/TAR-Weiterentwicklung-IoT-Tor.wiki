https://github.com/MaxTrautwein/Tasmota/tree/modbus_bridge_b

# Modbus-Bridge Konfigurieren
Web interface...

# MQTT Kommunikation

## Konfiguration

## Daten Senden

## Rx
Die Modbus-Bridge prüft ständig ob Daten über den Modbus empfangen wurden.

### Fehlerfreie Daten
Sollen Daten korrekt Empfangen werden so werden sie im folgendem JSON Format übertragen:
```json
{"Address": "0x<add>","Function": "0x<func>","Status":"<status>","Data": [<arrayOfBytes>]}
```
`<add>` Enthält die Addresses
<br/>`<func>` Enthält den Funktionscode
<br/>`<status>` den [EC]()//TODO
<br/>`<arrayOfBytes>` Ist eine Liste aller weiterer empfangener Bytes


### Fehlerhafte Daten / Empfang
Sollte Beim empfangen ein Fehler festgestellt werden so wird ein Fehlerbotschaft übertragen:
```
ERROR - ModbusRx  ec: <EC> ; cnt: <CNT>
```
Hierbei beschriebt `<CNT>` die Anzahl der empfangenen Bytes und `<EC>` den Fehler Code.

Derzeit [(TasmotaModbus-1.2.0)](https://github.com/MaxTrautwein/Tasmota/blob/modbus_bridge_b/lib/lib_basic/TasmotaModbus-1.2.0/src/TasmotaModbus.cpp#L98) bestehen die folgenden Fehlercodes:
- (0)   No error
- (1)   Illegal Function
- (2)   Illegal Data Address
- (3)   Illegal Data Value
- (4)   Slave Error
- (5)   Acknowledge but not finished (no error)
- (6)   Slave Busy
- (7)   Not enough data
- (8)   Memory Parity error
- (9)   crc error
- (10)  Gateway Path Unavailable
- (11)  Gateway Target device failed to respond
