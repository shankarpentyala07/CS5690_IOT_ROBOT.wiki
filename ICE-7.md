## Problem:
Interfacing Raspberry with Node-RED

### Objective:
Integrate sensor-tag with Raspberry PI and visualize the different sensor data.
node-red flow:

![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP7/Documents/7.1.png?raw=true)

### Methodology:
1. We connected the sensor tag with Raspberry PI via Bluetooth.
2.We accessed the node-red platform on Raspberry PI via VNC viewer.
3.Then we created the flow according to the picture given.
4.Node for "sensor tag" is added to fetch the sensor data from the sensor tag.
5.Then a function named "extract sensor data" is created to split difference sensor data and send them to different output.
6.Inside the function, condition is created to match the json data with different variables.
7.Those variables are send into different outputs.
8.Four different dashboard chart are used to visualize four different types of data: temperature, pressure, ambient and humidity.
code for extract json data

### Visualization:

dashboard visualization 

![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP7/Documents/7.2.png?raw=true)