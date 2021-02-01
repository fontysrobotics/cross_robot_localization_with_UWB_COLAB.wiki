With the location data from the DecaWave UWB, there are many functionalities that can be infer. First and foremost, with these data, the system can have an overview of where different AGVs are and what is in their respective vicinity. This is achieved by finding the difference in coordinate of the tags. A visualization of this functionality is seen below.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/pic%203.jpg) 

Although some AGVs do have the capability to see their respective speed, not all AGV have this feature. By observing how long it takes to reach from one data point to another, there is the possibility of measuring the speed of the AGV. 
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/pic%204.jpg)

To find the orientation of the AGV, two tags will be used with each place at either the front or the rear of the AGV. Then by using the arc-tangent rule, the system can formulate the angle of the AGV comparing to the grid of anchors.
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/pic%205.jpg)