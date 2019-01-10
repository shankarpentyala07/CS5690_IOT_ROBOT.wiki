### Team Number: 7
### Team Member: Shankar Pentyala


## Objective:
* Fingerprint based Voting System using Arduino Board
* Connect Arduino Uno Board and Raspberry PI
### Problem 1:
Create a fingerprint based Bio-metric Voting Machine using Arduino.
Finger Print Sensor Module or Finger Print Scanner is a module which captures finger’s print image and then converts it into the equivalent template and saves them into its memory on selected ID (location) by Arduino. Here all the process is commanded by Arduino like taking an image of finger print, convert it into templates and storing location etc.
Finger print Voting system

![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP8/Documents/8.1.PNG?raw=true)

### Required Components:
Arduino Uno
Finger-Print Sensor Module
Push Buttons
LEDs -2
1K Resistor -3
2.2K resistor
Power
Connecting wires
Buzzer
16x2 LCD
Bread Board
### Circuit Diagram:

![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP8/Documents/8.2.png?raw=true)

### Methodology:
At first, we gave the connection of the circuit as per the circuit diagram.
Then we uploaded the code in Arduino Board.
Upon compiling the code, the LCD asks for the enrollment of the users by ID.
We needed to save our finger print for corresponding ID.
But due to some Arduino version problem, there was a problem. It was showing an error called "communication error". But connection and everything was okay. We also tried different software named "SFG software".

## Problem 2:
Connect Arduino Uno Board and Raspberry PI together.

### Required Components:
Raspberry PI
Finger-Print Sensor Module
Arduino Uno Board
LED
Power
Connecting wires
Bread Board
Raspberry PI LEd
Raspberry PI Arduino

![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP8/Documents/8.3.PNG?raw=true)

### Methodology:
We connected the LED with Raspberry PI.
And Raspberry PI is connected with Arduino.
Given code is uploaded to the Arduino board as well as Raspberry PI.
Upon compilation, the LED light blinks each time it gets data from Arduino Board.