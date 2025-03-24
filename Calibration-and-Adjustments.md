# OLD VERSION!!

* on Version 1.3 these settings are adjusted by Windows App see [here](https://github.com/gagagu/Arduino_FFB_Yoke_App)

# Power
**Im using a separate AC power switch to enable the AC power when motor movement is needed. This will make sure that the System will do unwanted movement while making some adjustments!**

**Unwanted movement of the Yoke can result in injuries and damage! I'm not responsible for that!**

# Count and middle
The system ist design to count the row and roll axis movement from one side to the other. But the system has to know where the zero point is.
On startup (plug in) the counters are zero but when the yoke axis are not in the middle than it counts from the position the axis are on startup. That could result in strange behavior. To prevent this you have to tell the Yoke on **every startup** where the middle position is. 
To start the calibration routine just press the calibration button (or Menu-Enter Button). 

**Version 1.3.5**

The LCD Display will shown a message to move all axes from one end to the other to detect the middle position by ir sensors. When the middel is found the LCD Display will shown a new message.

**Version 1.3.0**

The LCD Display  will shown a message to bring all axes to the middle position and push the same button again.

**Version 1.3.0 and 1.3.5**

At next we will measure the maximum count value in every direction. With this we will tell the windows system which is the end of the axis. This will result in better Joystick behavior later. 
Move every axis to its end position, the system will measure the value and write is to the lcd display. After measure all directions the system will end the calibration routine automatically.


# Force_max, PWM_max, PWM_min..... what?
As described above the Motors are 
## Force_max
okay, this part isn't easy to explain but i will do my best :-)

The windows system will calculate the forces and give it back to you as a value between 0 - 65535 (16 bit). On the Image you see an made-up force furve given from the system.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/Normal_Force.png)

The Motor-Drivers BTS7960 will controlled by a pulsed with modulated signal which can controlled by a value between 0 - 255, this means "0" no movement and "255" maximum movement. The image is showing a made up sin curve send to the motors corresponding to the Force curve above.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/Normal_PWM.png)

Both together. The maximum Force value from system (65535) will result in maximum PWM value to the Motordrivers (maximum movement, 255). A Force value 0 will result in 0 PWM value (no movement).

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/Normal_PWM_Force.png)

Now let's talk about reality....
I've found out that XPForce will never give me the maximum value (65535) which is possible. The maximum value I've measured was nearly 15000. Surely it will be adjustable but i left the XPForce setting in default. If 65535 Force = 255 PWM than 15000 Force will be nearly 58 PWM. This will mean you will never feel anythig!
To prevent this I've added a Potentiometer to lower the maximum foce value on maximum PWM Value. If you lower the value to 15000 than the system will send the PWM value 255 to the Motodrivers when 15000 is reached, not on 65535.

See the both following images. The "Max Force" Value is lowered to 10000, this means on 10000 force and above the motors will set to max speed (255 PWM).
On the first image the Force curve has a maximum of 65535 (as normal). Every time the force value will reach 10000 and above the PWM Value will set to 255, below it will corresponding calculated.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/MAX_FORCE_10000_1.png)

The second image is shown a force curve under the maximum of 10000 by setting the Max_Force Potentiometer value to 10000. The PWM value will follow the force value.

**In one sentence:** The MAX_Force Potentiometer sets the force limit when the motor will run in full speed.

## PWM_max
As described above the Motor Drivers will controlled by a PWM value between 0...255, will mean on 255 the Motor will run in full speed and a 0 value wil stop the Motor.

But, I've found out that full speed is really too much for the system and will eventually damage the gears on hard movements. A value between 140-160 seems to be a good value for the maxmimum speed (max force).

I've implemented a Potentiometer to reduce the maxmimum PWM speed the Motor will get on maxmimum Force.
Normally:

Force 65535 = PWM 255 (max)

With the MAX_Force Potentiometer we have reduced the maximum Force value received from the windows system to 10000. This means

Force 10000 = PWM 255  (max)

If we reduce the MAX_PWM value to 150 (as exapmle) than

Force 1000 = PWM 150 (max)

On the image you can see the pwm curve will follow the force curve but will never above 150 PWM.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/MAX_PWM_150_1.png)

## PWM_min
On my further tests with the settings described above i had the problem that you won't feel lower forces. All forces under a certain PWM value (nearly 40-50) are not be felt on the yoke. That means you have a kind of hole in the "feel curve". To solve this i have to add a third Potentiometer PWM_Min which raises the PWM zero point.
Normally on zero force the Motor will get als a zero PWM value. But on a force of as an example of 500 or 1000 you will get a pwm value of 3 or 4. As i wrote above all values under nealy 50 are not be felt. If the zero PWM point will raise to 50 (for example) the Motors will get a PWM value above 50 if the force is above 0. This will make shure that the force change and beginning will feel directly on the yoke.

On the image you can see the pwm curve will follow the force curve but will never above 150 PWM and never unter 50 PWM.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Forces/MIN_PWM_50_1.png)

# Pay attention
If the PWM_Min value is raised too high so that the axis will move than it could result in an wobble movement of the axis.

# How to start
1. set all values to the folowing
* Force_Max = 10000
* PWM_MAX = 100
* PWM_MIN=0

2. Raise PWM_Min slowly until the axis will move and reduce it a little bit back until the axis will not move anymore.

3. Lower first Force_Max while playing and than raise PWM_Max if you like but slowly and carefully!
