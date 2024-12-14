To access the web settings, simply enter the controller’s IP address in a browser on the same network, the main settings page should be displayed.  See the onboading section of the wiki if you do not know the IP address of the controller.

_**Note**_: The controller can be slow to respond when it is running in active race mode as the code has to wait for the current actions to complete before responding to other requests.  It is recommended that you stop any active timer functions when working with the settings page or performing other operations like firmware updates.  Ideally, the system should be in ‘Race Complete’ or ‘Timeout’ modes.  While the ESP32 can do a lot, it is a bit limited in terms of processing power, so it still may take a few seconds for the settings page to be displayed

![07a_Settings Page](https://github.com/user-attachments/assets/30da6db7-bfbc-4096-8d9a-df535d8c65e3)

_Note that regardless of the current mode of the system, making any changes to the settings will automatically put the system back into ‘Ready’ mode.  If an active race is occuring, it will be stopped and canceled._

In addition, all changes made via the settings page are “temporary” by default and will be retained until the next time the controller is restarted/rebooted, at which point the ‘boot defaults’ will be loaded from the saved configuration file.  Info on making the changes permanent as new defaults will be covered below. Temporary changes can be convenient while fine tuning the system and making a lot of adjustments. Then when everything is how you want it, you can write those settings to the permanent/boot configuration file.  Making your changes permanent and saving as the new boot defaults is covered below.

Each section of the Web Settings page will be described in detail.

### General Information

![07b_SettingsTop](https://github.com/user-attachments/assets/de3664cc-ff71-41ec-afcd-9ad8ef018d38)

The top section provides general information, including the current firmware version and the device name you assigned when onboarding.  This can be convenient when more than one controller is present.  Each controller has its own settings based on IP address, so the device name allows you to be sure which controller you are accessing.  The general info also contains the controller MAC and IP addresses. 

Do note that the device name and the WiFi network information cannot be changed via the web settings after the controller has been initially onboarded.  You must do a full reset of the controller and onboard it again to change either the device name or WiFi settings.  Info on resetting the controller is covered below.

### Sensor Settings

![07c_SettingsSensor](https://github.com/user-attachments/assets/4539fc4b-d931-436a-8d13-cd2344edc516)

The use of the sensor distances is described under the hardware and sensor placement topic of the wiki.  In short, you want to set distances here (in mm) from the sensor to the opposite side of the track or racing course.  The valid range for both sensors is 100-1000 mm.  This is just inside the published range of the VL53L0x sensors.

**False Triggers and Debounce Settings**

Long cable lengths, using small gauge wire or just general environmental factors can introduce noise into the sensor readings.  This noise could result in a very brief distance reading that is less than the sensor’s distance setting.  When this occurs, the timer may appear to randomly start or stop without any object moving within the detection range of the sensor.

For this reason, a small debounce factor has been introduced starting with version 0.23 of the firmware.  This debounce setting specifies how many consecutive readings in row must be less than the specified distance before the system will trigger.  Note that each cycle/reading only takes a few milliseconds, so small debounce values will not impact the overall timing.  Larger values, however, could add up to a true delay in the timing.  For this reason, a maximum value of 5 cycles is enforced.

In most cases you should not need to change these values. However, if you are still receiving false triggers on either the start line or end line (and have assured no objects are within the distance and field-of-view of the sensor), you can try increasing this value by one until the false triggers are resolved.  

See the troubleshooting topic for more details on sensor issues and potential solutions.

### Timer Settings

![07d_SettingsTimer](https://github.com/user-attachments/assets/8806eef9-cf1e-4441-acfe-6c800e3df2b3)

Obviously, these settings related to the timer display.

**Timer Brightness**: 
<br>
Specify a value from 0 - 10 to set the brightness level of timer’s LEDs.  Zero is the lowest level, but the display will still be on at this level.  There is no “off” setting for the timer display.  If not using LEDs and opting to power the system via the ESP32 USB port (not the recommended method), it is strongly advised to use a low setting here... preferably under 5... to limit the current draw through the ESP32's 5V pin.

**Flip Timer Display**: 
<br>
Checking this box will flip or invert the display.  This can be used if you want to mount the display with the buttons/toggle on the bottom instead of the top.
<center>

![07e_TimerFlip](https://github.com/user-attachments/assets/f5bdfec8-e813-4a19-b4dc-f3e5c4978f98)
</center>

**Use Tenths Timing**:
<br>
The timing and timer display can operate in full second mode or in tenths of a second mode.
<center>

![07f_TimerTenths](https://github.com/user-attachments/assets/0618f283-ce15-49e6-b239-73d8bd977b2a)
</center>
Both of the above photos show 1 minute and 2 seconds, but the tenths of a second mode also includes the 0.1.  Note that when showing tenths, the maximum time that can be displayed is 9:59.9 (9 minutes, 59.9 seconds), but when in full second mode, the timer can display up to 99:59 (99 minutes, 59 seconds).  This has a direct impact on the maximum allocated race time, which is covered next.
<br><br>

**Max Allocated Race Time**:
<br>
You can specify a maximum race time and if exceeded, the timer will stop and show “Timeout”.  If LED strips are used, they will also change to the specified timeout color.
<center>

![07g_TimerTimeout](https://github.com/user-attachments/assets/77e9ca40-024b-44b9-a8f2-f48e85d28fe2)
</center>

The time is specified in seconds (e.g. 300 seconds = 5 minutes).  The maximum permissible value is dependent upon the timing mode (full or tenths of a second).  When showing full seconds only, you can have a maximum race time of up to 5,999 seconds (99 minutes, 59 seconds).  When showing tenths of a second, the maximum race time is 
limited to 599 seconds (9 minutes, 59 seconds).  Regardless of any timeout settings, the timer will always timeout and stop when the maximum displayed value is reached.  If you need a race time longer then 10 minutes, then you must use full second mode.

### LED Settings

![07h_SettingsLEDs](https://github.com/user-attachments/assets/8708c813-d3ae-4ea8-93ff-4916d54a4b3a)

These settings control the LED strip lighting, if installed.  Note that LED strip lighting is optional and can be turned off via these settings.

**Number of LED Pixels**:
<br>
You should specify the number of LEDs in your install.  If you are using two strips in parallel, you should specify the number of LEDs _**from one strip only**_!  The LED data signal is split and sent to both strips simultaneously, so from the controller standpoint, the number of LEDs are the count from one strip only.  If your two strips have different numbers of LEDs, you should enter in the number from the longer strip.

_If you are not using LED strips, or wish to disable them, enter zero (0) for the number of LEDs.  In effect, this means the firmware will skip any commands related to LEDs._ When a zero is entered for the LED count, all other LED settings are simply ignored and their settings are meaningless.

If using LEDs, then there is a minimum of 1 and a maximum of 500 LEDs (remember this is the number on just **ONE** strip if using two parallel strips

**Active LED Brightness**:
<br>
This is a value from 0 - 10 and controls how bright the LEDs are when turned on.  Using zero effectively turns the LEDs off.  The difference between using a zero for brightness and zero for the number of LEDs, is that when a zero is specified for the brightness, the controller will still send signals to the LEDs but they simply won’t light up.

Also note that the higher the brightness, the more current needed by the LEDs and therefore a bigger power supply could be needed.  In most situations except possibly outdoors or other bright light situations, an LED brightness of 5 or less should suffice.

**Maximum Milliamps**:
<br>
An initial milliamp setting, based on the size of power supply in use, is entered during the initial onboarding.  But if you upgrade or otherwise change the power supply, you should change this setting. See the onboarding section for additional information, but you should generally specify a value equal or less than around 80% of the peak amp rating on your power supply. 

For example, if using a 10A power supply, enter 8,000 for the max value (10,000 mA x 0.8 = 8,000 mA).  This is a safety setting and the system will attempt to limit the current draw of the LEDs to the value entered.

See the [related blog article](https://resinchemtech.blogspot.com/2024/11/robot-car-timer.html) for more information on selecting the proper size power supply for your build, but the size should be based on the _**total**_ number of LEDs and not just one strip.  Valid values are 2,000 - 15,000 mA.

**LED Colors**:
<br>
You can set the desired LED color for the four various stages of a race as follows.  The default values that are initially used are shown in parenthesis, but you can use the settings page to change any of them by selecting a different color from the available drop down list:

_Ready Stage (yellow)_: This when the system is armed and ready to begin timing the next race.  The timer will also show “Ready”.

_Active Race (blue and white)_: This is when an active race is occurring and the timer is running.  This is the only stage that allows you to specify two different colors for the LEDs, that will alternate every 5 pixels: 
<center>

![07i_ActiveRaceLEDs](https://github.com/user-attachments/assets/5e23d883-9b3d-4186-aa84-c52d88ce1951)
<br>
Example using blue and orange for active race
</center>
If you wish to only use a single color for the active race, then set both active race segments to the same color.
<br><br>

_Race Complete (green)_:  This is when a car successfully completes the race and the timer stops.  When this stage is reached, the system will “freeze” until reset with the timer button, at which point the system and LEDs will return to the Ready stage.

**Avaliable Colors**:

Currently, only solid colors as listed in the dropdown box are available. 

![07j_Colors](https://github.com/user-attachments/assets/e0f56e97-5382-4781-862b-b5609154966d)

It is simply not possible to run effects or patterns at this time as doing so is processor-intensive and could impact timing accuracy, especially when using tenths of a second timing.  Other solid colors can be added if desired by editing the source code.

Selecting Black (off) will turn off the LEDs.  This permits you to turn off the LEDs for a given stage but still use the LEDs for other stages.

### Updating Default Boot Settings

Making any changes to the settings will **immediately stop any active race if ongoing** and return the system to ready mode.  It is recommended that the timer be stopped (end of race, time expired or via the timer’s reset button) before making any changes to the settings.

There are two save modes for the settings… temporary and ‘permanent’... controlled by a checkbox just above the ‘Update’ button.

![07k_SaveDefaults](https://github.com/user-attachments/assets/7ab4c54f-9015-4da3-a4b6-fb696a0db45f)

All the settings for the system are saved in a config file, written to the flash storage of the ESP32.  Each time the controller starts up, this config file is read and the settings applied.  These settings are considered the “boot defaults”.  However, you can test and try out different settings (LED colors, sensor distances, etc.) without permanently writing these changes to the configuration file.

**Temporary Changes**
<br>
If you want to experiment or are in the process of setting up the system and may be making numerous changes (like sensor distances), you can apply the changes without saving them by clicking the ‘Update’ button _without checking the box_ to update the boot settings.  Changes will be applied immediately upon clicking the ‘Update’ button and the web page will show the currently applied settings:

![07L_SaveTempUpdate](https://github.com/user-attachments/assets/5e017f11-4d89-46e0-b923-7d9e51ff72a5)

The bottom of the page indicates that the settings are temporary and will be lost when the controller is restarted or rebooted.  Again, you can use this method of temporarily adjust or try out various settings until you are happy with the values.

**Permanent (boot default) Changes**

Once you have settings that you wish to save to the config file as the new boot defaults that will be loaded each time the controller is started, just check the box on the settings page to save the settings as new boot defaults.  The settings update page will be shown as above:

![07m_SaveBootUpdate](https://github.com/user-attachments/assets/bac41cf3-c575-44ad-ab47-802bd6f8ce89)

Again, this page shows the current settings, but the message at the bottom indicates that the new settings were written to the config file and the controller will reboot, loading these settings as the new defaults.  Once you see the indication that the boot has completed (see Boot Process), you can return to the settings page or simply begin using the system with your new settings.

### Controller Commands

In addition to modifying the settings, the web settings page also has a few controller commands that can be issued by just clicking the button.

![07n_Commands](https://github.com/user-attachments/assets/f32b3dbf-9b9a-41e1-8d43-2ddf1687d569)

**Restart**

Clicking the Restart button will simply reboot the controller, loading all the default settings from the configuration file.  If you have made any temporary settings changes, they will be lost when the boot defaults are reloaded.  _This command is excuted as soon as the button is clicked!_

**RESET ALL**

USE WITH CAUTION!  _Command is executed as soon as the button is clicked!_  Resetting the controller will erase the current configuration file, including WiFi information.  You will need to complete the initial onboarding again and the controller will start broadcasting the **RaceTimer_AP** after rebooting.

Use the Reset All feature if you need to change WiFi information or wish to change the device name, as a full reset is currently the only way to update these settings.

**Firmware Upgrade**

Use this function to install new firmware updates wirlessly over-the-air (OTA).  Information on applying firmware updates, and the various methods of doing so, are covered in a separate section of this wiki.

**Arduino OTA**

If you are modifying the source code using the Arduino IDE and wish to compile and upload your changes wirelessly using the Arduino OTA update method, you can click this button to put the timer system into OTA update mode for receiving the new code.  For best results, stop any active timers before launching the Arduino OTA update process.

![07o_UploadMode](https://github.com/user-attachments/assets/5726abb6-4280-49a6-8440-3c8793cce73b)

When in active OTA mode, "Upload" will be shown on the timer and the LEDs (if used) will show alternating red and green LEDs.  The system will remain in OTA mode for approximately 20 seconds.  If no code is received from the IDE in this time, the system will automatically exit OTA mode and return to the normal 'Ready' mode.  See 'Modifying the Source Code' section of the wiki for more details on using the Arduino IDE for updates.

### URL Commands

These are left over as a legacy before the full web settings page was developed, but they are still functional if you have a need for them.  Everything that can be done via URL commands can now be done via the settings page instead.

![07p_URL_Commands](https://github.com/user-attachments/assets/87a2f432-35fe-4939-82d3-2606d648f9d0)

The web page will show the actual IP address used for your controller.  These commands may come in handy if you want to execute the commands from a third-party system (for example Home Assistant) by issuing a URL command.

### Race Management Page

Beginning with version 0.25, a new "race management" page has been added to the interface.  This page is accessible via a new button on the main page.

![07q_RaceMgmt](https://github.com/user-attachments/assets/2cb22781-cd20-4edd-bbfb-eed56ab86c6c)

The new page, starting with release v0.25, allows the last completed time to be displayed and also allows some timer control without the need to use the physical butotns on the timer itself.

**Refresh Button**: Click this to refresh the page and load the latest completed race time.  It can also be click when the timer is actively running to show the elapsed time at the point the button click is processed.

**Reset Button**: This will reset the system back to 'Ready' mode for a new race.  This is equivalent to pushing the yellow button on the timer display.  A reset can occur at anytime, even during an active race so do not click inadvertantly.

**_Manual Timing_**
This is considered a 'beta' feature at this point, but you can use the manual timing mode to start/stop the timer.  This is equivalent to the green button on the timer, except it works regardless of whether the system is in auto or manual timing mode.  When the system is in auto mode, the start and end sensors will still continue to function and will start/stop the timer regardless of whether the web button was pressed or not.  When in manual mode, it operates just like the timer start/stop button.

_Important Note_: This is considered a beta feature because a small lag may be introduced when starting/stopping the timer via the web button due to the need for the web request to be recognized by the controller firmware.