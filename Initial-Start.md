# Important!
Please make the first starts without Motor Power and check if everything is working correctly.
Use the Serial Debug Mode to test all Yoke parts first before turn on the Motor Power.

## Serial Debug
This part is later taken over by the Yoke Windows app.

Open the Project with Arduino IDE and uncomment the Serial Debug line in the defines.h

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/InitialStart/Start_01.png)

Upload it to the Arduino (see chapter Programming).
Open the Serial Monitor.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/InitialStart/Start_02.png)

In the Serial Monitor all Sensor and Button states will be displayed. Check there if everything is working right.
If finished comment out the SERIAL_DEBUG line and upload the code to the Arduino.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/InitialStart/Start_03.png)

### Be careful with the next test. I am not responsible for any damage to man and machine. Be careful when handling electronics and mechanics.

The Yoke is now ready for the first test with Motor Power. Be careful, the Axis can now suddenly move.
Turn on the Motor Power and press the calibration button. After a small delay the axis should move, first the Roll axis and than the Pitch axis.
Do you get beep codes or (if jumper not set) light codes? Than see chapter Beep-Codes.

