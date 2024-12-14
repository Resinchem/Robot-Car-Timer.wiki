This section lists some of the more common issues you might experience.  If you've read through the instructions in this wiki and the related hardware build [blog article](https://resinchemtech.blogspot.com/2024/11/robot-car-timer.html) and are still having issues, please feel free to post a comment or ask a question in the [Discussions](https://github.com/Resinchem/Robot-Car-Timer/discussions) area of this repo. 

_**Please reserve use of the Issues section of this repo for what you believe is a true bug or problem with the firmware!**_ 

Other types of questions or requests posted as an issue will likely be moved to the Discussions area.

### Initial Flashing Issues

This is often one of the most challenging steps for newcomers.  

**No new COM port appears**

If a COM port does not appear, you may not have the proper USB to UART/Seria drivers installed.  These generally come preinstalled for most Windows 10/11 and Mac OSes, but if not, you can generally resolve the issue just by installing the driver(s).  The driver needed may vary based on the ESP32’s onboard USB chip, but CP2102 and CH340 are the most common.  Check your board’s documentation.  Here are links to the various drivers if needed (current at time of publication - not tested or vetted): 
- CP2102 Drivers:  [Windows & Mac](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
- CH342, CH343 CH9102 Drivers:  [Windows](https://www.wch.cn/downloads/CH343SER_ZIP.html) or [Mac](https://www.wch.cn/downloads/CH34XSER_MAC_ZIP.html)
- CH340, CH341 Drivers: [Windows](https://www.wch.cn/downloads/CH341SER_ZIP.html) or [Mac](https://www.wch.cn/downloads/CH341SER_MAC_ZIP.html)

Follow your OS instructions for the process of installing the appropriate driver.  Once you have the proper driver installed for your machine and ESP32 board type, a new COM port should appear each time you plug the ESP32 into a USB port.

**Flash fails during 'Connecting...'  step**

To upload code to the ESP32, the board must be placed into flashing mode.  Most utilities will attempt to do this by sending a code to the board.  On some boards, this doesn't work.  So you need to manually put the board into flashing mode by pressing and holding down the 'BOOT' butotn on the ESP32 before the connection attempt begins and not releasing it until the connection is established.

![12a_ESP32BootButton](https://github.com/user-attachments/assets/9da6211f-66dd-4602-a05b-a3c9ec08d80a)

Depending on the board, you might need to hold this button down before applying power via the USB port and continue to hold it down until a connection is established from the flashing software.  In other cases, it is good enough to press and hold the button just prior to starting the flash.

### Onboarding and Initial Configuration Issues
These issues relate to the initial onboarding of the ESP32 after the firmware has first been flashed.

**Hotspot access point does not appear**

If after initially flashing the firmware, you do not see a _RaceTimer_AP_ hotspot for joining, check or try the following:
- Try restarting or power cycling the board.  Some flashing utilities may leave the board in flashing mode.  Power cycling should boot the board into regular operating mode.

- Assure you are near the ESP32.  The ESP32 does not have the power to broadcast a strong or far-reaching signal like your home router or wireless access points.  You should be within a few feet of the controller when onboarding.
- Is the blue LED on the ESP32 lit?  This indicates the board has successfully joined WiFi and therefore the hotspot will not broadcast. You can confirm this by using your router or other network software to see if you can find the board on your network.  Or if you know the IP address, you can try entering it into a browser of a device on the same WiFi network.  If the settings page is displayed, the board is on your WiFi.
- Did you flash the correct compiled .bin file?  Note that you _**cannot**_ flash the source code or .ino file directly to the ESP32.  The source code must be compiled and flashed using something like the Arduino IDE.  If using another utility, you must flash the .bin version of the firmware.
- If none of the above resolve the issue, you might try flashing the firmware again... or even trying a different flashing utility.  Some boards work better with different utilities or methods of flashing.  You can also try a different mobile device.

**ESP32 does not join WiFi after onboarding**

If you completed and submitted the onboarding page but do not see the blue LED on the ESP32 flash three times and remain on, then this is an indication that the board was unable to join your WiFi.

![12b_ESP32BlueLED](https://github.com/user-attachments/assets/e5ffeadc-0aae-4aaf-8a54-95a0b395b547)

- Check for the presence of the _RaceTimer_AP_ hotspot.  If this is broadcasting, it is a sure sign that joining WiFi failed.  Try joining the hotspot and repeating the onboarding process.  Make sure both your WiFi SSID and password are correct (these are case-sensitive) and try submitting the onboarding page again.

- Assure you do not have any firewall or other networking rules that would prevent the board from joining the network.
- Assure you have an adequate WiFi signal in the controller's location.  While the ESP32 has an integrated onboard antenna, it is only so good!  Placing the ESP32 into some sort of signal-blocking enclosure (e.g. metal) or near other strong sources of electrical inteference may prevent the board from connecting.  Try moving the controller to a different location.
- Currently the firmware cannot join corporate or enterprise WiFi networks (anything that requires more than a simply SSID and password).  You will need to find an alternate WiFi source or even create your own WiFi hotspot using a mobile device.  More info on using a mobile hotspot is covered under the onboarding section of this wiki.
- If the blue LED does not come on and you also do not see the hotspot being broadcast (or you notice the red LED occasionally flickering), this is a sign that the flash did not complete as expected.  Try reflashing and onboarding again.

### No Boot Sequence Shown on Startup
If the board has successfully joined WiFi (indicated by the blue LED on the ESP32) and you can access the web settings page, but you don't see the normal boot sequence on the timer and LED strips (if used) as described here in the wiki, try or check the following:

- Power cycle the device.  Occasionally when power is applied, an external component (e.g. sensor, timer, LEDs) may not initialize properly.  Complete removing and reapplying the power source will generally resolve the issue.
- Assure the timer toggle is not set to the center standby position.  When in standby, output to the timer and LEDs is disable and they will remain off (although the initial OTA verification may still be shown).
- Check the web settings to assure you haven't disabled, set a brightness level or selected colors that might result in an "off" state of the timer or LEDs.
- If none of the above resolve the situation, you may need to double-check your wiring and connections.  Using a different GPIO pin or connecting the wrong compoent to the wrong cable could be the cause.

### Timing and Sensor Issues
These are some common issues related to the timer and sensors.

**Timer immediately starts when system enters Ready mode**

This is almost certainly an issue with the start/finish line sensor positioning and alignment. Recall that these sensors are measuring distance and not motion.  And they will detect any solid object within their field-of-view and within the distances specified in settings.

- Check the sensor alignment steps as covered in the Hardware Setup and Sensor Placement section of this wiki.
- If necessary for troubleshooting, temporarily shorten the sensor distance to a small value (100 mm is the minimum) via the settings and see if the timer still starts immediately.  If not, slowly start increasing the distance until the problem reoccurs.  This should give some indication as to where it is detecting an object.  Often this is the track or surface immediately _under_ the sensor.  Recall that the field-of-view is a "cone" that also extends in the vertical direction.  If necessary, tilt the sensor up just a bit more.

**Timer immediately stops as soon as the time starts**

This is nearly identical to the timer starting immediately, but this time it is the finish line sensor that is detecting an object.  Repeat the same steps as above, but this time for the end sensor.  Review the steps in the Hardware Setup and Sensor Placement section.

**Timer randomly starts (or stops) on its own**

If the timer appears to randomly start when in ‘Ready’ mode or randomly stops when the timer is active (and you are sure no object entered the detection zone), it is possible that noise in the sensor readings are resulting in occasional false triggers.  Noise can be introduced by a number of factors, but can be exacerbated by long cable lengths, small gauge wire or other nearby electromagnetic sources.

To combat occasional noise from triggering the sensors, starting with v0.23 of the firmware, a new debounce setting was added for each sensor.  This is described under the wiki section Using the Web Settings, but if you are seeing random triggers, try the following:

- Increase the debounce setting by 1 for the sensor randomly triggering.  Wait a bit to see if the random triggers stop. 

You do not want to set the debounce any higher than necessary.  While each sensor reading only takes a few milliseconds, each debounce cycle requires that the sensor must return a triggering value for that many consectutive cycles.  Higher values may start to impact or introduce a very slight delay in the sensor trigger... and thereby impact the accuracy of the timer.  The default value is 2 and you should only increase this as high as necessary to eliminate false triggers.

If you are still getting false triggers even at the maximum debounce setting of 5, then you need to consider rewiring the sensors with shorter cable runs, larger gauge and/or shielded wire, etc.  If possible, move any other source of elecrical interference away from the sensors.

**Timer does not start/stop when object crosses the line**

- Check sensor alignment as described above and under the Hardware Setup and Sensor Placement section
- Be sure the timer is set to auto and not manual mode.  When in manual mode, the time will only start/stop when the Start/Stop button on the timer is pressed.
- If still not getting any response from the sensors, carefully check your wiring and the GPIO pins used.

**Timer "times-out" before desired**

The timer will switch to a 'timed-out' stage and stop timing under one of two conditions:

- The timer has reached the maximum time it can display.  This is 99 minutes, 59 seconds (99:59) when using whole second timing.  When using tenths timing, the maximum time is 9 minutes, 59.9 seconds (9:59.9). 
- The time specified for the maximum allocated race time in the settings has been exceeded.  For example, if a racer/vehicle/object is disqualified if they have not reached the finish line under the 5 minute max allocated race time, the timer will switch to time-out mode after 5 minutes has elapsed.
- The max allocated time in the settings is entered in seconds, not minutes!  If you enter "5" for the max allocated race time, then the race will time out after only 5 seconds have elapsed.  Check your settings if time is expiring before expected.

### Setting and Web Settings Page Issues

**I cannot access the Web Settings Page**

If the ESP32 is successfully connected to WiFi, indicated by the solidly lit blue LED on the ESP32 or by observing the completion of the normal boot sequence, but you are not able to access the web settings page, try or check the following:

- Assure the device you are using and the controller are on the same wireless network.

- Assure you have the proper IP address for the controller.  Use your router or other network tools to verify.  If your router recognizes wireless host names, then you should see a device with the same device name you assigned during onboarding.
- Do not use https:// with the IP address or add any trailing text to the URL.  Just use the IP address.  If the controller's IP address is 192.168.1.217, then just enter this into the browser address bar:  
<center>

ht<span>tp://192.168.1.217
</center>

- You may need to show a bit of patience as it may take a few seconds for the web page to be returned.  While the ESP32 is a pretty amazing device, it it really isn't a powerhouse in terms of processing power.  Running a web server on top of the rest of the processing can result in occasional slow responses to web requests.  You can increase the web responsiveness by assuring the timer is stopped whenever you access the web settings.

**Settings not saved or are lost each time the controller restarts**

By default, when you make and apply settings changes on the web settings page, these changes are _temporary_.  This allows you to make numerous changes when setting up and testing the system without needing to reboot each time.  However, the settings will only remain in effect until the controller is restarted or rebooted.  To permanently save your settings across restarts, check the box to 'Save settings as new boot defaults'. 

![12c_SaveSettings](https://github.com/user-attachments/assets/b00c3ccd-5479-444c-931e-f4b16ff1ceb0)

As stated in the screen shot, the controller will save your current settings to the config file, reboot the controller and load your new settings.

It is also possible that new settings or features in a firmware update requires a rewriting/overwriting of the configuration file.  In this case, your settings may be lost or the controller may need to be onboarded again.  But this will always be noted in the release notes for that version, and the release notes will contain additional instructions for the settings/configuration file.

### I want to change the WiFi or Device Name

The WiFi settings and device name that you specify during onboarding are the only two settings that cannot be changed or updated via the web settings page.  To change the WiFi or the device name, you **must** do a full reset and onboard the controller again.

![12d_ResetAll](https://github.com/user-attachments/assets/83527282-a301-4d10-b090-f848cb60b1e9)

You can reset the board using the 'RESET ALL' button found under the controller commands on the web settings page.  This will erase the current configuration file and reboot the board.  Since the configuration file (and the WiFi info) is now missing, the board will begin broadcasting the RaceTimer_AP hotspot and wait for onboarding.  Complete the steps under the Onboarding and First Time Setup section again, specifying new WiFi info and/or a new device name.

**Important note**: The reset occurs as soon as you click the button with no confirmation.  _All_ settings will be lost including items like sensor distances, LED colors, etc.  You may wish to note any current settings and restore them again after onboarding.

### Other general problems or questions

If you have a problem that isn't covered or resolved by the information in this wiki, the YouTube video or related blog article, there are a couple of additional steps to try.

**Use serial debugging**

The firmware contains numerous serial output statements that will send information about various stages of operation to a serial console.

![12e_SerialOutputCode](https://github.com/user-attachments/assets/a55bcbc7-f9d1-4a6e-8696-4528493a9e35)

Using the serial debug is a bit of a more advanced operation that requires a small modification to the source code and use of the Arudino IDE or other serial monitor to see the output.  See the Modifying the Source code topic if you've never used the Arduino IDE for a link to a video that covers the general setup.  But here are the specific steps needed for this project:

- Disconnect any external power source from the controller.  Also temporarily disconnect any LED strips, if any.  This is because we need to connect the controller to a computer via USB.  _**Never connect a controller to external power and USB at the same time!**_ Doing so may damage or destroy the ESP32.  The LEDs are disconnected because they can draw too much power for the USB port/5V pin.

- After disconnecting external power and any LED strips, connect the controller to a USB port on the computer.
- Download and load the source code (racecar_timer.ino) and open in the Arduino IDE.  You need to make one minor source code change near the top of the code:
<center>

![12f_SerialOutputOption](https://github.com/user-attachments/assets/258ef969-7259-46cf-971d-0522a0b9e591)
</center>

- By default, serial monitoring is disabled as it would just add unneeded overhead processing when the system is being used wirelessly.  To enable serial debugging set the value to 1.  Save and upload the changes to the controller.
- As soon as the firmware upload completes, open and watch the serial monitor.  If you miss the initial boot output, just reboot or power cycle the board.  Watch the serial output for messages:
<center>

![12g_SerialMonitorOutput](https://github.com/user-attachments/assets/1ecdcfab-d10e-4fd0-834d-17b482f77b9e)
</center>
The serial output can be handy in determing where the controller or firmware stopped or returned an error based on both the message and the location of the serial statement in the source code.  This can help assist in at least locating the portion or procedure in the firmware causing an issue or failing.
<br><br>

- While techinically not required, it is recommended that you set the SERIAL_DEBUG back to 0 and upload the firmware before restoring the controller back to WiFi operation.

**Post a question or comment**

If all else fails, try posting a question or comment in the [Discussions](https://github.com/Resinchem/Robot-Car-Timer/discussions) area or under the comment section of the [YouTube video](https://youtu.be/EBmh5WEJYhU) or [blog article](https://resinchemtech.blogspot.com/2024/11/robot-car-timer.html).  You are much more likely to receive helpful assistance if you can include as much of the following information as possible:

- Hardware used, especially if you used different hardware than specfied in the written blog article.
- Any steps you've tried and the results, output or actions observed.
- Try to be as specific as possible in the question you are asking or the problem you are seeing.
<center>

![12h_ItDoesntWork](https://github.com/user-attachments/assets/648be454-f0f9-4fc8-8805-e8e55f54a40f)
</center>

Simply saying "Help" or "It doesn't work" will likely not receive any responses.  Also do not post questions in the Issues.  Use the [Discussions](https://github.com/Resinchem/Robot-Car-Timer/discussions) area instead.