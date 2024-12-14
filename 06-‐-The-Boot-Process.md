As covered in the Onboarding section, the system will use the blue LED on the ESP32 to indicate a successful WiFi connection was made. But once installed, it may be difficult to observe the LED indicators on the ESP32, so if you have installed LED strip(s) and configured them for use in the initial onboarding (or updated from the settings page), then the LED strip(s) will also used to show certain steps in the boot up process.  The normal sequence that should be seen for a routine boot up (after onboarding) should be as follows:

- _Power Supplied_: Red LED on ESP32 should illuminate

- _LED Light Test_: If installed, LED strips will briefly cycle through red, green and blue to test the number of LEDs, brightness and milliamp settings.

- _IP Address_: Starting with version 0.25, the timer display will briefly show the assigned IP address, one segment at a time.
<center>

![04_c2 TimerIP](https://github.com/user-attachments/assets/c68a61ce-6e5d-4f22-9d28-e0ae2b12071a)

Example IP address: 192.168.1.229
</center>

- _OTA Updates Enabled_: The LED strips will briefly turn alternating red and green and the timer display will show “Upload”.  This is not an indication that an upload is occurring or that the system is ready to accept an upload.  It is only used to show that OTA updates are enabled.
<center>

![06a_Timer_Upload_wLEDs_2](https://github.com/user-attachments/assets/7701d5b7-d262-4a9b-9e33-cce0f824ef99)
</center>

- _Connect to WiFi_: The LEDs and display will briefly turn off as an attempt to connect to WiFi is made.

- _System Ready_: When WiFi is joined, the blue LED on the ESP32 will blink three times then remain on.  The timer display will show “Ready” and the LED strips will be set to the ‘Ready’ color (yellow by default, unless changed in the web settings).
<center>

![06b_Mode_Ready](https://github.com/user-attachments/assets/9810f9dd-9c36-468e-bbfb-739633e6547e)
</center>

You can use these indicators to determine if, and where, any boot problems may be occurring.  Once you see the ‘Ready’ indication on the timer, the system is “live” and ready to start timing.

_Note: If the LEDs immediately switch to active race colors and the timer starts, it is likely that something is being detected by the start line sensor.  Move any objects outside the field-of-view and maximum specified distance for the start line sensor or change the maximum distance value via the settings page._
