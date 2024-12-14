## Robot Car Timing System Wiki
This project was designed and built in cooperation with a computer science teacher at local intermediate school.  The primary goal was to provide an automatic timing system with visible external clock and LED stage lighting for student-built robot car races.
<center>

![MainPage_wiki_small](https://github.com/user-attachments/assets/556c397d-2161-448a-8ab3-109637127990)

</center>

While portions of this project are unique to the robot car races, it can easily be adapted to many other types of projects.

The project uses an ESP32, two VL53L0x ToF sensors and a MAX7219 Dot-Matrix display for the primary components.  LED lighting (optional) uses low cost WS2812b RGBIC LED strips.  Colors can be changed for various race stages (ready, active, completed, timed-out).

The firmware also includes a custom WIFI onboarding process, the ability to perform over-the-air updates and more.  A full web-accessible settings page allows for many different options.

This wiki focuses primarily on the firmware... installation, initialization, settings and options and general use of the system.  

It does _**not**_ include parts lists or any of the build details of the system.  You can find that information in the following locations:

YouTube Video (overview): [ESP32 Build: An Automated Timing System for Robot Racers](https://youtu.be/EBmh5WEJYhU)

Related Blog (full details): [A Robot Car Timing System](https://resinchemtech.blogspot.com/2024/11/robot-car-timer.html)

This Wiki, which along with any version release notes, will always contain the latest information.
