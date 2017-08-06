BLE-Charakteristiken im Bodensensor-Service 0x2011 mit UUID:

* 0x2012: bool [15]: sensor connected [read]
* 0x2013: bool [15]: sensor enabled [read,write]
* 0x2014: uint16_t [15]: raw sensor pulse counter values [read,subscribe]
* 0x2015: uint16_t [15]: trigger threshold values [read,write]
* 0x2016: bool [15]: sensor triggered [read,subscribe]

Beispiel:

* 0x2012: bin 0111 1111 1111 1111, heißt: 15 Sensoren sind verbunden
* 0x2014: 30 mal 0x00: Kein Sensor misst irgendwelche Pulse
* 0x2014: 0x00FF, 28 mal 0x00: Sensor 1 misst 255 Pulse
