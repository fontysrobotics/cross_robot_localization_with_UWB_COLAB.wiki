# Description

To make sure the system was working, there were various simple test run on the device. The purpose of this test was to see if the code runs appropriately with all devices connected, and if it returns the measurements desired. Thus, precision and the actual values of position and orientation that appeared during the test were ignored. At a successful completion of the test, the software is ready to step into the next phase of testing.

# Set up

In order to test whether the system was working properly and if the visualization software was running appropriately and accurately, 3 CoLAB devices were used. Two of the CoLAB devices were connected to two AGVs the mir 100 and the Omron LD. The third was connected to a stationary table. For each system the front and rear tags were adequately set up. The AGVs were moved around during the test. The visualization graph of all 3 CoLABs was recorded through VNC connection. 

# Results

The results can be observed in [this video.](https://youtu.be/OL2zPpgB9QE) The video shows what happened and the graph of what the CoLAB attached to the table sees while the AGVs are moving. The messages received and sent by the AGV can also be seen on the screen. The capture of all three CoLAB graphs can be found [here.](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Testing/CoLAB_Testing/CoLAB%20Result.mp4)

# Evaluation

The code worked to initiate a communication between the AGVs and at 1 Hz frequency it graphed the location of each AGV. It can be seen that on the graph the relative position of the AGVs can be seen. Here, the AGV that the recording is from is always at the origin and the rest of the points are moving in relation. This part of the code works great and the video matches with the graphed path. However, there is some delay in the graph. This can also be due to the VNC connection.

Overall the video shows that the test was a success and that the CoLAB system works. Although its location measurement accuracy was not put to the test this time. However, form previous test an accuracy rating is included. This rating rates whether the point is accurate enough to measure. This can be worked with in the future to determine what time of actions make it inaccurate, such as turning.