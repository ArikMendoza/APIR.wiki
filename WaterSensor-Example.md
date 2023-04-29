```cpp
#include "WaterSensor.h"

#define WATER_SENSOR_PIN A1

WaterSensor sensor(WATER_SENSOR_PIN);

void setup() {
  sensor.setup();
}

void loop() {
  WaterLevel level = sensor.getLevel();
}
```

Here's how the water level works. https://youtu.be/GnD-hRnWFLA?t=169