Currently the CoLAB software is build up out of four python scripts. There is one main script (CoLAB_main.py) and three custom module scripts (CoLAB_config.py, CoLAB_sendLocation.py, CoLAB_restAPI_MiR.py). The main script uses the custom modules to perform specific tasks. More modules can be added to enable more functions of the CoLAB.
> _The main python script and the custom module scripts should be in the same folder to make the code work._

***

## CoLAB_main.py
**locationHandler(msg)**\
When a message is received in the ‘CRL/location’ topic, this function is called. This function will calculate the distance from the CoLAB this code is running on to the received location from another CoLAB. When a CoLAB is within a given boundary range from this CoLAB, the CoLAB ID will be stored in a list together with its location information.

**tasksHandler(msg)**\
When a message is received in the ‘CRL/tasks’ topic, this function is called. There are currently four types of messages that can be send and received in the tasks topic. Below an overview of the four message types:

* _Task (msg_type=task, task_id, details):_ A task message contains details about a new task. Each tasks has an unique task ID to refer to in other message types. A new task also contains details about the task, for example {'pickLocation': [23.89, 12.69], 'placeLocation': [4.23, 9.76], 'payloadSize': [100, 200, 300], 'payloadWeight': 43.8}

* _Response (msg_type=response, task_id, sender, cost):_ A response message contains the ‘cost’ of a CoLAB to execute a specific task. This cost is currently a fixed value but can be replaced by a real cost function to calculate the actual cost (cost calculation is outside of the project scope). Besides the cost also the task ID and CoLAB ID of the sender is included in the message.

* _Accept (msg_type=accept, task_id):_ An accept message is an indication that the task with the specific task ID can be accepted by a CoLAB. Only the CoLAB that responded with the lowest cost will accept the task.

* _Accepted (msg_type=accepted, task_id, sender):_ An accepted message contains a conformation that a CoLAB has accepted a task with a specific task ID.

**messengerHandler(msg)**\
When a message is received in the ‘CRL/messenger’ topic, this function is called. Currently there are only fixed responses to two messages. In the future this topic can also be used to communicate between CoLABs based on their CoLAB ID. The two messages with a fixed response are:

* _hello:_ When a CoLAB receives ‘hello’ send specifically to its unique CoLAB ID or to ‘all’ in the messenger topic it will reply with ‘world’ to the sender based on its CoLAB ID.

* _getBattery:_ When a CoLAB receives ‘getBattery’ send specifically to its unique CoLAB ID or to ‘all’ in the messenger topic it will get the battery percentage of the AGV (or from a simulated response of the AGV). After getting the battery percentage of the AGV it will reply to the sender of getBattery with the battery percentage of the AGV.

**on_connect(client, userdata, flags, rc)**\
When the client receives a CONNACK response from the server this callback will be called. This callback will display the result code of the connecting and will subscribe to the wanted topics.

**on_message(client, userdata, msg)**\
When a message is published in a topic this CoLAB is subscribed to, this callback will be called. This callback will activate one of the handlers based on the topic the message is published in.

**startMQTT()**\
This function is used to create a MQTT client, connect the on_connect and on_message callbacks to it and connect to the broker (server). After connecting with the server, a new thread is created to run the MQTT client on.

***

## CoLAB_config.py
_This module is used to configure the main settings of the CoLAB software._

CoLAB ID, MQTT Broker address, Front UWB Tag USB name, Rear UWB Tag USB name, RestAPI specific settings and some test/simulation variables can be set in this script.

***

## CoLAB_sendLocation.py
_This module is used to receive the location data from the UWB tags, process the data and publish the processed data on the MQTT network on a separate thread._

**sendLocation()**\
This function will start the serial communication with the front and rear UWB tag. After the serial communication is established the shell mode of the tags is activated. The location data of both tags will be read 5 times per second. Every 10 readings will be processed to get an average location and orientation. This processed information will be published in the ‘CRL/location’ topic to share with the other CoLABs on the MQTT network.

**startSending()**\
This function will create a new daemon thread and run the sendLocation function on it.

**stopSending()**\
This function will stop the daemon thread with the sendLocation running on it.

***

## CoLAB_restAPI_MiR.py
_This module is used to communicate with the AGV using RestAPI over ethernet._

**getBatteryPercentage()**\
This function will send a ‘get status’ request to the AGV using RestAPI. The response of this get request contains information about the current status of the AGV, also the battery percentage of the AGV. This variable is extracted from the total response end returned to the caller.

**demoMission()**\
This function is just a demo mission that can be triggered. Currently this function only prints “doing a demo mission”.

