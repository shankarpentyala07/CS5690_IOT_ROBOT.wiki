### Team Number: 7
### Team Member: Shankar Pentyala
### Description:

```
TheLab assignment is based on smart IOT system that will have the capability of designing the Weather station and Pulse beat monitoring. In order to complete this project, you will be required to use a pulse sensor, Temperature sensor, Light sensor, UV Sensor, Barometer sensor and the dust sensor. Finally all the sensors data should be visualized in the adafruit dashboard as an alternative visualization for ThingSpeak server.
 * Make your own configurations for a sensor. The safe limit sensor data will blink the green signal Led while the danger should blink the red LED. Both of the LED’s should be installed with every sensor. 
 * There should be OFF button and ON button to turn off the circuit and turn on the circuit. 
* All readings should be displayed on the LCD one after the other
* If there is an alerting situation “Warning message should be displayed on the LCD screen”. For example, if the humidity goes up above 70%, the warning message on the LCD should be “Warning: Take Precautionary measures, the humidity is more than 70% now”.
* Adafruit Dashboard should have some good visualization
* The better the visualizations the better the grade.
```

### General Objective:

Create a weather station combining all of the sensors from the ICPs and send the data to an IoT cloud server.

### General Requirements:

Arduino Uno
Breadboard
Connectors and Resistors
Temperature Sensor
Barometer Sensor
Light Sensor
UV Sensor
Dust Sensor
esp8266 Wifi Module
Circuit

![1](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_Circuit.jpg)

The circuit shown with every sensor visible

![2](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_LCD.jpg)

The LCD displaying a reading for humidity

![3](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_visualization.jpg)

The visualization of the data on Thingspeak

* Source Code

![sc](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_Sourcecode.jpg)





### esp8266 Module Issues

I have a problem with ESP8266 wifi sensor not working proper,so unable to things online.


### Thingsboard

Thingsboard is not an online host like Thingspeak but instead requires you to install a server to host the data yourself. 
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by org.springframework.cglib.core.ReflectUtils$1 (jar:file:/C:/Users/Kenton/Desktop/School/IoT/thingsboard/lib/thingsboard.jar!/BOOT-INF/lib/spring-core-4.3.4.RELEASE.jar!/) to method
java.lang.ClassLoader.defineClass(java.lang.String,byte[],int,int,java.security.ProtectionDomain) 
WARNING: Please consider reporting this to the maintainers of org.springframework.cglib.core.ReflectUtils$1
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations 
WARNING: All illegal access operations will be denied in a future release 
Error creating bean with name 'org.springframework.boot.autoconfigure.MessageSourceAutoConfiguration': Initialization of bean failed; nested exception is java.lang.NoClassDefFoundError: javax/xml/bind/ValidationException 
ThingsBoard installation failed!

YouTube Video Link:
https://www.youtube.com/watch?v=qBtY15GJTjY

(Since I am having issues with ESP8266 wifi sensor,I am not able to host things online)









