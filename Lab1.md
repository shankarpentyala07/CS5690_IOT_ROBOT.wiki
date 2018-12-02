### General Objective:

Create a weather station combining all of the sensors from the ICPs and send the data to an IoT cloud server.

The idea was to use a platform other than Things peak for hosting the data, but we ran into problems left and right while trying to get our data hosted. We were eventually forced to simply use Things peak as our visualization for the project. Please see the relevant section below for all of the different platforms we tried and the issues we had while trying to get it working.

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

The circuit just connects every sensor back to the Arduino Uno and connects button switches in order to turn the circuit on and off.

![1](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_Circuit.jpg)

The circuit shown with every sensor visible

![2](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_LCD.jpg)

The LCD displaying a reading for humidity

![3](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_visualization.jpg)

The visualization of the data on Thingspeak

### Code

The code simply connects to a hotspot on one of our phones and then loops, reading from every sensor and sending the data to Thingspeak.
Source Code

![sc](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab1/Documents/Lab1_Sourcecode.jpg)



### Issues Faced

### esp8266 Module Issues

First, we found the esp8266 module extremely difficult to work with. We eventually found that the actual speed at which we tried to transfer data through the module affected whether or not the module would transfer anything at all.

Through trial and error we found that trying to send data through the module every thirty seconds allowed us to send every data point to the server with minimal error.

### Hosting Issues

We tried a number of hosting platforms and collected a list of issues that we encountered while working with each platform.

### Thingsboard

Thingsboard is not an online host like Thingspeak but instead requires you to install a server to host the data yourself. We had many errors while trying to install the server itself.

WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by org.springframework.cglib.core.ReflectUtils$1 (jar:file:/C:/Users/Kenton/Desktop/School/IoT/thingsboard/lib/thingsboard.jar!/BOOT-INF/lib/spring-core-4.3.4.RELEASE.jar!/) to method
java.lang.ClassLoader.defineClass(java.lang.String,byte[],int,int,java.security.ProtectionDomain) 
WARNING: Please consider reporting this to the maintainers of org.springframework.cglib.core.ReflectUtils$1
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations 
WARNING: All illegal access operations will be denied in a future release 
Error creating bean with name 'org.springframework.boot.autoconfigure.MessageSourceAutoConfiguration': Initialization of bean failed; nested exception is java.lang.NoClassDefFoundError: javax/xml/bind/ValidationException 
ThingsBoard installation failed!

This was the message that we were presented with. After much googling, we found someone with a similar problem at this link. While the original poster in the thread does seem to have solved the issue, we were unable to discern exactly how he or she solved the problem.

Eventually we found an online, hosted version of the platform that was made for demo purposes. We were unfortunately unable to transfer data this way and got "data packet send" errors and "socket" errors. After getting these errors we moved onto trying other platforms.

### Adafruit

We understand that at least one other group was able to successfully connect to Adafruit and sent data to a feed in their profile. Unfortunately, we did not understand how the API call was being made after interacting with their group and attempting research on our own and were unable to successfully transfer data to Adafruit.

### IFTTT

We found that the libraries made to work with IFTTT were only made to compile on the Arduino Due (as seen in their arduino page ) and were not available for the Uno and abandoned IFTTT quickly.

Thinger.io

Similarly to IFTTT, we found that the libraries made to work with the platform were not available on the arduino uno.

### Ubidots

We found that Ubidots was antiquated and was no longer supported by Arduino as seen in this link

### Cloudino

Working on Cloudino requires a special wifi module that we did not possess.

### thethings.io

We found that this IoT platform is not designed to work with Arduinos at all and was made for "Sigfox, NB-IoT, and LoRa" specifically. We did not attempt to work with the platform past this.

### Dweet

While this platform is incredibly simple and easy to work with, there is no option to visualize the data in any interesting way on the platform.

### Blynk

We were almost able to utilize this platform but got a "failed to disable echo{1619}" error while trying to use the libraries made for the Uno. After googling, the problem is most commonly caused by connecting the esp8266 module incorrectly. After checking our connections many times, we deduced that this could not be the problem but were unable to proceed from that point.

