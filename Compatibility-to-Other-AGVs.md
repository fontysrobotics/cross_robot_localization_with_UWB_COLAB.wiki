Until now, only Mir100 that is successfully being implemented with the CoLAB by using the Rest API as the communication method. While for the  LD-60 was not very successful, the reason is because for implementing other communication method (such as Rest API). Omron LD-60 needs external device namely EM2100 which can be found [here](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/AGV_information/User_Manual_Omron/EnterpriseManagerUG.PDF) , this device will later be used by the LD-60 as the command control and to select which communication method desired by the user. This means, to get such device the project group has to order it, which is not reasonable. 

## Recommendation
For future works and research. It is recommended to:
* find any AGVs that are user friendly and can use universal communication method such as Rest API without the needs of additional device.

* Choosing AGVs that has universal ports are recommended as well, these will allow for external implementation such as designing power supply for CoLAB from the AGV much simple in the future.


