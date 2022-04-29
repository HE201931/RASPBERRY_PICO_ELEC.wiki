# Arduino

## Code explanation

This function is loaded once when raspberry pico boots.
```c
void setup() 
{
  //Set bauds rate for serial communication
  Serial.begin(115200);
  //Set EEPROM (emulated) size (in bytes)
  EEPROM.begin(512);
}
```