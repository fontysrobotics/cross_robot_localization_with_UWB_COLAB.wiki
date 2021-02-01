
***
As a solution to the localization of multi-vendor AGVs the CoLAB device was created. CoLAB stands for Communication and Localization Add on Board. The following wiki page will dive deeper into the designs and operations of this device.
***
# CoLAB Introduction

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/CoLAB%20Housing.png)

A CoLAB device brings a method of communication to each AGV. By connecting the various CoLAB devices communication between various AGVs becomes possible. The main addition of the CoLAB device system is that it does not only provide a method of communication, but of localization. The localization will be done using Ultra Wide Band (UWB) technology. This is crucial as this way each vendor’s AGV is localised on the same independent coordinate system. 

This device thus has the potential to provide brand new solutions to two crucial problems, collision avoidance between AGVs and ultimately setting up a delocalized control system. Within this control system, each AGV would be determine on board whether it is in the most efficient state (battery, position, speed etc.) out of all AGVs to complete said task. In the end the AGV that would be most efficient at a task would complete it.

# Contents
Within this wiki page the relevant information regarding the CoLAB devices and the CoLAB localization network will presented. The 3 most components of the system will be elaborated on, namely the AGVs, the UWB devices used for localization and the CoLAB device. The system architecture and software o the localization network will also be presented. In the end there is significant information regarding the result and future possibilities of the system.

* **AGV Information** – The pages in this section will discuss the relevant information used to connect the CoLAB device to AGVs. While all AGVs in general will be discussed, the two AGVs used in the final use case, the Mir100 and the Omron LD65 will be elaborated on in greater detail.

* **UWB Information** – Within this section the pages detail the relevant information regarding the UWB devices used for the localization. This will detail how they work, and how to work with the UWB boards. Some testing data used for the design of the system can also be viewed.

* **CoLAB Design Information** – The CoLAB section discusses the design specification of the device. This details the controller specifications, and the general charging of the system. A basic physical design will also be presented and is available in the repository to reproduce.

* **System Architecture** – This section details the architecture of the system. This is divided into 3 parts, the CoLAB architecture, the CoLAB network architecture, and the Software architecture.

* **Software** – The pages in this chapter details the software design and features implemented. A detailed explanation of the commands available from the system can be found here.

* **Testing Results** – The chapter details all the testing results of the final solution of the CoLAB system. Each scenario will be explained separately.

* **Future Possibilities** – The following chapter gives various possibilities on future features that can be implemented as part of the CoLAB system. The possibilities with the system will also be discussed in this chapter.

* **CoLAB Conclusion** – The pages within this section will summaries the features of the system as well as its limitations, thus providing a final overview of the CoLAB device.