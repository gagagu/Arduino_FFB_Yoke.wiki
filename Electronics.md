# This documentation is outdated and will be updated in the nex couple of days!

The mail part is the Arduino Leonardo (not tested with other Arduinos) connected to three BT7960 Motor Drivers for the three 775 DC Motors.
Two Motors are for the Yoke and one Motor for the Rudder Pedals (not implemented yet). 
For DC Power I'm using a Micro ATX PC Power Unit.

The End Switches (optional) are using for safety reasons to signal tat the end positon is arrived and the motors should not drive in this direction anymore to prevent damage.

The Potentiometers are to measure the positions and the Switches are for customs uses e.g. Hat Switch on Yoke.

The HC4067 Multiplexer extend the input capacity of the Arduino Leonardo because of the less inputs.

Schematics:
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Electronic/Schematics.jpg)

Housing in Development:
![Housing in Development](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Electronic/Housing.jpg)