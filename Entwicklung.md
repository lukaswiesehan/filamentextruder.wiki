## Temperaturregelung

### Aufbau

Zu Beginn wird die Basishardware des Systems zusammengebaut, sodass der Extruder mit seiner Aktorik und Sensorik an einen Controller angeschlossen werden kann.
- Extruder-Kit nach Anleitung montieren
- PT100 in die vorgesehene Bohrung einsetzen und mit einer Madenschraube fixieren
- PT100 an `F-` und `F+` des Signalverstärkers anschließen
- Die Heizpatronen in die vorgesehenen Bohrungen einsetzen und mit Madenschrauben fixieren
- Heizpatronen an jeweils ein Mosfet-Modul anschließen
- Mosfet-Module mit `24 V` Eingangsspannung versorgen

### Auslesen des PT100

Zur initialen Entwicklung der Temperaturregelung wird der Einfachheit halber ein Arduino Uno verwendet. Hierzu wird der Arduino über USB mit einem Computer und über den SPI-Bus mit dem Temperatur-Sensorsignalverstärker verbunden. Dieser wird an `5 V` und `GND` des Arduinos und mit den Pins `SDI`, `SDO`, `CS` und `CLK` an vier beliebige Digitalpins des Arduinos angeschlossen. Mithilfe der Bibliothek `[Adafruit_MAX31865.h](https://github.com/adafruit/Adafruit_MAX31865)`, die speziell für den Sensorsignalverstärker entwickelt wurde, kann nun ganz einfach die Temperatur am PT100 gemessen werden.

```c++
//Include libraries
#include <Adafruit_MAX31865.h>

//Define temperature sensor pins 
#define MAX31865_CS 7 //Any digital pin
#define MAX31865_DI 8 //Any digital pin
#define MAX31865_DO 9 //Any digital pin
#define MAX31865_CLK 10 //Any digital pin  

//Define PT100 parameters
#define RREF 430.0
#define RNOMINAL 100.0

//Declare temperature sensor 
Adafruit_MAX31865 pt100(MAX31865_CS, MAX31865_DI, MAX31865_DO, MAX31865_CLK);

void setup() {
  Serial.begin(9600);
  pt100.begin(MAX31865_2WIRE);
}

void loop() {
  Serial.println(pt100.temperature(RNOMINAL, RREF));
}
```

### Ansteuerung der Heater

Die drei Mosfet-Module zur Ansteuerung der Heizpatronen werden ebenfalls jeweils an `5 V` und `GND` des Arduinos angelegt. Außerdem wird jedes Modul mit dem Signal-Pin an einen [PWM](https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/)-Ausgang des Arduinos gelegt.

### PID-Regelung

## Wicklungsmechanismus

## Finite State Machine

## HMI