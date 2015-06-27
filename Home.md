Welcome to the ZoomControl wiki!
This wiki will include all you need to know to make your own Zoom controller.

# Requirements
Minimum requirements:
* Zoom B3/G3
* Arduino Uno
* Arduino USB Host Shield
* HC-05 Bluetooth Module

Optional:
* Momentary footswitches (6x)
* LEDs (4x mono color, 1x duo color)
* 6.3mm Stereo Jack
* Enclosure

# Setting it all up
1. Upload the Arduino code
2. Set the HC-05 baud rate to 115200 ([guide](http://www.instructables.com/id/AT-command-mode-of-HC-05-Bluetooth-module/?ALLSTEPS))
3. Connect everything to the Arduino
4. Install the Android app & run it
5. Connect the Zoom to the USB host shield
6. Done!

# Arduino connections
Here's a schematic of the whole footcontroller:
![](http://img.photobucket.com/albums/v329/craven112/ZoomControl.jpg)


## Footswitches
Each footswitch is connected to vcc at one pole, and to ground through a 10k resistor and to the arduino at the other pole, just like at the [blink tutorial](https://www.arduino.cc/en/Tutorial/Button). They are connected to the following Arduino (analog) pins:
* PatchA = A0
* PatchB = A1
* PatchC = A2
* Previous song = A3
* Next song = A4
* Tuner/Mute = A5

## LEDs
The leds are connected to a pin and ground, with a 220 ohm resistor in series. The duo led has a single cathode (-) leg, so the resistors are placed at the anode (+) side. The duo led is the power/BT on indicator
They are connected to the following arduino pins:
* LED A = 2
* LED B = 3
* LED C = 4
* LED Power Red = 5
* LED Power Green = 6
* LED Tuner = 7

## HC-05
The HC-05 has 6 pins, of which 4 will be used. Note the voltage divider on the RX pin, this is necessary to reduce the voltage from 5V to 3.3V. This voltage divider can be made from 2 resistors of which one is around twice as big as the other. I used 22K and 10K. You connect both resistors in series, connect the 10K resistor to the Arduino pin, the 22K resistor to ground, and the HC-05 RX pin in the middle of the two resistors (where they are connected). The HC-05 is connected as follows:
* State = Not connected
* RX = To TX (pin 1) on the Arduino, through the voltage divider
* TX = To RX (pin 0) on the Arduino
* GND = To ground
* VCC = To VCC (5V)
* EN = Not connected

**Note: Some pins might be labeled differently on your model**

## Control
**Note: Expression pedal function is currently not fully working!**  
The footcontroller can simulate both a footswitch and an expression pedal through a single stereo cable. 
* Sleeve = Not connected (ground is already supplied through the USB cable)
* Ring = Pin 9
* Tip = Pin 8

How it works:  
Under normal operation (use as expression pedal):
* Tip = High
* Ring = Variable voltage

To go into the tuner:
* Tip = Low
* Ring = Low