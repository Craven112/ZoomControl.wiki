This is for the standalone version. For the full version go [here](https://github.com/Craven112/ZoomControl/wiki/Full-Version).

***

# Contents
[Overview](https://github.com/Craven112/ZoomControl/wiki/Standalone-Version#overview)  
[Disclaimer](https://github.com/Craven112/ZoomControl/wiki/Standalone-Version#disclaimer)  
[Requirements](https://github.com/Craven112/ZoomControl/wiki/Standalone-Version#requirements)  
[Setting it all up](https://github.com/Craven112/ZoomControl/wiki/Standalone-Version#setting-it-all-up)  
[Arduino connections](https://github.com/Craven112/ZoomControl/wiki/Standalone-Version#arduino-connections)  

***

# Overview
The standalone version of the controller can be used to navigate through the patches of your Zoom. It has footswitches for the next and previous patch, the next and previous bank, and for the tuner.
[This](http://youtu.be/Rjt3g90Kfm8) video demonstrates the standalone mode of the full version of the controller. The standalone controller behaves exactly like that.

***

# Disclaimer
**I cannot be held responsible for any damages. This includes electrocution, lost fingers, lost gigs due to malfunction, etc. Everything is still in beta, so expect bugs and other problems. Use at your own risk!**

***

# Requirements
If you don't need the tuner, you can leave out the tuner switch and the mono jack.

**Minimum requirements**  
* Zoom B3/G3
* Arduino Uno
* Arduino USB Host Shield
* Momentary footswitches (4x)
* Resistors: 1x 10k for every switch

**Optional**  
* Momentary footswitches (1x)
* LEDs (2x)
* 6.3mm Mono Jack
* Enclosure
* Resistors: 2x220 ohm for every LED

**Arduino libraries**  
* [USBH_MIDI](https://github.com/YuuichiAkagawa/USBH_MIDI)  
* [USB-Host_Shield_2.0](https://github.com/felis/USB_Host_Shield_2.0)

***

# Setting it all up
1. Download and install the [Arduino](https://www.arduino.cc/en/Main/Software) software and the required libraries ([here](https://github.com/YuuichiAkagawa/USBH_MIDI) and [here](https://github.com/felis/USB_Host_Shield_2.0)) ([guide to installing libraries](https://www.arduino.cc/en/guide/libraries))
1. Download the Arduino code [here](https://github.com/Craven112/ZoomControl).
2. Upload the Arduino code to the Arduino ([guide](https://www.arduino.cc/en/Main/Howto))
4. Connect everything to the Arduino
7. Connect the Zoom to the USB host shield
8. Done!  

***

# Arduino connections
Here's a schematic of the footcontroller:
![](http://img.photobucket.com/albums/v329/craven112/ZoomControlStandalone_schem.jpg)

### Footswitches
Each footswitch is connected to vcc at one leg, and to ground through a 10k resistor and to the arduino at the other leg, just like at the [blink tutorial](https://www.arduino.cc/en/Tutorial/Button). They are connected to the following Arduino (analog) pins:
* PrevPatch = A0
* NextPatch = A1
* PrevBank = A2
* NextBank = A3
* Tuner/Mute = A5

### LEDs
The leds are connected to an Arduino pin and ground, with a 220 ohm resistor in series. 
They are connected to the following Arduino pins:
* LED Power = 5
* LED Tuner = 7

### Control
The footcontroller can simulate a footswitch push through a mono 6.3mm cable. 
* Sleeve = Not connected (ground is already supplied through the USB cable)
* Ring = Pin 9
* Tip = Pin 8

To go into the tuner:
* Tip = Low
* Ring = Low  


