# Constructors
```cpp
SonicSensor::SonicSensor(unsigned int trigPin, unsigned int echoPin);
```

# Functions
## setup
```cpp
void setup()
```
#### This function setups the ultrasonic sensor.

## getPin
```cpp
int getPin()
```
#### This function returns the TRIG pin.

## getEchoPin
```cpp
int getEchoPin()
```
#### This function returns the ECHO pin.

## begin
```cpp
void begin()
```
#### This function makes the TRIG shoot out ultrasonic sound.

## getDuration
```cpp
int getDuration()
```
#### This function returns the duration of the ultrasonic sound.

## getDistance
```cpp
int getDistance(MeasureType type)
```
#### This function returns the distance.
#### Possible Measure Types: CENTIMETERS, INCHES, METERS