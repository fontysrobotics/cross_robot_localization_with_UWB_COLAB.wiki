````Visualisation
So far, the only result that could be shown were a lot of lines of texts and numbers. 
To easily show the location of the AGV’s in the network a visualisation is wanted.

Needed for this project is a dynamic visualisation of the received locations of other AGV’s. 
Since this project works with coordinates for the locations, it is the easiest to use this in the visualisation.

There are a lot of python libraries for visualisations in Python. 
Some of these libraries are PySimpleGUI, Tkinter etcetera. These libraries can be used to make a static GUI. 
Most of the libraries available for visualisations do not work with a coordinate system. 
These systems are made for a one time setup of buttons and fields to use. 

To overcome this issues a more mathematical library has been chosen. 
The chosen library is matplotlib. 
According to its website:  

[Matplotlib is a comprehensive library for creating static, animated, and interactive visualizations in Python.](http://matplotlib.org)

Using the matplotlib library a window with a graph inside could be created. The figure below shows this window. 
The graph in this window contains 2 axis: The x axis and the y axis. The point with coordinate 0,0 is in the middle of the plot. 
This point represents the local CoLAB unit.
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/Visualisation.png)

To best interpret this visualisation look at the situation from above. The point 0,0 on the graph is the location of the local AGV. 
Any number of dots can appear on this graph. These points represent AGV’s nearby. 
When a dot appears on the point 0,2 (2 meters in front of the local AGV) this represents an AGV being right in front of the local AGV. 
When this other AGV’s move, the dots will move as well. 
With this plot the location of the all of the AGV’s relative to the local CoLAB will be visible. 

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/Visualisation.png)



