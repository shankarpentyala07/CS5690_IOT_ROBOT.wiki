Create Celsius/Centigrade to Fahrenheit converter node:
![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP6/6.PNG?raw=true)

flow for celsius to fahrenheit

### Objective:
Create a node using javascript which can convert temperature from Celsius/Centigrade to Fahrenheit.

### Method:
At first we created a directory and created the package.json file and made changes in it.
We changed in the JavaScript file "celsius_fahrenheit.js" according to the conversion equation of Celsius to Fahrenheit conversion procedure.
Then we made change in the html file as well.
Then we installed the package from node.js command prompt.
After that, node-red was closed and reopened again.
Then the node "celsius_fahrenheit" is visible in the flows.
We created the flow as per the figure.
And then we deployed it.
The output temperature in Fahrenheit for input 32' Celsius is given in the output.
output for celsius to fahrenheit

## Problem 2:
Interfacing Arduino with Node-RED traffic signal using node-red flow
![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP6/6.1.png?raw=true)

### Objective:
Create a Traffic Simulator on Arduino using Node-RED

### Method:
* At first, we installed Arduino nodes to node-red.
* Then we created the flow as per the figure.
* Then a function was created to count from 0 to 2.
* A delay was introduced to slow the interval between the for loop in the function.
* A switch node with three output was introduced which will send value to different output depending on the input from the function.
* Three toggle nodes was introduced for each switch case, which will look for the output of the other switch and depending on them gives output to different pin.
* Pin 9 was given to the green LED, pin 11 to the yellow LED and pin 13 for the red LED.
* The code and the output is given below.
Circuit_traffic_signal_node-red:
![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP6/6.2.jpg?raw=true)


## Problem 3 (Extra Point):
Controlling Arduino from dashboard. Traffic signal from dashboard
![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP6/6.3.png?raw=true)

### Objective:
To control the traffic light from dashboard of node-red.

### Method:
We created the flow as per the given diagram.
At the dashboard, if any of the switch is turned on, the corresponding LED will turn on.
The figure of the dashboard is given below.
traffic signal from dashboard
![](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/ICP6/6.4.png?raw=true)