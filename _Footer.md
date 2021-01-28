# CoLAB PCB components
This chapter will discuss about the main components that will be use for making the CoLAB PCB. There are 3 main components : LM2596T-5.0/NOPB, LTC4060EFE#PBF, LTC4415EMSE#PBF.
## LM2596T-50/NOPB
LM2596T is an integrated circuits for a step-down (buck) switching regulator. It can driving a 3A load with line and load regulation. This device has a fixed output of 5 Volt. For this project, the version that being used is 5-lead TO-220. 
Furthermore, LM2596T also include a ensured ±4% tolerance on output voltage under specified input voltage and output load conditions, and ±15% on the oscillator frequency. It has External shutdown, featuring typically 80 μA standby currentt. The figure below will show the schematic for creating a fixed 5V output voltage using LM2596T.

[[(/cross_robot_localization_with_UWB_COLAB/PhysicalSystem/Component_List/LM2596_Schematic.png)]]

The input power is coming from the AGVs, which is 24 Volt. Because the Raspberry Pi only capable with 5 Volt input with 3.0 Amps It is a must to use a Regulator to convert the 24 Volt (DC) to 5 Volt (DC). 

 

