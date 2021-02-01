In order to create the CoLAB device, the key ingredient is the controller. The controller will have to run the entire localization system and communication system; thus, it is crucial to pick an adequate one. To ensure that the best was picked, the base requirements were defined, and only controllers that could handle the basic tasks were considered. The best one will be picked based on how well and easily they perform the required tasks.
# Requirements

In the CoLAB device, the controller is where everything happens. It handles the connection to the AGV, to the UWB network and to other CoLAB devices. In order to handle all these actions, the controller must be able to handle a few key tasks. A list of these can be found below.

* Connectivity Through UArt and SPI
* Wifi Capable
* Ethernet Connection
* Processing power – how to define this?

# Selection

To select the controller that fits best, a selection of them were compared based on the previously defined requirements. In the following table, the summary of the properties of the chosen controllers can be found.

|Controller	|[Raspberry Pi 3](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Microcontroller_Datasheet/rpi_DATA_2711_1p0_preliminary.pdf)	|[ESP 32](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Microcontroller_Datasheet/esp32_datasheet_en.pdf)	|[Arduino Uno](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Microcontroller_Datasheet/Arduino-A000066-datasheet.pdf)|
| ------------- | ------------- | ------------- | ------------- |
|UArt and SPI	|Yes	|Yes	|Yes|
|Processing Power|	|	|	|
|Wifi	|Yes	|Yes	|No – with Wifi add on|
|Ease of Use (1-5)	|4	|3	|2|
|Ease Coding (1-5)	|4	|3	|4|
|Ethernet Port	|Yes	|No	|No – with add on|

The decision was made to go with a Raspberry Pi. This was due to its ease of use physically. It already comes with all features implemented on the board. It is also easy to code as the UWB devices API is written to be used with a Raspberry. Raspberrys are often used for communicating with other devices such as AGVs thus this will also be easier to set up. Both the Arduino and the ESP would have required additional components to accomplish the basic functions. This would have made are design more complex and longer to complete as parts would have taken longer to arrive.

In order to incorporate the Raspberry pi into the system and create a charging circuit for it, the data sheet of the device was used. This can be found in the Repository.
