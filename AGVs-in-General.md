An AGV (Automated Guided Vehicle) is a robot that use a variety of sensors to navigate autonomously in an environment. It is primarily used in an industrial surrounding, such as factories and warehouses, for transporting heavy loads.
Currently, AGVs from different brands “see” each other as obstacles and cannot cooperate. The CoLAB is a device that is meant to deal with this problem. In order to design the CoLAB for multiple brands, [a list](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/AGV_Research/Research%20%26%20Test%20AGVs%20List.docx), containing 10 brands of AGVs, has been created. Several aspects of those target robots have been researched, with the idea to make the CoLAB compatible with as many brands as possible. The results of the [research](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/AGV_Research/General_AGV_Info.xlsx) is presented in the next subsections.
It must be noted that the graphs below showcase data that was obtained from available datasheets, user manuals and information presented in the official website of each manufacturer. This means that potentially there might be data that is not added or considered in the research.  
# Sensor list
The CoLAB is an add-on board to the AGV, i.e. it needs to be attached to one side of the robot. In order to move autonomously the vehicle uses multiple sensors, and the case of the designed system should not influence their sensing ability in any way. For this reason a sensor list has been created for each AGV from the selected brands. The sensor list provides information on what sensors are used, their placement and their quantity. Consequently, the combined number of components from all AGVs for each side has been counted and compared in the graph below. 
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoPlacement.PNG)

The graph shows that front side is the most used side of the AGV. This is because, usually the sensors for object detection, 2D/3D mapping and navigation are placed there, so that the vehicle do not collide with any obstacles. Some AGVs also have sonars and other safety sensors at the rear side. Due to those facts, it has been decided that the most optimal placement of the CoLAB  is either on the left or the right side.
The graphs showcases data that was obtained from available datasheets, user manuals and information presented in the official website of each manufacturer. This means that potentially there might be some sensors or devices that are not added to the sensor list. 
# Battery and power specifications
One feature of the power system of the AGVs, which potentially can become useful in the development of this project, is the Autonomy of the power source. Some of the manufacturers provide information regarding operation time of the robot, however in an industrial environment there are various circumstances that may influence the time that the vehicle can operate. For that reason an estimated autonomy value has been derived. The estimation has been made for 40% more power consumption and 80% of the battery capacity, provided by the manufacturers.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoBatteryTable.PNG)![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoAutonomy.PNG)

# Additional AGV information
Apart from the sensor list and the battery specifications, information about AGV dimensions(volume), weight, maximum load and maximum speed has been compiled. The outcome of this research is outlined in the figures below.
 
![]( <div align=”center”> [https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoWeight.PNG]</div>)

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoWeight.PNG)![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoMaxSpeed.PNG)![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoVolume.PNG)![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/AGVinfoMaxLoad.PNG)

