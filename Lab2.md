### Problem:

An End to End system for visualizing sensor data on node red platform

### Objective:

Connect any of the sensor (Light, pressure, temperature etc.) with node red and visualize the data on the dashboard. And post to social net apps.

### Hardware Required:

Light Sensor
Barometer
Dust Sensor
Temperature Sensor
Breadboard
Arduino Uno Board
Connectors
### Platform Used:

Node-red

### Circuit Diagram:

![1](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab2/Documents/circuit_diagram.jpg)

Circuit is connected as per requirement. Circuit Diagram

### Node-red Flow:
![2](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab2/Documents/Node-red_flow.png)

node-red flow

### Methodology:

At first, the flow is created according to the picture given above.
Instead of using Arduino output node in the flow, we used "COM" port which acts as serial port and convenient to use.
The "COM6" port is used to take the input from Arduino Board.
Code is uploaded in the Arduino board to take all the sensor values and send them in side a string.
Limiting Function is created to limit 1 message per second.
### Dashboard Visualization:

For dashboard visualization, a function named "Sensor Value" is created.
The function has 6 outputs.
Inside the function, code is written which take the value of all the sensors which comes as a sting and splits them on the basis of spaces.
Then it gives six separate sensor values in an array.
Then the elements of the array is returned as the "msg".
Six separate gauge type of dashboard is used for visualization of six different types of sensor data. Code for "Sensor value"

![5](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab2/Documents/TwitterVisualization.png)

### Twitter Visualization

For the twitter visualization, a function called "Tweet data" is created in which the input string containing all the sensor data is split in respect to the spaces. And all the values are taken is an array.
Tag and unit for all the sensor data are added accordingly.
Inside a for loop, all the information are matched.
Then a limiting function is used to limit 1 data per 15 second.
Then an "rbe" function is used to block the twitter output if the sensor data matches the previous one.
After that, a twitter node is used in which all the information for the twitter account is given.
For the threshold part, it takes the temperature value from the Sensor value function and checks if it crosses the threshold.
If the threshold is reached, a warning sign is posted in the Twitter account.
Code for tweet data

![10](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab2/Documents/DashboardVisualization.png)
### Threshold for updating to Twitter:

If the temperature goes above 20'C, it will post a warning in the twitter. It will not give the warning if the temperature is same as the previous one. It will post the warning only once for a same temperature.

### Output:
![3](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab2/Documents/Output.png)

Dashboard Visualization 