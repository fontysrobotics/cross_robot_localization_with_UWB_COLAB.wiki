A more integrated system - UWB has to be better

could it be possible to use 1 instead of 2 uwb 
After seeing the data from the test results [here](https://github.com/fontysrobotics/cross_robot_localization_with_UWB_COLAB/wiki/UWB-Testing), 2 UWB are being implemented within CoLAB to show where the AGV located and which direction it is facing. Although the test gives an overall good results, using a single UWB is much more desirable instead of using multiple UWB. The reasons are:
* Reduce required component for the CoLAB (less UWB implemented within 1 CoLAB device).
* eliminates possible error. 

### Recommendation
For future research and work, it is recommended to use a single UWB. one idea is to implement a gyro compass inside the CoLAB, this will give the device a true north direction for calibration and gives much more reliable direction interface.