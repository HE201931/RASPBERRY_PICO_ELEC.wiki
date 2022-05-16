# Arduino

## Code explanation

### Notes
* All functions are not explained (because their names are self-explanatory)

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
### Miscellaneous functions
```c
int parse_mm(int mm_received)
{
  int cm = mm_received / 10;
  if(cm < 100)
  {
    int dizaine = cm / 10;
    int unite = cm - (dizaine * 10);
    affiche_chiffre_7seg(dizaine , 0);
    digitalWrite(ALIM_SEG_1, LOW);
    digitalWrite(ALIM_SEG_2, HIGH);
    delay(20);//25
    affiche_chiffre_7seg(unite , 0);
    digitalWrite(ALIM_SEG_1, HIGH);
    digitalWrite(ALIM_SEG_2, LOW);
  }
  if(cm >= 100)
  {
    int unite = cm / 100;//M
    int reste = (cm % 100) /10;
    affiche_chiffre_7seg(unite , 1);
    digitalWrite(ALIM_SEG_1, LOW);
    digitalWrite(ALIM_SEG_2, HIGH);
    delay(20);//25
    affiche_chiffre_7seg(reste , 0);
    digitalWrite(ALIM_SEG_1, HIGH);
    digitalWrite(ALIM_SEG_2, LOW);
  }
  return 0;
}
int send_mm_distance(int mm_distance)
{
  byte buffer_return[9];
  buffer_return[0] = GET_DISTANCE_CAPTED;
  buffer_return[1] = (mm_distance >> 24) & 0xFF;
  buffer_return[2] = (mm_distance >> 16) & 0xFF;
  buffer_return[3] = (mm_distance >> 8) & 0xFF;
  buffer_return[4] = (mm_distance >> 0) & 0xFF;

  Serial.write(buffer_return, 9);
  Serial.flush();  
  
  return 9;  
}

void set_limit_distance(byte new_distance[4])
{
  EEPROM.write(address_b1, new_distance[0]);
  EEPROM.write(address_b2, new_distance[1]);
  EEPROM.write(address_b3, new_distance[2]);
  EEPROM.write(address_b4, new_distance[3]);  
  EEPROM.commit();
  get_limit_distance();
}

void get_limit_distance()
{
  current_distance_limit = (uint32_t) EEPROM.read(address_b1) << 24;
  current_distance_limit |=  (uint32_t) EEPROM.read(address_b2) << 16;
  current_distance_limit |= (uint32_t) EEPROM.read(address_b3) << 8;
  current_distance_limit |= (uint32_t) EEPROM.read(address_b4); 

  get_current_limit_distance();
}

int get_current_limit_distance()
{
  byte buffer_return[5];
  buffer_return[0] = GET_LIMIT_DISTANCE;
  buffer_return[1] = (current_distance_limit >> 24) & 0xFF;
  buffer_return[2] = (current_distance_limit >> 16) & 0xFF;
  buffer_return[3] = (current_distance_limit >> 8) & 0xFF;
  buffer_return[4] = (current_distance_limit >> 0) & 0xFF;
  
  Serial.write(buffer_return, 5);
  Serial.flush();  
  
  return 5;  
}

int send_text_serial_port(String text)
{  
    int buffer_return_size = 2 + text.length();

    int buffer_string_size = text.length() + 1;
    
    byte buffer_return[buffer_return_size];

    byte buffer_string[buffer_string_size];
    
    text.getBytes(buffer_string, buffer_string_size);
    
    buffer_return[0] = SEND_TEXT;

    for(int i = 0; i < buffer_string_size ; i++)
       buffer_return[i + 1] = buffer_string[i];

    Serial.write(buffer_return, buffer_return_size);
    Serial.flush();  
    return buffer_return_size;
}
```
# How does it works ?

## Schemes 

![image](https://github.com/HE201931/RASPBERRY_PICO_ELEC/blob/main/IMG/9.png?raw=true)

![image](https://github.com/HE201931/RASPBERRY_PICO_ELEC/blob/main/IMG/10.png?raw=true)

## Interface 

### Sending payload

```csharp
using System;
using System.IO.Ports;
using System.Text;

/* 
|| AUTHOR Arsium ||
|| github : https://github.com/arsium       ||
*/

namespace Elec
{
    internal class PayloadSender
    {
        /// <summary>
        /// Create a delegate type to send payload asynchronously
        /// </summary>
        /// <param name="payloadType">Payload type can be text, a query to change boundary distance or to get current boundary distance</param>
        /// <param name="payload">Raw data : can any type (string, int...) and will be converted to bytes array </param>
        /// <param name="serialPort">Connected com port</param>
        /// <returns>Return the type of payload sent</returns>
        private delegate PAYLOAD_HELPER SendPayloadAsync(PAYLOAD_HELPER payloadType, object payload, SerialPort serialPort);
        private SendPayloadAsync sendPayloadAsync;

        /// <summary>
        /// Constructor with same parameters as delegate declared above
        /// Constructor calls the method to send payloads asynchronously with delegate style
        /// </summary>
        /// <param name="payloadType">Payload type can be text, a query to change boundary distance or to get current boundary distance</param>
        /// <param name="payload">Raw data : can any type (string, int...) and will be converted to bytes array </param>
        /// <param name="serialPort">Connected com port</param>
        internal PayloadSender(PAYLOAD_HELPER payloadType, object payload, SerialPort serialPort) 
        {
            sendPayloadAsync = new SendPayloadAsync(BeginPayloadSender);
            sendPayloadAsync.BeginInvoke(payloadType, payload, serialPort, new AsyncCallback(EndPayloadSender), null);
        }


        /// <summary>
        /// This function is used to build the bytes array of full payload
        /// Full payload means : the header in byte (type of payload) and the raw data (can be any type)
        /// </summary>
        /// <param name="payloadType">Payload type can be text, a query to change boundary distance or to get current boundary distance</param>
        /// <param name="payload">Raw data : can any type (string, int...) and will be converted to bytes array </param>
        /// <param name="serialPort">Connected com port</param>
        /// <returns>Return the type of payload sent</returns>
        private PAYLOAD_HELPER BeginPayloadSender(PAYLOAD_HELPER payloadType, object payload, SerialPort serialPort) 
        {
            byte[] fullPayload;
            switch (payloadType) 
            {
                case PAYLOAD_HELPER.SEND_TEXT:
                    byte[] textByte = Encoding.UTF8.GetBytes(payload.ToString());
                    fullPayload = new byte[textByte.Length + 1];

                    fullPayload[0] = (byte)PAYLOAD_HELPER.SEND_TEXT;
                    Array.Copy(textByte, 0, fullPayload, 1, textByte.Length);
                    lock (serialPort) 
                    {
                        serialPort.Write(fullPayload, 0, fullPayload.Length);
                    }
                    break;

                case PAYLOAD_HELPER.SET_LIMIT_DISTANCE:
                    byte[] intByte = BitConverter.GetBytes(int.Parse(payload.ToString()));
                    fullPayload = new byte[intByte.Length + 1];
                    fullPayload[0] = (byte)PAYLOAD_HELPER.SET_LIMIT_DISTANCE;
                    Array.Copy(intByte, 0, fullPayload, 1, intByte.Length);
                    lock (serialPort)
                    {
                        serialPort.Write(fullPayload, 0, fullPayload.Length);
                    }
                    break;

                case PAYLOAD_HELPER.GET_LIMIT_DISTANCE:
                    fullPayload = new byte[1];
                    fullPayload[0] = (byte)PAYLOAD_HELPER.GET_LIMIT_DISTANCE;
                    lock (serialPort)
                    {
                        serialPort.Write(fullPayload, 0, fullPayload.Length);
                    }
                    break;
            }
            return payloadType;
        }

        /// <summary>
        /// Callback for asynchronous calls used to send payloads
        /// </summary>
        /// <param name="ar">IAsyncResult is an interface to get result from asynchronous calls. (Here type of payloads sent)</param>
        private void EndPayloadSender(IAsyncResult ar) 
        {
            PAYLOAD_HELPER payloadHelper = sendPayloadAsync.EndInvoke(ar);
            Helpers.WriteLog("Payload send : " + payloadHelper.ToString(), Program.main.logsRichTextBox, Helpers.SUCCESS_COLOR);
        }
    }
}
```
### Receiving payload
```csharp
using System;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

/* 
|| AUTHOR Arsium ||
|| github : https://github.com/arsium       ||
*/

namespace Elec
{
    internal class PayloadReceiver
    {
        /// <summary>
        /// Create a delegate type to parse payload asynchronously
        /// </summary>
        /// <param name="payload">Full payload in raw bytes array</param>
        /// <returns></returns>
        private delegate PAYLOAD_HELPER AsyncPayloadParser(byte[] payload);
        private AsyncPayloadParser asyncPayloadParser;

        internal static uint currentDistanceLimit = 0;
        internal string errorLog { get; set; }

        /// <summary>
        /// Constructor with same parameters as delegate declared above
        /// Constructor calls the method to parse payloads asynchronously with delegate style
        /// </summary>
        /// <param name="payload"></param>
        internal PayloadReceiver(byte[] payload) 
        {
            asyncPayloadParser = new AsyncPayloadParser(BeginPayloadParser);
            asyncPayloadParser.BeginInvoke(payload, new AsyncCallback(EndPayloadParser), null);
        }

        /// <summary>
        /// This function is used to parse raw bytes when a payload is received
        /// Full payload means : the header in byte (type of payload) and the raw data (can be any type)
        /// </summary>
        /// <param name="fullPayload"></param>
        /// <returns></returns>
        private PAYLOAD_HELPER BeginPayloadParser(byte[] fullPayload) 
        {
            try
            {
                PAYLOAD_HELPER payloadHelper = (PAYLOAD_HELPER)fullPayload[0];

                byte[] payload = new byte[fullPayload.Length - 1];
            
                Buffer.BlockCopy(fullPayload, 1, payload, 0, fullPayload.Length - 1);

                switch (payloadHelper)
                {
                    case PAYLOAD_HELPER.SEND_TEXT:
                        Task.Run(() => MessageBox.Show(payloadHelper.ToString() + " " + Encoding.UTF8.GetString(payload)));
                        break;

                    case PAYLOAD_HELPER.SET_LIMIT_DISTANCE:
                        Task.Run(() => MessageBox.Show(payloadHelper.ToString() + " " + Encoding.UTF8.GetString(payload)));
                        break;

                    case PAYLOAD_HELPER.GET_LIMIT_DISTANCE:
                        //https://www.educative.io/edpresso/how-to-convert-an-integer-into-a-specific-byte-array-in-cpp
                        uint limitDistance = (uint) payload[0] << 24;
                        limitDistance |= (uint) payload[1] << 16;
                        limitDistance |= (uint)payload[2] << 8;
                        limitDistance |= (uint) payload[3];
                        currentDistanceLimit = limitDistance;

                        Program.main.Invoke((MethodInvoker)(() =>
                        {
                            Program.main.label8.Text = $"{limitDistance.ToString()} mm";
                        }));

                        break;

                    case PAYLOAD_HELPER.GET_DISTANCE_CAPTED:
                        uint captedDistance = (uint)payload[0] << 24;
                        captedDistance |= (uint)payload[1] << 16;
                        captedDistance |= (uint)payload[2] << 8;
                        captedDistance |= (uint)payload[3];

                        Program.main.Invoke((MethodInvoker)(() =>
                        {
                            Program.main.label7.Text = $"Current distance : {captedDistance} mm";

                            if(currentDistanceLimit > captedDistance)
                                Program.main.guna2Shapes1.FillColor = System.Drawing.Color.Red;
                            else
                                Program.main.guna2Shapes1.FillColor = System.Drawing.Color.Green;

                        }));  
                        break;
                }
                return payloadHelper;
            }
            catch (Exception ex)
            {
                errorLog = ex.ToString();
                return PAYLOAD_HELPER.EXCEPTION;
            }
        }

        /// <summary>
        /// Callback for asynchronous calls used to parse payloads received
        /// </summary>
        /// <param name="ar">IAsyncResult is an interface to get result from asynchronous calls. (Here type of payloads received)</param>
        private void EndPayloadParser(IAsyncResult ar) 
        {
            PAYLOAD_HELPER payloadHelper = asyncPayloadParser.EndInvoke(ar);

           /* if(payloadHelper == PAYLOAD_HELPER.EXCEPTION)
                Helpers.WriteLog("An error occured : " + errorLog, Program.main.logsRichTextBox, Helpers.ERROR_COLOR);
            else
                Helpers.WriteLog("Payload parsed : " + payloadHelper.ToString(), Program.main.logsRichTextBox, Helpers.SUCCESS_COLOR);*/
        }
    }
}

```

# Sources 

|Link|WebSite Name| Date |
|---   |---	| --- |
|[carnetdumaker](https://www.carnetdumaker.net/articles/mesurer-une-distance-avec-un-capteur-ultrason-hc-sr04-et-une-carte-arduino-genuino/) |carnetdumaker| Last seen : 16-05-2022 : 18h39|
| [carnetdumaker](https://www.carnetdumaker.net/articles/utiliser-un-afficheur-7-segments-avec-une-carte-arduino-genuino/)|carnetdumaker| Last seen : 16-05-2022 : 18h39|
|[forum.arduino.cc](https://forum.arduino.cc/t/convert-a-float-to-a-series-of-bytes/176165/2) |forum.arduino.cc| Last seen : 16-05-2022 : 18h39|
|[arduino.cc](https://www.arduino.cc/reference/en/language/functions/bits-and-bytes/bitread/) |arduino.cc| Last seen : 16-05-2022 : 18h39|
|[Arduino emulated eeprom samples](https://github.com/earlephilhower/arduino-pico/tree/master/libraries/EEPROM/examples) |github.com| Last seen : 16-05-2022 : 18h39|

Note : No source for C# code (all has been implemented without help)