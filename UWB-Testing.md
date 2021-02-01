# Aim 
The aim of this test is to investigate how the Decawave device performs when it is put on a moving AGV.
# Test set up 
A UWB network has been established. The network consists of two tags, four anchors and one listener, which in this case is a smartphone. The anchors have been placed in a rectangular area, 9.7x10 m, and at a height of 2.5m. The tags are then put on the top plate of the MiR 100, at a distance of 65.4 cm between each other.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/UWBTestUWBNet.PNG)

# Test procedure
After the UWB network has been set up and a mission has been uploaded to the MiR 100, the movement is initialised. While the robot is executing its task, the result from the listener is monitored and when it has reached its final goal the log files are generated. Additionally, videos of the movement execution and the position on the pre-generated map from the MiR are recorded.
# Pre-processing data
In order to get valuable information from the outcome of the testing, first the obtained data has been [pre-processed](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/tree/main/Testing/UWB_testing). 
In the beginning and the end of the recording of data, only one tag is sending its location to the listener. These data samples are filtered out. For the creation of the Normal distributions, the data sets are normalised.
# Results and Conclusions
The trajectories that have been tested are: A square, a cross, straight line and stationary position. In this section, only the cross trajectory results will be presented. For more information check the Test Files and videos [ADD LINK].

Firstly, the locations of the front and rear tag are plotted on the same graph, to see if they differ by a huge factor, and if they generally follow the assigned trajectory.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MiRTest2Cross2Tags.PNG)

From the graph it is evident that the data obtained from the tags , is following the cross movement. Nevertheless, some fluctuations can be spotted throughout the data line, for example the section outlined with the red circle. In order to investigate the accuracy of the measurement, the distance between the two tags have been calculated and plotted in the graph below.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MiRTest2CrossDistanceTags.PNG)

The graph shows that the measurement fluctuates around the real distance (65.4 cm). Most of the time the data stay between the range of 65.4±20cm, thus confirming that the Decawave device has an accuracy of 10 cm (it is 20 because the error from the two devices is added). Occasionally, the data becomes really inaccurate, reaching an error of +40 cm. The reason why this happens has not been investigated.

When the robot rotates, the tags change their location as well, meaning that using the raw data to represent the location of the vehicle, is not really appropriate. The middle of the robot does not change its location as the robot rotates. It has been investigated, whether using the middle point of the imaginary distance line between the tags, would improve the accuracy of the location. The graph below presents the result.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MiRTest2CrossMid.PNG)

Comparing the graph above with the results, obtained from plotting the location of the two tags, it is visible that the data is more precise. Especially, at the points of rotation, marked with red circles, the data does not vary as much as the first graph.

It has also been researched, whether taking the average of a certain batch of data points (in the case of this test- 10 data points) will introduce any improvements. The graph below shows the result of that matter.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MiRTest2Cross1Hz.PNG)

It can be concluded that even if the dataset length is decreased 10 times, the information is still usable and do not lead to any drop in accuracy. Using smaller dataset for communicating the location with the network can be really essential, when it comes to process speed. In 0.1s (which is the sampling period of the Decawave device) the AGV will move only a small distance. Reporting this small change for each AGV will fill the communication channel with not so useful information. This activity also requires a certain amount of processing power, this way decreasing the processing speed.

So far the dataset has been discussed, considering only a 2D space, but it can happen, depending on the layout of the environment, that the third dimension (Z) is also of importance. For that reason the error between the height of the front tag and the height of the rear tag has been calculated and plotted in the graph below.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MiRTest2CrossErrorZ.PNG)

It can be observed that the data predominantly lies between ±500 mm, but sometimes peaks till ±2500. It has not been investigated what is causing those peaks.

Finally, the dataset has been compared to the standard deviation. From this graph the relation between the probability that the distance between the tags is equal to a certain value and the instances that this distance occurred can be investigated.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MiRTest2CrossND.PNG)

