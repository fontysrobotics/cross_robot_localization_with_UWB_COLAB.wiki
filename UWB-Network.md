## Setting up the anchors
First pick a point which will be 0,0. This can be an anchor. Place the anchors in such a way that the tag will always remain between at least 3 anchors. When using 4 anchors a square would be a good shape.The position of the anchors should be measured as accurately as possible. The position of the anchors is a very important value since these determine the location of the tags used in the network.

## Setting up the network using the Decawave DRTLS manager.
The first step to set up the UWB devices and create a network is to download the app.
The newest version of the app can be found on the [website](https://www.decawave.com/product/mdek1001-deployment-kit/) of decawave. 
A version of the app is included in the [repository](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/UWB_Documentation/DRTLS_Manager_R2.apk). This is an .apk file. This means that it is an android app.
The app uses Bluetooth for communication between the phone and the UWB devices. You need to give the app permission to use Bluetooth on your phone. 
If you do not the app will not detect any UWB devices.

Once the app is opened, 2 options will be presented:
* Start device discovery
* Instructions

![Start screen of DRTLS manager.](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/DRTLSmanager1.png)

The instructions tab gives instructions for use of the app.

When selecting the “Start device discovery” option, the app will ask you to turn on your Bluetooth and give it access to the Bluetooth communication.
After Bluetooth access has been granted, the app will search for UWB devices that are powered on and that are nearby. 

These devices will be labelled under 3 categories:
* Networks
* Unassigned devices
* Unassigned networks

By tapping on an unassigned device, a new network can be made. By tapping and holding on an unassigned device the selection mode is activated. 
Using this you can easily select multiple devices. 
Creating a new network is simple. By tapping on an unassigned device, a new network can be created.
A pop up shows up. In this popup you can specify the name of the network. Tap save to save the new network. 
The created network now shows up in the “networks” category. The devices selected from “unassigned devices” will now move from the “unassigned devices” category to the created network.

![Second screen of DRTLS manager.](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/DRTLSmanager2.png)

By tapping a device, the settings of this UWB device can be modified. 
In the settings the devices can be set up either as a tag or as an anchor. 

To set up an anchor:
* Node type: 			Set to “Anchor”
* Network: 			Add the anchor to the desired network
* UWB: 				Set to “active”
* Stationary update rate:	Set this update rate to the highest frequency possible.
* Initiator:			Check this box with at least 1 anchor.
* Position:			Fill in the measured values of position of the anchor.

To set up a tag:
* Node type:			Set to “Tag”.
* Network:			Add the tag to the desired network.
* UWB:				Set this setting to “active”
* Normal update rate:		Set this to the highest frequency.
* Stationary update rate:	Set this to the highest frequency.

In the settings a lot of icons are used. 
The figure below explains what these icons mean.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/DRTLSmanagerIconDescription.png)


