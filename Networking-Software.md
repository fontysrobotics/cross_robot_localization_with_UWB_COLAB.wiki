The CoLABs on different AGVs exchange information about their position, status, etc. To enable this mutual communication between the CoLABs, the CoLABs must be connected to a Wi-Fi network. Below is more information about the actual communication protocol and how the network can be set up.

***
## Communication Protocol

The communication protocol with which the CoLABs communicate over a TCP / IP network is [MQTT](https://mqtt.org/). MQTT is a lightweight publish/subscribe messaging protocol designed for M2M (machine to machine) telemetry in low bandwidth environments. 

> MQTT was designed by Andy Stanford-Clark (IBM) and Arlen Nipper in 1999 for connecting Oil Pipeline telemetry systems over satellite. Although it started as a proprietary protocol it was released Royalty free in 2010 and became an OASIS standard in 2014. MQTT stands for MQ Telemetry Transport but previously was known as Message Queuing Telemetry Transport. MQTT is fast becoming one of the main protocols for IOT (internet of things) deployments.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MQTT%20Pub%20Sub.png)\
\
Publish/subscribe is a messaging pattern where senders of messages, called publishers, do not program the messages to be sent directly to specific receivers, called subscribers, but instead categorize published messages into classes without knowledge of which subscribers, if any, there may be. Similarly, subscribers express interest in one or more classes and only receive messages that are of interest, without knowledge of which publishers, if any, there are. A broker receives the messages from the publishers and sends it to the subscribers, if any, there are.

Each CoLAB is a MQTT client and is a publisher and subscriber at the same time. Currently a free test broker is used. This broker is hosted by [Eclipse Mosquitto](https://mosquitto.org/) for test purposes. It is recommended to create or rent a private broker. This broker can be run locally on just one Wi-Fi network or can run in the cloud to be accessible from over the whole world.

There are currently three topics in use: CRL/location, CRL/tasks, CRL/messenger. Each topic has its own use. In the location topic will all the locations of the CoLABs be shared. This way every CoLAB is aware of the location of the others. In the tasks topics are tasks send for the AGVs to execute. Currently only a demo is implemented to show the possibilities with this topic. The messenger topic is used for communication between the CoLABs or between the CoLABs and an admin client. This topic can be used for communication between two individual CoLABs based on there specific CoLAB ID. Also specific function can be programmed for example getting the AGVs battery percentage when getBattery is send to the CoLAB in the messenger topic.

To add:
paho-mqtt


The messages send in these topics are listed below:

```
CRL/location:
    MQTT_Message = {
        "colab_id": mir_01,
        "location": [2.67,6.24],
        "orientation": 146
    }
```

```
CRL/tasks:
    MQTT_Message = {
        "msg_type": "task",
        "task_id": 0431,
        "details": {
            "pickLocation": [23.89, 12.69],
            "placeLocation": [4.23, 9.76],
            "payloadSize": [100, 200, 300],
            "payloadWeight": 43.8
            }
        }

    MQTT_Message = {
        "msg_type": "response",
        "task_id": 0431,
        "sender": mir_01,
        "cost": 7
        }

    MQTT_Message = {
        "msg_type": "accept",
        "task_id": 0431,
        }

    MQTT_Message = {
        "msg_type": "accepted",
        "task_id": 0431,
        "sender": mir_01
        }
```

```
CRL/messenger:
    MQTT_Message = {
        "receiver": omron_01,
        "message": hello,
        "sender": mir_01
        }
```
