# Arduino

## Code explanation

### Note : all functions are not explained (because their names are self-explanatory)
### Global variables

```c
//This enumeration exists in C# code (interface) and is used as header to parse data flowing on serial port
enum PAYLOAD_HELPER : byte
{
  GET_DISTANCE_CAPTED =   0,
  SEND_TEXT =             1,
  GET_LIMIT_DISTANCE =    2,
  SET_LIMIT_DISTANCE =    3  
};

//Address of boundary distance in eeprom
const int address_b1 = 0x0;
const int address_b2 = 0x1;
const int address_b3 = 0x2;
const int address_b4 = 0x3;

//This is initialized to 870 mm and is assigned on setup function (with eeprom)
uint32_t current_distance_limit = 870;

//Buffer to read data coming on serial port
byte data[SERIAL_BUFFER_SIZE];
```
### Setup (This function is loaded once when raspberry pico boots)

```c
void setup()
{ 
  //Initialize serial port
  Serial.begin(115200);
  //Initialize emulated eeprom
  EEPROM.begin(512);
  //Most of lines below initialze pins of seven-segment display
  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);

  digitalWrite(GREEN_LED, LOW);
  digitalWrite(RED_LED, LOW);

  pinMode(ALIM_SEG_1, OUTPUT);// PIN32 GP27 ALIM1 = AFFICHER 1 
  digitalWrite(ALIM_SEG_1, LOW);

  pinMode(ALIM_SEG_2, OUTPUT);// PIN34 GP28 ALIM2 = AFFICHER 2
  digitalWrite(ALIM_SEG_2, HIGH);
  
  pinMode(PIN_SEGMENT_A, OUTPUT);
  digitalWrite(PIN_SEGMENT_A, HIGH); 
  pinMode(PIN_SEGMENT_B, OUTPUT);
  digitalWrite(PIN_SEGMENT_B, HIGH);
  pinMode(PIN_SEGMENT_C, OUTPUT);
  digitalWrite(PIN_SEGMENT_C, HIGH);
  pinMode(PIN_SEGMENT_D, OUTPUT);
  digitalWrite(PIN_SEGMENT_D, HIGH);
  pinMode(PIN_SEGMENT_E, OUTPUT);
  digitalWrite(PIN_SEGMENT_E, HIGH);
  pinMode(PIN_SEGMENT_F, OUTPUT);
  digitalWrite(PIN_SEGMENT_F, HIGH);
  pinMode(PIN_SEGMENT_G, OUTPUT);
  digitalWrite(PIN_SEGMENT_G, HIGH);
  pinMode(PIN_SEGMENT_DP, OUTPUT);
  digitalWrite(PIN_SEGMENT_DP, HIGH);

  pinMode(TRIGGER_PIN, OUTPUT);
  digitalWrite(TRIGGER_PIN, LOW);
  pinMode(ECHO_PIN, INPUT);
 
  //read boundary distance written in emulated eeprom
  get_limit_distance();
}
```

### Loop (This function is called every x seconds depending on delay value)
```c
void loop()
{
  //Initiates a distance measurement by sending a 10µs HIGH pulse to the TRIGGER pin
  digitalWrite(TRIGGER_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIGGER_PIN, LOW);
  
  //Measures the time between the ultrasound pulse and its echo (if available)
  long measure = pulseIn(ECHO_PIN, HIGH, MEASURE_TIMEOUT);
   
  //Calculating distance from measured time
  float distance_mm = measure / 2.0 * SOUND_SPEED;
 
  //Turn on/off leds depending on boundary distance
  if(distance_mm <= current_distance_limit)
  {
    digitalWrite(GREEN_LED, LOW); //ROUGE
    digitalWrite(RED_LED, HIGH);  //VERTE
    digitalWrite(RED_LED, LOW);  //VERTE
    delay(20);
    digitalWrite(11, HIGH);  //VERTE
  }
  else
  {
    digitalWrite(GREEN_LED, HIGH);
    digitalWrite(RED_LED, LOW); 
  }

  //This function is called to display measure (cm or m) on seven-segment display
  parse_mm(distance_mm);

  //Read serial data and parse them
  if(Serial.available() > 0)
  {
    int rlen = Serial.readBytes(data, 4096);    
    PAYLOAD_HELPER payload_type = (PAYLOAD_HELPER)data[0];

    switch(payload_type)
    {
      //This was just for testing the serial port
      case SEND_TEXT:
        send_text_serial_port("Arduino");      
        break;
        
      case SET_LIMIT_DISTANCE:
        //Write a new boundary distance received from serial port
        set_limit_distance(new byte[4]{data[4], data[3], data[2], data[1]});
        break;

      case GET_LIMIT_DISTANCE:
        //Get the current boundary distance (manually)
        get_current_limit_distance();
        break;
    }
     //Clean serial buffer
     memset(data, 0, SERIAL_BUFFER_SIZE);
  }
  //Send the current boundary distance to serial port
  get_current_limit_distance();
  delay(20);//25
  //Send distance retrieved to serial port
  send_mm_distance(distance_mm);
}
```
### Sources 

* [carnetdumaker](https://www.carnetdumaker.net/articles/mesurer-une-distance-avec-un-capteur-ultrason-hc-sr04-et-une-carte-arduino-genuino/)
* [carnetdumaker](https://www.carnetdumaker.net/articles/utiliser-un-afficheur-7-segments-avec-une-carte-arduino-genuino/)
* [forum.arduino.cc](https://forum.arduino.cc/t/convert-a-float-to-a-series-of-bytes/176165/2)