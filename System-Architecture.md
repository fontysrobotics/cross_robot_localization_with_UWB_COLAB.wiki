The CoLAB devices are connected to something called the CoLAB system. This system includes the **AGV**, **UWB device** and the **CoLAB device**. Within the following the basic architecture of the connection between the different devices will be explained. This will clarify all the connections of a CoLAB devices and the operations of the CoLAB network.

In the figure below, the connections between the different components as well as different networks can be observed. This is the main architecture of the CoLAB system.
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/System%20Architecture.PNG)

From the diagram it is clear, that the CoLAB device includes a wired connection to the two tags, thus not incorporating them entirely. Each CoLAB system is attached and powered by an AGV. The connections and other concepts regarding the architecture will be detailed in the following.
### UWB Network
The UWB network is used for localization. The network is made up of Anchors and Tags. The Anchors are used to give a live position to the tags. This is done through the Ultra-Wide Band. Thus, the tags receive a coordinate position value from the network, that can be read from the UWB device.
### UArt
Using a UArt connection, the position values can be read from the UWB device. The Raspberry pi will do this for both tags at the same time.
### CoLAB Network
The CoLAB network is the collection and connection of all CoLAB devices through Wifi. This is a delocalized network, as there is no master controller between the different CoLAB devices. Each CoLAB Device is always publishing and reading all other devices. The reading process can be selective to represent only the desired AGVs, on each AGV.
### Power Management
The CoLAB system will be powered of the AGV. From research it is known that the AGVs can provide 5, 12 or 24 Volts. Thus, a charging PCB  was designed that can charge the battery of the CoLAB on any of these voltages. The battery is then used to power the raspberry pi which in essence is the CoLAB device. 
