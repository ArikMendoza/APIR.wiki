```cpp
#include "WaterSensor.h"

WaterSensor sensor(A1);

void setup() {
  sensor.setup();
}

void loop() {
  WaterLevel level = sensor.getLevel();
}
```

Here's how the water level works. https://youtu.be/GnD-hRnWFLA?t=169