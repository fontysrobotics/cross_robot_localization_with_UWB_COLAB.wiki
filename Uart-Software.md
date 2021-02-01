There are many options to access the UWB device for location data. The two communication protocols that was explored are UART serial and SPI. The advantage and disadvantages of both protocols will be discussed below.

SPI is the first type of communication protocol that was researched. The data flow of SPI is continuous as there is no start or stop bit. This could be seen as both good and bad impact. SPI boast a faster speed for communication messages thanks to the continuous flow. But since there is no stop bit, no acknowledgement could be confirmed which mean data could be lost without the knowledge of the system. As there are separate MISO and MOSI line, data can be transfer and receive at the same time. However, SPI requires a dedicated UWB device, besides the two tags, acting as a listener to be able to receive location information. This listener could lead to interference. Although this have not been tested but if two tags are placed within 15 centimetres of each other, the error margin is more significant. Also, since there is no parity bit, SPI cannot error check messages its receiving.

UART serial is the second choice and the communication protocol that was used in this project. UART is simpler to operate than SPI as it uses USB connection to communicate. One drawback of UART is the message size, a maximum of only 9 bits of data. Because the data require a stop bit from 9 bits of data, transfer rate is limited. But with the stop bit, the system can acknowledge if the data arrives correctly. Also, by using parity bit, the system can error check messages before receiving.

For the connection between the CoLAB’s raspberry pi and the UWB chip, UART serial was the chosen protocol. No extra listener is required. Since the location data transferred is small, UART 9-bits data size is more than sufficient to send. As the two tags requires power through USB, combining power and communication is also a reason to choose UART.

# Explanation of UART serial code

The code below is within the config of the main [sendLocation](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/blob/main/Software/CoLAB_sendLocation.py) function and is used to set up serial config for both tags such as the correct baud rate that the UWB chip uses. The code also set up the size of the message with eight bits of data and one stop bit. Next, in order to access the UWB’s UART API through serial, a double-tapping of the enter key is needed to. With this, all necessary configuration for serial read to receive information is done.
``` 
    #Front tag serial config
    serFront = serial.Serial()
    serFront.port = '/dev/UWBfront'
    serFront.baudrate = 115200
    serFront.bytesize = serial.EIGHTBITS 
    serFront.parity =serial.PARITY_NONE 
    serFront.stopbits = serial.STOPBITS_ONE 
    serFront.timeout = 1
    serFront.open()
    serFront.write(b'\r\r')
    time.sleep(1)
    serFront.close()
```
Within the main sendLocation function, for serial reading, the code will utilize the command “apg” from the DecaWave UWB. This command, when used, returns the location value based on the trilateration method used by DecaWave UWB. The message format is: “apg: x:### y:### z:### qf:###”. Once the message is returned, the code will read the data from the serial ports and pre-process it by removing unnecessary characters. Then the data will be saved globally within the function as a float array. The information within the array will be append to variables for further processing. The code below is an example for the front tag only.
```
# use “apg” command and read location data from UWB Front tag
      serFront.write(b'apg\n')
      serFront.readline()
      dataFront = str(serFront.readline())
# pre-process location data to create array
      dataFront = dataFront.split(' ')
      dataFront[1] = float(dataFront[1].replace("x:","")) 
      dataFront[2] = float(dataFront[2].replace("y:","")) 
      dataFront[3] = float(dataFront[3].replace("z:","")) 
      dataFront[4] = dataFront[4].replace("qf:","")
      dataFront[4] = float(dataFront[4].replace("\\r\\n'",""))
      dataFront.pop(0)
# save data from location array for further processing
      FTagX.append(dataFront[0])
      FTagY.append(dataFront[1])
```
