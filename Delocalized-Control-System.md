For setting up the network, the first thing that needs to be done is deciding how to control the network system. For the CoLAB network, the goal was to create a delocalised network to localize the AGVs. This would allow for the implementation of a decentralised control system, where there is no master, just equal peers. In the following all features that were implemented to make this possible will be discussed.

For starters the localization system is built on a network with equal peers and no master. This is important as it gives the main architecture to the system. This will make it easy to implement the control functions. It is important to note that the system works the same on each CoLAB device, this will most likely have to be carried out with the implementation of the control functions.

To implement a delocalised control system, each AGV has to be able to calculate its own cost function t complete a task. Implementing this cost function is the implementation of the control system. The AGV with the lowest cost will complete the task given. This has been implemented, thus manually the AGVs can already be controlled.

In summary, the two features to implement are the cost function and a way to classify missions in the implemented system. The second part will depend on the required functionality from the system, however each task needs to be implemented on the coordinate plane defined in the UWB system.


