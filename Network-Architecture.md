## UML sequence chart

The figure below shows the UML sequence chart. 
The sequence chart shows the communication and the order of the communication between the different systems in the project. 

This sequence chart helped a lot in developing the software. 
In order to make a good UML diagram with the team, everybody has to be on the same line.

This uml shows all the different systems in the project. 
We have the network, the CoLAB unit, the UWB device and the AGV.

The network represents all the information that can be retrieved from the MQTT broker. 

On the bottom of the diagram an alternative course of action has been added. 
This is an action that could not yet be tested. 
This course of action describes the communication used when the server wants to give a task to the AGV.

![UML sequence chart](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/UML%20sequence%20chart%20CoLAB.png)

## UML class diagram
The entire software consists of multiple python scripts. By dividing the tasks over multiple scripts some of these scripts can be run on a different thread. 
This means that different parts of code can run side by side, uninterrupted by each other. 
The visualisation code kicks off the main code, which in turn starts the other pieces of code. By enabling just 1 loop in the main code, the main code can be run without a visualisation.

The figure below shows an UML class diagram of the software.
The arrows show how the different parts of the software depend on each other.

During the lifespan of the program, the dynamic visualisation takes care of keeping the software running until the window is closed.
This means that when this window closes, so does the rest of the software.

The 2 pieces of code on the left (CoLAB_MQTTviewer.py and CoLAB_admin.py) are debugging tools. These programs can be used to either view the network or send messages on the MQTT network.
This means that they are not linked to the other pieces of code via software, but they are linked via the MQTT network.
These debugging programs can exist with or without the other pieces of code.

![class diagram](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/UML%20class%20diagram%20CoLAB.png)