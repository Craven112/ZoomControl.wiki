This is for the full version. For the standalone version go [here](https://github.com/Craven112/ZoomControl/wiki/Standalone-Version).

***

# Contents
[Overview](https://github.com/Craven112/ZoomControl/wiki/Full-Version#overview)  
[Disclaimer](https://github.com/Craven112/ZoomControl/wiki/Full-Version#disclaimer)  
[Requirements](https://github.com/Craven112/ZoomControl/wiki/Full-Version#requirements)  
[Setting it all up](https://github.com/Craven112/ZoomControl/wiki/Full-Version#setting-it-all-up)  
[Arduino connections](https://github.com/Craven112/ZoomControl/wiki/Full-Version#arduino-connections)  
[Standalone mode](https://github.com/Craven112/ZoomControl/wiki/Full-Version#standalone-mode)  
[Failsafe](https://github.com/Craven112/ZoomControl/wiki/Full-Version#failsafe)  
[Android app](https://github.com/Craven112/ZoomControl/wiki/Full-Version#android-app) 
 
***  

# Overview
Watch [this](https://www.youtube.com/watch?v=CtFdKwCr1fM) video for an overview.  
  
At the center of it all is an Arduino with a USB host shield. The Zoom is connected to the USB host shield, and is sent program changes (A0-J9). Using a HC-05 bluetooth module the Arduino communicates with my Android tablet.  
 
![](http://img.photobucket.com/albums/v329/craven112/20150626_021836.jpg)
   
The main screen of the app shows a list of songs, for ever song three patches can be saved (patch A, B and C), allowing quick switching of patches within songs. By pressing the name of a song you select it, the Zoom will go to patch A of the selected song. You can change between patch A, B and C with the buttons in the app, or with the (optional) footswitches.
  
Overview of the main screen of the app:  
Top middle: Song number and name of current song  
Top right: buttons to switch between patch A, B and C. In the picture patch B is selected, as indicated by the red lettering.  
Left: list of songs, you can scroll down.  
  
To the right of the list: textbox that can be filled with any text you like, lyrics, chords, whatever. The shown text changes with the songs.  
Bottom left: Up/down buttons, moves the selected song up or down.  
Bottom middle: volume slider (not functioning atm).  
Lower right: Tuner button, goes to tuner. Settings button, goes to settings menu (currently only setting is to clear all data). Edit song button, goes to the song edit menu (see pic).  
 
**The main screen** 
![Main screen](http://img.photobucket.com/albums/v329/craven112/20150626_022018.jpg)
  
**The edit song screen**  
![](http://img.photobucket.com/albums/v329/craven112/20150626_022029.jpg)
  
I made a pedalboard with 6 footswitches, from left to right: patchA, patchB, patchC, prev song, next song, and tuner. You don’t need the pedal board, since the Zoom can be fully controlled with the Android device, but for changing patches in the middle of the song it is much more convenient to use footswitches.  
  
**Features**  
* up to 100 songs, with 3 patches and a text box each
* songs order can be changed
* move/copy/insert functions
* area for notes/chords/lyrics
* clear all (deletes all song settings)
* Zoom is powered through USB
* 1 footswitch for each patch (A,B and C) with indicator led
* prev/next song switches
* tuner switch with indicator light
* power/BT connection indicator light (red = no connection, green = connection)
* power in & out (5v out for charging the Android device)
* control out (goes into the control in on the Zoom, allows tuner mode and in the future volume control)
* Standalone mode
* Failsafe
  
**Work in progress/future features**  
* volume control using on-screen slider. Can also be used for other things, it's basically a simulated expression pedal (will need to use a DAC, since PWM isn’t read correctly by the Zoom)
* backup/import set

There are still some bugs that I need to work out, and some features to add, but I do believe I’ve made a quite powerful addition to my Zoom B3. Let me know what you think. And if you have questions or suggestions for features, please let me know.  

***

# Disclaimer
**I cannot be held responsible for any damages. This includes electrocution, lost fingers, lost gigs due to malfunction, etc. Everything is still in beta, so expect bugs and other problems. Use at your own risk!**

***

# Requirements
You can get away with only using the Android app, without any footswitches. But I don't recommend it. You could also choose to use less switches, for instance only 2 patch switches, or you could leave the prev/next song switches out. It's all up to you.  
  
**Minimum requirements**  
* Zoom B3/G3
* Arduino Uno
* Arduino USB Host Shield
* HC-05 Bluetooth Module
* Resistors: 1x10k, 1x22k

**Optional**  
* Momentary footswitches (6x)
* LEDs (4x mono color, 1x duo color)
* 6.3mm Stereo Jack
* Enclosure
* Resistors: 1x220 ohm for every LED, 10k for every switch

**Arduino libraries**  
[USBH_MIDI](https://github.com/YuuichiAkagawa/USBH_MIDI)  
[USB-Host_Shield_2.0](https://github.com/felis/USB_Host_Shield_2.0)

***

# Setting it all up
1. Download and install the [Arduino](https://www.arduino.cc/en/Main/Software) software and the required libraries ([here](https://github.com/YuuichiAkagawa/USBH_MIDI) and [here](https://github.com/felis/USB_Host_Shield_2.0)) ([guide to installing libraries](https://www.arduino.cc/en/guide/libraries))
1. Download the Arduino code and Android app [here](https://github.com/Craven112/ZoomControl).
2. Upload the Arduino code to the Arduino ([guide](https://www.arduino.cc/en/Main/Howto))
3. Set the HC-05 baud rate to 115200 ([guide](http://www.instructables.com/id/AT-command-mode-of-HC-05-Bluetooth-module/?ALLSTEPS)) You can also change the name and password if you like.
4. Connect everything to the Arduino
5. Pair the HC-05 to your Android device (default password is probably 0000)
6. Install the Android app & run it
7. Connect the Zoom to the USB host shield
8. Done!  

***

# Arduino connections
Here's a schematic of the footcontroller:
![](http://img.photobucket.com/albums/v329/craven112/ZoomControl.jpg)

### Footswitches
Each footswitch is connected to vcc at one leg, and to ground through a 10k resistor and to the arduino at the other leg, just like at the [blink tutorial](https://www.arduino.cc/en/Tutorial/Button). They are connected to the following Arduino (analog) pins:
* PatchA = A0
* PatchB = A1
* PatchC = A2
* Previous song = A3
* Next song = A4
* Tuner/Mute = A5

### LEDs
The leds are connected to an Arduino pin and ground, with a 220 ohm resistor in series. The duo led has a single cathode (-) leg, so the resistors are placed at the anode (+) side. The duo led is the power/BT on indicator
They are connected to the following arduino pins:
* LED A = 2
* LED B = 3
* LED C = 4
* LED Power Red = 5
* LED Power Green = 6
* LED Tuner = 7

### HC-05
The HC-05 has 6 pins, of which 4 will be used. Note the voltage divider on the RX pin, this is necessary to reduce the voltage from 5V to 3.3V. This voltage divider can be made from 2 resistors of which one is around twice as big as the other. I used 22K and 10K. You connect both resistors in series, connect the 10K resistor to the Arduino pin, the 22K resistor to ground, and the HC-05 RX pin in the middle of the two resistors (where they are connected). The HC-05 is connected as follows:
* State = Not connected
* RX = To TX (pin 1) on the Arduino, through the voltage divider
* TX = To RX (pin 0) on the Arduino
* GND = To ground
* VCC = To VCC (5V)
* EN = Not connected

**Note: Some pins might be labeled differently on your model**

### Control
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

***

# Standalone mode
[This](http://youtu.be/Rjt3g90Kfm8) video demonstrates the standalone mode.  
The full version has the option to use it as a standalone controller. To go into standalone mode you must power the controller down, and while holding the tuner button, power it back up. Keep holding the tuner button until the power led turns orange. Functions:
* PatchA button: Previous patch
* PatchB button: Next patch
* PatchC button: Previous bank
* PrevSong button: Next Bank
* NextSong button: Not in use
* Tuner button: Tuner/mute  

***

# Failsafe
[This](http://youtu.be/LWHE9HtwXv4) video demonstrates the failsafe function.  
In case the bluetooth connection is lost, the controller has a failsafe function. The power led will turn red to indicate that the bluetooth connection is lost. The three patches will stay just like they were before the connection was lost. If either the previous or next song button is pressed the failsafe is activated. It will load three chosen patches into patch A, B and C. It is advised to use the three most important patches for this, the ones that are most essential to you. The failsafe patches can be set up in the Arduino code, under 'failsafeA', 'failsafeB', and 'failsafeC'. The default settings are patches A0, A1 and A2 respectively.  

***

# Android app
**Note: The app was made for a Samsung Galaxy Tab 2 10.1", it might not display properly on your device.**  
  
**Note: Starting up the app for the first time might take some time, please be patient.**

This section will be added later