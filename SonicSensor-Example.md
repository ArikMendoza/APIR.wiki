```cpp
#include "SonicSensor.h"

#define TRIG_PIN 1
#define ECHO_PIN 2

SonicSensor sensor(TRIG_PIN, ECHO_PIN);

void setup() {
  sensor.setup();
}

void loop() {
  //NOTE: sensor.begin() must be called first before accessing the distance!!!
  sensor.begin();

  int cm = sensor.getDistance(CENTIMETERS);
  int inch = sensor.getDistance(INCHES);
  int meters = sensor.getDistance(METERS);
}
```