The DecaWave UWB device provides a solution to real time localization system (RTLS) network. Many solutions had been done but not many would provide the localization across different AGVs platform. UWB technology has been in used since the 1960s and it provides a lower power spectral density of -40 dBm/MHz so as to avoid interference with other frequency like Wi-Fi or Bluetooth. The accuracy of the UWB technology is also high, error margin is within centimeters. The DecaWave UWB system consist of tags which are located on the AGVs, and anchor nodes which are placed around the needed workspace. In order to setup a network, there are two possibilities: creating the network through DRTLS app from DecaWave or through the serial communication. Both are described in the [DW1001-DEV board documentations](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/UWB_Documentation/Extra_UWB_Information/DWM1001-Firmware-User-Guide.pdf). 

The system uses the Two-Way Ranging method to communicate. This method works similarly to a ping system as seen in figure below. Each message the tag send is included with a time stamp. The tag transmits a poll with its identifier to the anchor. Once a response from the anchor is received, the tag will send a final response with all related time stamps. By determining the time it takes for a signal to finish around trip, the distance between them can be calculated as follows:
```
𝑇𝑜𝐹 = ((𝑇𝑅𝑅− 𝑇𝑆𝑃) − ( 𝑇𝑆𝑅−𝑇𝑅𝑃) + ( 𝑇𝑅𝐹−𝑇𝑆𝑅) − ( 𝑇𝑆𝐹−𝑇𝑅𝑅))/ 4
```
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/pic%201.jpg)
 
To determine the location of a UWB tag, the trilateration method was used. This method can be understood with the figure below. This method then find the intersecting point of 3 circles with the distance of each anchor to the tag as the radius of the respected circle. Because of this, the tag needs to send out polls to a minimum of 3 anchor nodes. By getting the distance between the tag and the anchor nodes, the UWB device would process the information into localization data using this formula:
```
〖(x_i-x)〗^2+〖(y_i-y)〗^2=〖r_i〗^2
```
Where x_i and y_i are the coordinates of anchor number i, x and y are the coordinates of the tag.
  
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/pic%202.jpg)