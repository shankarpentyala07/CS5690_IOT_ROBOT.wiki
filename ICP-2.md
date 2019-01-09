### Team Number: 7
### Team Member: Shankar Pentyala

### Description:

```
•Create a heartbeat module Which can display heartbeats on LCD
•Change the delay between heartbeats and compare the results. 

Connect Wifi Module
•Which is able to transmit the data to cloud
•Using ThingSpeak API key, try to fetch the sensor data•Using ThingSpeak visualize the data

```

### Source Code:

```
#include <SoftwareSerial.h>
#define DEBUG true
SoftwareSerial esp8266(9,10); 
#include <LiquidCrystal_PCF8574.h>
#include <stdlib.h>
#include <Time.h>


int sensorPin = A0;    
float sensorValue = 0;  
int count=9;
int starttime = 0;
int heartrate = 0; 
boolean counted = false;


void setup() {
  
  pinMode(sensorPin, INPUT); 
  Serial.begin(9600);
}


void loop() {
 

starttime = millis();
while (millis()<starttime+10000)                          
{ 
  sensorValue = analogRead(sensorPin);
  if (sensorValue >550 && counted == false)         
  {                                                                
    count++;
    counted = true;  
  }
  else if (sensorValue < 500)
  {
    counted = false; 
  } 
}

    heartrate = count*6;                                    
 Serial.println(heartrate);                                   

  heartrate=0;
  count =0;
}

```

### YouTube Video Link:

https://www.youtube.com/watch?v=zBW_13DwkAo

### Issues:
ESP8266 sensor is not working and hence unable to connect wifi.

### References:
www.circuitdigest.com

