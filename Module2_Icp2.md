### Part 1:

Android App Development Using MIT App Inventor.

### Objective:

Connect and control LED with Arduino.
Display the results in android app develop using MIT App inventor.
Generate notification in the android app.
### Required Material:

Arduino Uno
Bread Board
Bluetooth Module
LED
Connectors
1K resistor
### Methodology:

Connection is given with LED, bread board and Arduino Board. Power for Bluetooth sensor is given as 3.3V.
Circuit diagram

![1](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp2/Documents/Circuit%20diagram.png)

New project is created in MIT app inventor.
Visualization is created in the app under Designer tab. Bluetooth, Power on ans Power off buttons are there.

![2](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp2/Documents/App_visualization.png)


Clock and Bluetooth is also added.
Then block is created in block editor.

![3](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp2/Documents/3.png)


block without notification

Then MIT AI2 companion app is installed in android device.
Then code is built and QR code is generated in MIT app.
Then the QR code is scanned in MIT AI2 companion app.
It shows the visualization in the android device now.
And it possible to control the LED via Arduino board through android.
The full connection is given as below:


![4](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp2/Documents/4.jpg)



Code:

Arduino Code 
App inventor code

### Part 2:

### Required Material:

Arduino Uno
Bread Board
Bluetooth Module
LED
Connectors
1K resistor
### Methodology:

The Designer is modified for notification sending.
A new extension is added for notification.
We also changed the block according to the figure given below.

![5](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp2/Documents/5.png)



Then the notification is visible in the Android.
Video Link:

Video for LED control with MIT app using Arduino

### Part 3:

Connect any sensor with arduino (We used Light sensor).
Display the results in android app develop using MIT App inventor
Generate notification for example if you are using temperature sensor, if the temperature hikes above 80F it should generate a notification in the android app.
### Required Material:

Arduino Uno
Bread Board
Light Sensor
Bluetooth Module
### Methodology:

Light sensor is connected with the arduino board.
MIT project is created.
The block diagram is given below: block diagram

![6](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp2/Documents/6.png)



Arduino code is written for appropriate sensor.
The MIT AI2 companion app shows the light values received from the sensor.
If the light sensor value goes below 200, it will send a notification to the android device.

![7](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp2/Documents/7.jpg)

