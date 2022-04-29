# Arduino

## Code explanation

### Setup

This function is loaded once when raspberry pico boots.
```c
void setup() 
{
  //Set bauds rate for serial communication
  Serial.begin(115200);
  //Set EEPROM (emulated) size (in bytes)
  EEPROM.begin(512);

  //Reset all pins
  pinMode(PIN_SEGMENT_A, OUTPUT);
  digitalWrite(PIN_SEGMENT_A, LOW);
  pinMode(PIN_SEGMENT_B, OUTPUT);
  digitalWrite(PIN_SEGMENT_B, LOW);
  pinMode(PIN_SEGMENT_C, OUTPUT);
  digitalWrite(PIN_SEGMENT_C, LOW);
  pinMode(PIN_SEGMENT_D, OUTPUT);
  digitalWrite(PIN_SEGMENT_D, LOW);
  pinMode(PIN_SEGMENT_E, OUTPUT);
  digitalWrite(PIN_SEGMENT_E, LOW);
  pinMode(PIN_SEGMENT_F, OUTPUT);
  digitalWrite(PIN_SEGMENT_F, LOW);
  pinMode(PIN_SEGMENT_G, OUTPUT);
  digitalWrite(PIN_SEGMENT_G, LOW);
  pinMode(PIN_SEGMENT_DP, OUTPUT);
  digitalWrite(PIN_SEGMENT_DP, LOW);

  pinMode(TRIGGER_PIN, OUTPUT);
  digitalWrite(TRIGGER_PIN, LOW);
  pinMode(ECHO_PIN, INPUT);
}
```

This function is called every x seconds depending on delay value

```c
void loop() 
{
  //Code here...
  delay(x);
}
```

### Inside loop function
```c
get_limit_distance(); //Get saved distance located in emulated EEPROM

//Initiates a distance measurement by sending a 10µs HIGH pulse on the TRIGGER pin
digitalWrite(TRIGGER_PIN, HIGH);
delayMicroseconds(10);
digitalWrite(TRIGGER_PIN, LOW);

//Measures the time between the ultrasound pulse and its echo (if available)
long measure = pulseIn(ECHO_PIN, HIGH, MEASURE_TIMEOUT);

//Calculating distance from measured time
float distance_mm = measure / 2.0 * SOUND_SPEED;

```
