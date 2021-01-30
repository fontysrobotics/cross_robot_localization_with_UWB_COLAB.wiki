The CoLABs on different AGVs exchange information about their position, status, etc. To enable this mutual communication between the CoLABs, the CoLABs must be connected to a Wi-Fi network. Below is more information about the actual communication protocol and how the network can be set up.

***
## Communication Protocol

The communication protocol with which the CoLABs communicate over a TCP / IP network is [MQTT](https://mqtt.org/). MQTT is a lightweight publish/subscribe messaging protocol designed for M2M (machine to machine) telemetry in low bandwidth environments. 

> MQTT was designed by Andy Stanford-Clark (IBM) and Arlen Nipper in 1999 for connecting Oil Pipeline telemetry systems over satellite. Although it started as a proprietary protocol it was released Royalty free in 2010 and became an OASIS standard in 2014. MQTT stands for MQ Telemetry Transport but previously was known as Message Queuing Telemetry Transport. MQTT is fast becoming one of the main protocols for IOT (internet of things) deployments.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MQTT%20Pub%20Sub.png)\
\
Publish/subscribe is a messaging pattern where senders of messages, called publishers, do not program the messages to be sent directly to specific receivers, called subscribers, but instead categorize published messages into classes without knowledge of which subscribers, if any, there may be. Similarly, subscribers express interest in one or more classes and only receive messages that are of interest, without knowledge of which publishers, if any, there are. A broker receives the messages from the publishers and sends it to the subscribers, if any, there are.

Each CoLAB is a MQTT client and is a publisher and subscriber at the same time. Currently a free test broker is used. This broker is hosted by [Eclipse Mosquitto](https://mosquitto.org/) for test purposes. It is recommended to create or rent a private broker. This broker can be run locally on just one Wi-Fi network or can run in the cloud to be accessible from over the whole world.