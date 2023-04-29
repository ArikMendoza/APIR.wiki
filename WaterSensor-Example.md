```cpp
#include "WaterSensor.h"

WaterSensor sensor(A1);

void setup() {
  sensor.setup();
}

void loop() {
  // WaterLevel: EMPTY, SMALL, MEDIUM, LARGE
  WaterLevel level = sensor.getLevel();
}
```

Here's an example of how the water level works. https://youtu.be/GnD-hRnWFLA?t=169