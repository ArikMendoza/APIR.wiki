```cpp
#include "BetterServo.h"

#define SERVO_PIN 1

BetterServo servo(SERVO_PIN);

void setup() {
  servo.setup();
  servo.rotate(CENTER);
}

void loop() {
  servo.rotate(RIGHT);
  delay(1000);
  servo.rotate(CENTER);
  delay(1000);
  servo.rotate(LEFT);
  delay(1000);
}

```