due to the goal of this project, another AGV besides the Mir100 is required to test the possibilities of CoLAB to control multiple AGVs from different manufacturer. Therefore, the Omron LD-60 is chosen for this project due to its availability in Fontys. To give the reader an easier time, a summarize of useful information from the Omron LD-60 manuals can be found below. Should the reader wish to find the complete documentation, can be found [here](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/upload/main/AGV_information/User_Manual_Omron) and refer to the [Omron Website](http://www.ia.omron.com/). 
***

##   LDPlatformOEM_UG:
###  **Physical Overview (_Page 11 - 17_)**

In this Section, the physical overviews of Omron LD-60 are shown here.

*  **Physical Layout of Omron LD-60**


![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_Omron/omron%20layout.jpg)

| Callout | Description | Callout | Description |
| --- | --- | --- | --- |
| A | LD Platform Core| F | Safety Scanning Laser|
| B | Platform Sonar Controller | G | Low Front Laser |
| C | Rear Sonar X4 (2 pairs transducers) | H | Light Disc x2 |
| D | Battery Door Skin| J | Front Bumper |
| E | Joystick/ Ethernet Access Panel | K | Front Caster x2, Drive Wheel x2, Rear Caster x 2|

* **Physical Interface**

_Operator Panel:_
The operator panel includes a screen, an E-stop button, ON and OFF buttons, a brake-release button, and a keyswitch (which can be lock, in either position, and remove the key).

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_Omron/Operator%20Panel.jpg)

_Joystick:_
This method is used for manually controlling the AGV, mostly when making a scan to be used for generating a map. one joystick for each AGV is needed, Once a map is generated, the map can be shared with multiple AGVs working in the same space.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_Omron/Joystick%201.png)

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_Omron/Joystick%202.png)
***

### Software Overview (_17 - 22_)
All available and supported software for operating the Omron LD-60 are provided in this section, with the additional information for setting up the Omron LD-60 using MobilePlanner. For further information about the software manuals can be found in [Mobile Robot Software Suite User Guide](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_Omron/MobileRobotSoftwareSuiteUserGuide.pdf) and [Enterprise Manage 2100](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_Omron/EnterpriseManagerUG.PDF). There is an additional way for communication with Omron LD-60 using ROS which uses ARCL, which can be found [here](https://github.com/zach-goh/Omron_LD_ROS_Package#readme).
