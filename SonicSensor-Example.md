```cpp
#include "SonicSensor.h"

#define TRIG_PIN 1
#define ECHO_PIN 2

SonicSensor sensor(TRIG_PIN, ECHO_PIN);

void setup() {
  // This setups the sonic sensor.
  sensor.setup();
}

void loop() {
  // NOTE: sensor.begin() must be called first before accessing the the distance!!!
  sensor.begin();

  int cm = sensor.getDistance(CM);
  int inch = sensor.getDistance(INCHES);
}
```