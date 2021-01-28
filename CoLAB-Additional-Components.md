This chapter will discuss about the components that will be used for making the CoLAB PCB. There are 3 main components : LM2596T-5.0/NOPB, LTC4060EFE#PBF, LTC4415EMSE#PBF. The component list for CoLAB PCB can be found in 
[Repository](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/tree/main/PhysicalSystem/Component_List).

## LM2596T-50/NOPB
LM2596T is an integrated circuit for a step-down (buck) switching regulator. It can drive a 3Amps load with line and load regulation. This device has a fixed output of 5 Volt. For this project, the version that is used is 5-lead TO-220. 

Furthermore, LM2596T includes an ensured ±4% tolerance on output voltage under specified input voltage and output load conditions and ±15% on the oscillator frequency. It has an External shutdown, featuring typically 80 μA standby current. The figure below will show the Schematic for creating a fixed 5V output voltage using LM2596T.  The input power is coming from the AGVs, which is 24 Volt. Because the Raspberry Pi is only capable of 5 Volt input with 3.0 Amps, it must use a Regulator to convert the 24 Volt (DC) to 5 Volt (DC). 

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/LM2596_Schematic.png)

The figure below is showing the connection diagram:

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/connection_diagram_LM2596.JPG)

## LTC4060EFE#PBF
LTC4060 is a fast-charging system for NiMH (Nickel Metal Hydride) or NiCd (Nickel Cadmium) Batteries. This component is an SMD (Surface-mount device) component. The figure below will show the schematic for creating the fast charging system for the CoLAB using LTC4060EFE.



The IC automatically senses the DC input supply and battery insertion and removal. Heavily discharge batteries are initially charged at a C/5 rate before a fast charge is applied—furthermore, Fast Charge is terminated using the - ∆V detection method. Backup termination consists of a programmable timer and battery overvoltage detector.   An optional external NTC (Negative Temperature Coefficient) thermistor can be used for temperature-based qualification of charging. The CoLAB PCB can do manual shutdown using the SHDN pin, while removing input power automatically puts the LTC4050 into sleep mode.

In conclusion, the LTC4060 will charge the emergency battery (4xAAA batteries) using the power from AGV when the emergency battery needs to be charge, and it will stop charging the emergency battery when it's full. So, when the emergency battery needs to be used, the power still full.

The figure below will show the LTC4060EFE package.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/LTC4060EFE_package.JPG)


