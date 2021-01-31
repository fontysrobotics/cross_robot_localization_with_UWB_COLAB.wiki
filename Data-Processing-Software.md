How and why - motivations benefits future 
# Data Preprocessing
After the Raspberry Pi has received the XY coordinates of the front and the rear tag and they have been appended in a list respectively, the data has to be processed before it is sent via the communication network and is used in any way. All code, presented in this subsection is part of the CoLAB_sendLocation.py file. [INCLUDE LINK]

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
Additionally, an accuracy variable has been added in the data to be sent in the MQTT topic. It is calculated, by finding the absolute value of the error between the calculated distance between the tags and the actual distance, which is manually measured beforehand and included in the config file[Note:LINK THE FILE]. Both distances are in centimetres. 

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
