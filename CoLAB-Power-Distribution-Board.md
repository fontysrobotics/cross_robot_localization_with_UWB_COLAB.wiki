![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/WhatsApp%20Image%202021-01-27%20at%2012.03.13.jpeg)

To make CoLAB compatible with as many AGV’s as possible it must be considered that not all AGV’s will have the power output and thus will have to be converted to a suitable 5 volts for the Rasberry PI. CoLAB should also have a reserve battery in case of the AGV running out of power.

# The design

Due to the required features for CoLAB’s power distribution board 3 functions will have to be designed: DC-to-DC step-down converter, battery charging, and power selection.

# DC-to-DC step-down converter

Because not all AGV’s do not have the same output voltage a wide array of possibilities should be accounted for. The DC-to-DC step-down converter has an input range from 5 to 40 volt. This has been chosen since most AGV’s either have a power output of 5, 12, or 24 volts thus the required range should cover between 5 and 24 volts. To achieve this the LM2596 has been chosen to step-down the voltage. The [LM2596](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/PhysicalSystem/PCB_Design/Datasheets/lm2596%20(1).pdf) has a feedback loop allowing for a self-adjusting output which stays constant at 5 volts. In the figure below the schematic for the DC-to-DC step-down converter is shown. The LM2596 allows for a maximum of 3 amps.
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/picture1.PNG)

# Battery charging

To ensure no sudden shutdowns of CoLAB a reserve battery must be used. The battery must be always kept full so it must be able to be charged inside the CoLAB. The battery must be safe and not be able to damage the AGV in any way possible. Next to this the reserve battery must be able to last for at least 15 minutes at a power consumption of 15 watt. After looking at available battery choices on the market it was decided that Nickel-Metal-Hydride (NiMH) batteries would be used. NiMH batteries are widely [available](https://batteryuniversity.com/learn/article/nickel_based_batteries), safe to use, and has a high cycle count . The downside of NiMH batteries is that it requires a complex charge algorithm and thus needs a special charging IC. Four triple A [batteries](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/PhysicalSystem/PCB_Design/Datasheets/0900766b816d2c04.pdf) with a voltage of 1.2 and a capacity of 1.1Ah have been put in parallel such that the output is 4.8 volts. To charge the batteries the LTC4060 was chosen. The LTC4060 is specifically designed to charge up to four NiMH batteries in series. The LTC4060 charges the batteries without the need of a microcontroller. The LTC4060 independently checks the battery voltage and if it needs to be charged or not, preventing overcharging. The schematic for the [LTC4060](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/PhysicalSystem/PCB_Design/Datasheets/4060f.pdf) can be found in the figure below. [LTC4060 Datasheet].
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/picture2.PNG)

# Power Selection

Now the input is converted to 5 volts anf the batteries are properly charged there are two power supplies in the system. A choice between which one is chosen when should be made. Under normal circumstances the AGV’s power should be used but when is not available the system should switch to the reserve battery power. To do this the LTC4415 was chosen. The LTC4415 is a IC specifically designed to select between 2 inputs with a priority to one. This means that the LTC4415 will use the priority input when available but the second input when the first one is no longer available. By putting the AGV power to the priority input and the battery power to the other it is possible to select the right power source at all times. The schematic of the [LTC4415](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/PhysicalSystem/PCB_Design/Datasheets/4415fa.pdf) can be found in the figure below.  

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/picture3.PNG)

# Full board design

Now that all individual blocks have been designed it is possible to create one schematic with all blocks as seen in the figure below.
The component values can be found below.

|Name	|Component|
| ------------- | ------------- |
|C1	|Capacitor 680μF|
|C2	|Capacitor 220μF|
|C3	|Capacitor 1.5nF|
|C4	|Capacitor 10 μF|
|C5	|Capacitor 4.7μF|
|L1	|Coil 47μH*|
|R1	|Resistor 4.42KΩ|
|R2	|Resistor NTC 10KΩ|
|R3	|Resistor 115Ω|
|R4	|Resistor 576Ω|
|R5	|Resistor 330Ω|
|R6	|Resistor 330Ω|
|R7	|Resistor 100KΩ|
|R8	|Resistor 100KΩ|
|R9	|Resistor 124Ω|
|R10	|Resistor 124Ω|
|D1	|Diode 1N5824|
|D2	|LED 0.7Vf|
|D3	|LED 0.7Vf|

*L1 is 47μH to allow up to 40 volts input.

Now that the schematic has been designed it can be designed as a PCB. The restriction for the PCB is that it must fit within 60mm by 90mm. The design for the PCB can be found [here](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/tree/main/PhysicalSystem/PCB_Design).

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/MicrosoftTeams-image%20(1).png)
