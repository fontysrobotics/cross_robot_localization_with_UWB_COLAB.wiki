
The following list outlines the current limitations of the CoLAB system. This will provide a better idea of how far the CoLAB system was implemented and what potential details might be limits to a future implementation of the system.

* Currently, the work done for this project has only been tested on the MiR 100 and Omron LD-60, as those are the only two AGVs that the team had access to. Potentially in the future, the compatibility of the CoLAB with different brands from the established list of AGVs, needs to be investigated.

* The CoLAB is designed to communicate only the AGV's ID, location and orientation and an accuracy error. This error is currently not used, apart from being calculated, but it can potentially be used to filter out data with low accuracy. Additional features of the AGV, like current status, battery level, speed, etc. can be sent via the communication channel, but for this project the implementation has been limited to only the four features, stated above.

* The UWB devices (tags and anchors) are not powered by the AGV and require additional power source. The current UWB network is limited to 4 anchors, this number can be altered in the future, but decreasing it will lead to less accurate measurements.

* The CoLAB relies only on the two fans for cooling the system. No dust filters are included at the fan slots, this is a matter that potentially can be resolved in the future development of the product.
