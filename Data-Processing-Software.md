# Data Preprocessing
After the Raspberry Pi has received the XY coordinates of the front and the rear tag and they have been appended in a list respectively, the data has to be processed before it is sent via the communication network and is used in any way. All code, presented in this subsection is part of the [CoLAB_sendLocation.py](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Software/CoLAB_sendLocation.py) file.

The Data processing algorithm begins with calculating the average of the XY coordinate values of each tag within a 1s time frame. The Decawave device is sampling with a frequency of 10 Hz or one sample each 0.1s. The issue is that because the CoLAB will be put on a moving system, using such a sampling rate generates a lot of data points that are somewhat inaccurate and not really useful. It has been decided to take the average of each 10 measurements, so that the noise, introduced by the inaccurate samples is filtered out, but the speed is not decreased by a huge factor. The figure below presents the lines of code that take care of the averaging. 
```
if readingCount == 10:
            # preprocess the last 10 readings
            frontTagX = mean(FTagX) # FrontTag and RearTag are arrays 1x2 
            frontTagY = mean(FTagY)
            rearTagX = mean(RTagX)
            rearTagY = mean(RTagY)
```
For the location of the AGV, having two data points each measurement is not appropriate, as in the end what is important is the location of the robot, not the location of its front and rear tag. Using the coordinates of one tag (either the front or the rear) for that purpose, is also not a solution, because when rotating, the vehicle will change only its orientation, i.e. its front and rear side will move while its center will stay relatively stationary (translation-wise). It has been decided that coordinates of the midpoint of the imaginary line, formed by the two tags, will be used as the AGV location coordinates. The figure below presents the geometry, used for calculating the midpoint coordinates.

![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/DataProcessMidPoint.PNG)

The figure below presents the lines of code that take care of calculating the midpoint’s X and Y coordinates (in meters).
```
            # find midpoint location
            midpointX = ((frontTagX-rearTagX)/2 + rearTagX)/1000
            midpointY = ((frontTagY-rearTagY)/2 + rearTagY)/1000
            preProcessedLocation = [round(midpointX, 2) , round(midpointY, 2)]
```
Another feature, sent in the communication channel, is the orientation of the robot. It is calculated using the formula, presented in the figure below. The result of this line of code is the angle between the imaginary line, connecting the two tags, and the horizontal line passing through the Rear tag. The angle is in degrees.  
```
            # find orientation
            preProcessedOrientation = math.atan2((frontTagY-rearTagY), (frontTagX-rearTagX)) * 180/math.pi
``` 
Additionally, an accuracy variable has been added in the data to be sent in the MQTT topic. It is calculated, by finding the absolute value of the error between the calculated distance between the tags and the actual distance, which is manually measured beforehand and included in the [config file](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Software/CoLAB_config.py). Both distances are in centimetres. 

The figure below presents the lines of code, which deal with the accuracy calculation.
```
            # find accuracy
            calculatedDistanceBetweenTags = math.sqrt(math.pow((frontTagX-rearTagX),2) + math.pow((frontTagY-rearTagY),2))/10
            errorDistanceBetweenTags = round(abs(calculatedDistanceBetweenTags-config.distanceBetweenTags),2)
```
After all features have been calculated, they are included in a JSON file, together with the CoLAB ID, and then are published in the corresponding communication channel. 
```
            # build the dictionary with the data to send
            messageToSend = {
              "colab_id": config.colab_id,
              "location": preProcessedLocation,
              "orientation": int(preProcessedOrientation),
              "errorDistance": errorDistanceBetweenTags
            }

            # create a string with the data in JSON format
            payloadToSend = json.dumps(messageToSend)

            # publish the data on the MQTT topic
            publish.single("CRL/location", payloadToSend, hostname=config.mqttBroker)

            # reset the reading count to 0
            readingCount = 0

```
# Network AGV Location processing

On want part it is important to find the location to AGV to determine relative position to each other. This will be good to localize the AGVs for a possible future control system. On the other hand, for the AGVs to be able to avoid each other, they need the location of the AGV in their own coordinate system. 

In order to help determine this, the Location of each AGV in a pre-defined range will be found, by finding the distance and angle to the AGV. From this, the X and Y coordinates based on the AGVs location can be found. Using the preprogramed size or ‘footprint’ of the robot, which is received in the message from each AGV, the AGVs can be plotted on the map and considered as obstacles. The figure below illustrates the information on what information is represented for each AGV about the location of other AGVs
 
![](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Wiki_Images/constructangledistance.gif)

The input point represents the location of the AGV the CoLAB device is on and the blue dot represents the location of another AGV. By passing along the relative angle and distance to the point, the coordinates on any system can be calculated.

### Code

In order to implement this, an [algorithm](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Software/CoLAB_main.py) was written, to process the incoming information about other AGVs. The goal of the code is to find the distance and angle to any AGV that is in a defined range. This information will be collected to a list of AGVs that are in range. Only the AGVs in the range are included. This code runs every time a location message is received from another AGV.

Initially the variables and the desired range the AGVs should be mapped in is defined. This is done in meters as the Input location received from the UWB localization system is also received in meters. The boundary position is found to the position of the AGV that the code is running on. The boundary in this case is set to 100 meters.
```
	global AGVMap
        # calculating the boundaries locations based on the current location of the AGV and the boundarie range
        boundRange = 100
        XBound = [sendLocation.preProcessedLocation[0] - boundRange, sendLocation.preProcessedLocation[0] + boundRange] #in meters
        YBound = [sendLocation.preProcessedLocation[1] - boundRange, sendLocation.preProcessedLocation[1] + boundRange]

        # variable to indicate if the AGV is already in the AGVMap
        AGVInList = False
```
The code then checks whether the AGV is in range. If it is, only then does the code proceed to calculate the distance to and angle to the AGV. The angle is found with respect to the positive x-axis.
```
        # check if the received AGV location is within the set boundaries from the AGV
        if XBound[0] <= payloadReceived["location"][0] <= XBound[1] and YBound[0] <= payloadReceived["location"][1] <= YBound[1]:
            # calculate the distance from this AGV to the received AGV location
            DistancetoAGV = math.sqrt(math.pow(payloadReceived["location"][0]- sendLocation.preProcessedLocation[0],2) + math.pow(payloadReceived["location"][1]- sendLocation.preProcessedLocation[1],2))
            # calculate the angle from this AGV to the received AGV location
            #AngletoAGV = math.atan2((payloadReceived["location"][1]- sendLocation.preProcessedLocation[1]),(payloadReceived["location"][0]- sendLocation.preProcessedLocation[0])) * 180/math.pi
```
To make sure the information is stored appropriately and not doubled. To do this, the distance and angle information are associated with the CoLAB ID.
```
            # store the CoLAB_ID together with the distance and angle to the AGV
            infoList = [payloadReceived["colab_id"], round(DistancetoAGV, 2), payloadReceived["location"], payloadReceived["orientation"]]
```
If the CoLAB ID is included on the AGV Map list already, the distance and angle values will be updated instead of appending the list with a new line. Once the AGV list is updated, the loop is exited to make the process as fast as possible, and not check the rest of the list, as each AGV can only be on it once.
```            
# check if the AGV is already in the AGVMap
            for i in range(0, len(AGVMap)):
                if AGVMap[i][0] == infoList[0]:
                    # update the AGV information to the new information
                    AGVMap[i][1] = infoList[1]
                    AGVMap[i][2] = infoList[2]
                    AGVMap[i][3] = infoList[3]

                    # set AGVInList true to indicate that this AGV is already in the AGVMap
                    AGVInList = True
                    # exit the for loop if a match is found
                    Break
```
If the AGV is not in already included on the list, the list will just be appended to the new AGV.
```
            # if the AGV was not found in AGVMap then add it
            if AGVInList == False:
                AGVMap.append(infoList)
```
The code also has the possibility to print the list of AGVs in range and their distance and angle information for debugging purposes.
```
            # display the current AGVMap list
            if debugPrints == True: print('AGVs within', boundRange, 'meters:', AGVMap)
```

