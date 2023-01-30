* only for Version 1.2 (not v1.1)

# Count and middle
The system ist design to count the row and roll axis movement from one side to the other. But the system has to know where the zero point is.
On startup (plug in) the counters are zero but when the yoke axis are not in the middle than it counts from the position the axis are on startup. That could result in strange behavior. To prevent this you have to tell the Yoke on **every startup** where the middle position is. 

To start the calibration routine just press the calibration button (or Menu-Enter Button). 
The LCD Display  will shown a message to bring all axes to the middle position and push the same button again.

At next we will measure the maximum count value in every direction. With this we will tell the windows system which is the end of the axis. This will result in better Joystick behavior later. 
Move every axis to its end position, the system will measure the value and write is to the lcd display. After measure all directions the system will end the calibration routine automatically.


# Force_max, PWM_max, PWM_min..... what?
okay, this part isn't easy to explain but i will do my best :-)

The windows system will calculate the forces and give it back to you as a value between 0 - 65535 (16 bit). On the Image you see an made-up force furve given from the system.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/Normal_Force.png)

The Motor-Drivers BTS7960 will controlled by a pulsed with modulated signal which can controlled by a value between 0 - 255, this means "0" no movement and "255" maximum movement. The image is showing a made up sin curve send to the motors corresponding to the Force curve above.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/Normal_PWM.png)

Both together. The maximum Force value from system (65535) will result in maximum PWM value to the Motordrivers (maximum movement, 255). A Force value 0 will result in 0 PWM value (no movement).

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/Normal_PWM_Force.png)

