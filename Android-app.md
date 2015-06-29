# Android app
**Note: The app was made for a Samsung Galaxy Tab 2 10.1", it might not display properly on your device.**  
  
**Note: Starting up the app for the first time might take some time, please be patient.**

***

# Contents
[Overview](https://github.com/Craven112/ZoomControl/wiki/Android-app#overview)  
[Start screen](https://github.com/Craven112/ZoomControl/wiki/Android-app#start-screen)  
[Main screen](https://github.com/Craven112/ZoomControl/wiki/Android-app#main-screen)  
[Edit song screen](https://github.com/Craven112/ZoomControl/wiki/Android-app#edit-song-screen)  
[Settings screen](https://github.com/Craven112/ZoomControl/wiki/Android-app#settings-screen)  

***

# Overview
The Android app can be used to control the full version of the controller. The idea is that you make a list of songs. You can assign 3 different patches (patch A, B and C) to each song.

***

# Start screen
![](http://img.photobucket.com/albums/v329/craven112/Screenshot_2015-06-29-23-48-04.png)
When you start the app you'll see the start screen with 3 buttons. Make sure bluetooth is on, and you've paired your Android device with the HC-05. You can then press the 'Connect to Bluetooth' button. You have to select the HC-05 from the list, and the text below the connect and disconnect buttons should change from orange to green. You can then press the 'next' button to go to the main screen.

***

# Main screen
![](http://img.photobucket.com/albums/v329/craven112/Screenshot_2015-06-29-23-59-42_1.png)
The main screen is where all the action happens. On the left you can find the list of songs. By pressing a song you select it, and the Zoom changes it's patch to Patch A as you've set it in the app. 

On the top you can see the name of the selected song and it's index number (so a 1 means it's the first song in the list). 

On the right of the song name you can find three buttons. By  pressing one of these buttons you go into the corresponding patch, as you've set it in the app. The currently selected patch is colored red.

The big space in the middle of the screen is where you can put any text that you like, such as chords or lyrics.

On the bottom left corner you can see two buttons to move the selected song up or down.

In the bottom right corner there are three buttons. The 'tuner' button turns on the tuner on the Zoom. It turns red when the tuner is activated. The 'settings' button takes you to the settings screen. The 'edit song' button takes you to the 'edit song' screen.

At the bottom center there is a slider. This is to set the volume of the currently selected patch. It is saved to a specific patch in a specific song. So you can set the volume for patch A0 differently for different songs, by changing the slider when those songs (and the patch) is selected.
**This is currently not working!**

Pressing the patch switches on the footcontroller changes the color of the buttons at the top right, indicating which patch is selected. When you press the tuner foorswitch the 'tuner' button will also turn red. Pressing the previous and next footswitches will select the next or previous song in the list. The patches and text follow.

***

# Edit song screen
![](http://img.photobucket.com/albums/v329/craven112/Screenshot_2015-06-30-00-12-18.png)
In this screen you make all the edits to the different songs. By pressing it on the main screen you go into the edit screen of the song that was selected. 

With the 'previous' and 'next' buttons at the top you can go to the previous and next song in the list.

You can change the name of the song by filling in the textbox.

You can change the three patches by changing the dropboxes.

You can edit the text that will be shown on the main screen by filling in the 'edit text' textbox.

**When making any of these changes don't forget to press the 'save song edits' button at the lower right!**

At the bottom center there are 3 boxes to insert, swap, copy or delete songs. You choose what to do with the first box, to what song you want to apply this in the middle box, and you apply it by long pressing 'apply'.

Insert: This moves the selected song to the selected position.  
Swap: This swaps the currently selected song and the song selected in the second box with each other.  
Copy: This copies the selected song to the selected position (this replaces the old song at that position).  
Delete: This deletes the song at the selected position. The currently selected song is default.  

***

# Settings screen
The settings screen currently only has the option to clear all data. This will delete all song names and any text you've saved, and it will set all patches to A0.