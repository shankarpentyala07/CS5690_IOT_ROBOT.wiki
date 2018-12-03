### Connect Arduino to Raspberry Wirelessly

### Problem 1:

### Objective:

Connect Arduino to raspberry using wireless module
Should be two way communication
Send text from Arduino to raspberry which should be posted to twitter
Send image from Arduino to raspberry and then to twitter.
Unable to Complete:

We understand that we have to find some way to host any data that would be sent from the Arduino to the Pi. Unfortunately, we were unable to find any reliable method to do so.

At first, we tried to use 000webhost to host a website remotely but were unable to connect to the server after many hours of trying.

We then tried to locally host a server on our raspberry pi using node-red. This was slightly more successful as we were able to send an HTTP POST using curl on a different computer on the same network, but we were unable to translate this into a proper HTTP POST request using the ESP8266 on the Arduino (also connected to the same network).

If we were able to construct this HTTP POST request correctly, we could have surely completed the project, but we were not able to do this after several more hours of work.
Node red flow

![1](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp4/Documents/node_red_flow.png)

### Problem 2:

### Objective:

### Design a fire fighting robot prototype with the folowwing cirteria:

Normal firefighting robot implementation
Control movement of the robot using android
You can use motor shield.

![2](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp4/Documents/Robot.jpg)


### Working Principle:

The robot was connected as per required.
two DC motors are connected to control two wheels.
Changing the connection polarity of the DC motors, the direction of rotation of the wheel can be controlled.
Then Arduino code was uploaded to Arduino board.
In MIT app inventor, project was created for the controlling of the robot.
With MIT AI2 companion, the app can be accessed.
By clicking the four switches (Forward, Backward, Left and Right), the movement of the robot can be controlled.

![4](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Module2_Icp4/Documents/MIT%20AI2%20companion%20visualization.jpg)
