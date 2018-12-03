### Title:

Integrating IOT platform with NAO Robot

### Objective:

The objective of the project can be listed as follows:

Create a dialog-flow system with NAO Robot.
Explore ways to Integrate your project with NAO Robot and report if any failures or success in the attempt.
### Introduction:

In the past three weeks of IoT/Robot Programming class, we learned how to communicate with NAO Robot using “Choregraphe” software. And our project is to design an IoT smart home application with a fore fighting robot. For this assignment, we have integrated our project with NAO robot in such a way that the NAO robot will be able to say the weather condition at home and also if there is a fire at home, it will be able to say it. The assignment #4 is a combination of all the previous three ICPs and the project we did for hackathon. The assignment can be subdivide into the following sections:

* Integrate a sensor tag with raspberry Pi.
* The data from sensor tag will be uploaded to node-red via raspberry Pi.
* The weather data from node-red will be transferred to thingspeak.
* Those data from theingspeak will be fetched by “Choregraphe” software through appropriate flow which in turn will be said by NAO robot.
* Again, in case of a fire, the fire information will be send to thingspeak via Arduino Uno board.
* That data also will be fetched by “Choregraphe” software through appropriate flow which in turn will be said by NAO robot.

![1](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab4/Documents/nao_robot.png)


### Materials Required:

* Sensor tag
* Arduino Uno
* Raspberry Pi
* Connectors
* NAO robot
* Bread board
### Platform Used:

* Node-red
* Arduino
* Choregraphe
* Thingspeak
### Node-red Flow:
![2](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab4/Documents/node_red_flow.png)

node red flow

### Choregraphe Flow:
![3](https://github.com/shankarpentyala07/CS5690_IOT_ROBOT/blob/master/Lab4/Documents/choregraphe_flow.png)

Choregraphe flow

### Methodology:

At first, a sensor tag is connected with raspberry Pi via Bluetooth.
The sensor tag sends the weather data such as temperature, humidity and pressure inside of the home to the raspberry Pi node-red via Bluetooth.
Through node-red flow, those data are sent to thingspeak channel.
Flow is created in “choregraphe” software which can fetch data form a website, in this case thingspeak website.
Through dialog flow in choregraphe, a conversation is created with NAO robot where it can say the specified weather data.
For the firefighting part, if there is any fire at the home, the fire detector will detect the fire and send the notification to thingspeak via Arduino board.
That data also will be fetched from thingspeak to choregraphe flow in suach a way that NAO robot will be able to say “There is a fire”.
### Conclusion:

This assignment integrates of all the ICPs done during the previous three weeks along with the project. During this assignment, we were able to create a IoT smart home application with the NAO robot. Also the fire detection was also integrated with NAO robot.