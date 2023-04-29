```cpp
#include "SonicSensor.h"

SonicSensor sensor(1, 2);

void setup() {
  sensor.setup();
}

void loop() {
  //NOTE: sensor.begin() must be called first before accesing the distance!!!
  sensor.begin();

  int cm = sensor.getDistance(CM);
  int inch = sensor.getDistance(INCHES);
}
```