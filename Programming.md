## Install Arduino Studion IDE
Download [here](https://www.arduino.cc/en/software/)

## Libraries
Start the Arduino Studio IDE and open the Library Manager.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_01.png)

Search for "encoder" and install the Encoder Library by Paul Stoffregen.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_02.png)

Search for "roxmux" and install the RoxMux Library by Nero Rox
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_03.png)

## Source Code
Download the latest release source code from this GitHub Repo foun din the Release section.
Extract the Zip file.

The Arduino_FFB_Yoke.ino is the main project file must be in a directory with the same name (without .ino). This is very important, otherwise the compiling will not work! All other files in this directory and src directory are also needed.

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_04.png)

Open this file with Arduino Studio IDE and choose the Arduino Mirco Board (doesn't matter if you using micro pro or not)
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_05.png)

Change to the defines.h file and adjust for Arduino Pro Micro or Arduino Micro (without Pro).
use

**`//#define ARDUINO_PRO_MICRO 1`**

for Arduino Micro and

**`#define ARDUINO_PRO_MICRO 1`**

for Arduino Pro Micro

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_06.png)

Click to Verify to test if everything is all right.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_07.png)

Connect the Arduino Micro/Pro to the Computer and choose the right Com Port.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_08.png)

Upload the code to the Arduino.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_09.png)

## Multiple Devices
If you want to use multiple devices than you can change the Joystick ID in the Joystick.h file.

**`define JOYSTICK_DEFAULT_REPORT_ID 0x04`**

## Different Name
If you want to change the name of the device in the Gamecontroller list open de boards.txt file with an Texteditor (like Notepad++)

**C:\Users\<your username>\AppData\Local\Arduino15\packages\arduino\hardware\avr\1.8.5\boards.txt**
find:
micro.build.vid=0x2341

micro.build.pid=0x8037

micro.build.usb_product="Arduino Micro"

and change it to (use at your own risk), you can comment out the old value by using a Rhombus symbol

micro.build.vid=0x9998

micro.build.pid=0x9998

micro.build.usb_product="Arduino FFB Yoke"

![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/Programming/Programming_10.png)