This chapter will discuss about the components that will be used for making the CoLAB charging PCB. There are 3 main components : LM2596T-5.0/NOPB, LTC4060EFE#PBF, LTC4415EMSE#PBF. 

***

## LM2596T-50/NOPB
LM2596T is an integrated circuit for a step-down (buck) switching regulator. It can drive a 3Amps load with line and load regulation. This device has a fixed output of 5 Volt. For this project, the version that is used is 5-lead TO-220. 

Furthermore, LM2596T includes an ensured ±4% tolerance on output voltage under specified input voltage and output load conditions and ±15% on the oscillator frequency. It has an External shutdown, featuring typically 80 μA standby current. The figure below will show the Schematic for creating a fixed 5V output voltage using LM2596T.  The input power is coming from the AGVs, which is 24 Volt. Because the Raspberry Pi is only capable of 5 Volt input with 3.0 Amps, it must use a Regulator to convert the 24 Volt (DC) to 5 Volt (DC). 

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/LM2596_Schematic.png)

The figure below is showing the connection diagram:

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/connection_diagram_LM2596.JPG)

***

## LTC4060EFE#PBF
LTC4060 is a fast-charging system for NiMH (Nickel Metal Hydride) or NiCd (Nickel Cadmium) Batteries. This component is an SMD (Surface-mount device) component. The figure below will show the schematic for creating the fast charging system for the CoLAB using LTC4060EFE.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/LTC4060_Schematic.png)

The IC automatically senses the DC input supply and battery insertion and removal. Heavily discharge batteries are initially charged at a C/5 rate before a fast charge is applied—furthermore, Fast Charge is terminated using the - ∆V detection method. Backup termination consists of a programmable timer and battery overvoltage detector.   An optional external NTC (Negative Temperature Coefficient) thermistor can be used for temperature-based qualification of charging. The CoLAB PCB can do manual shutdown using the SHDN pin, while removing input power automatically puts the LTC4050 into sleep mode.

In conclusion, the LTC4060 will charge the emergency battery (4xAAA batteries) using the power from AGV when the emergency battery needs to be charged, and it will stop charging the emergency battery when it's full. 

The figure below will show the LTC4060EFE package.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/LTC4060EFE_package.JPG)

***

## LTC4415EMSE#PBF
LTC4415 is a dual 4 Amps ideal diode with an adjustable current limit. It contains two monolithic PowerPath ideal diodes, and each of it capable of supplying up to 4Amps with typical forward conduction resistance of 50 mΩ. The diode voltage drops are regulated to 15mV during forwarding conduction at low currents, extending the power supply operating range and ensuring no oscillations during supply switchover. Less than 1µA of reverse current flows from OUT to IN, making this device well suited for power supply ORing applications. the figure below is the schematic to create a switching power from AGV to emergency battery on the CoLAB.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/LTC4415_Schematic.JPG)

The two ideal diodes are independently enabled and prioritized using EN1 and EN2. With the CLIM pins, it is possible to adjust the output current limits from 0.5 Amps to 4 Amps, and It's possible to monitor the ideal diode currents. Moreover, The Open-drain status pins indicate when the ideal diodes are forward conducting. When the die temperature approaches thermal shutdown, or the output load exceeds the current limit threshold, the corresponding warning pins are pulled low.

In Conclusion, With the LTC4415, the CoLAB can switch power from the AGV power to the emergency battery. So, suppose the battery of the AGV is empty. In that case, The CoLAB will not turn off immediately because The CoLAB got extra power from the emergency power to still turning on until the emergency power empty too.

The figure below will show the LTC4415EMSE package.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/LTC4415_package.JPG)

***

## Component List
This subchapter will show the [component list](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/PhysicalSystem/PCB_Design/Components_List/Component%20List.xlsx) to build the CoLAB Charging PCB.
| Components  | Description |
| ------------- | ------------- | 
| Resistor NTC (Negative Temperature Components) | 10KΩ |
| Resistor HOT | 4.42KΩ |
| Resistor LED | 330Ω |
| Resistor PROG | 115Ω |
| Resistor ARCT | 576Ω |
| MJD210 (PNP) | Complementary Plastic Power Transistor |
| Capacitor TIMER | 1.5nF |
| Capacitor BATTERY | 10µF |
| LTC4060 | Fast Charging system for NiMH or NiCd batteries |
| Resistor CLIM (1&2) | 124Ω |
| Capacitor OUT (LTC4415) | 4.7µF |
| Resistor PRIMARY POWER SOURCE (IN 1) | 100KΩ | 
| Resistor PRIMARY POWER SOURCE (EN 1) | 21.5KΩ |
| LTC4415 | Dual 4 Amps ideal diodes|
| Capacitor IN | 680µF |
| 1N5822 |3.0 Amps Schottky Barrier Rectifiers |
| COIL | 33 µH |
| LED_1 | To give a sign if it's charging |
| LED_2 | To give a sign about the Open-Drain Power Supply Output| 


