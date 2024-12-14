
To understand how the system operates, it is important to understand the various race stages that the system uses.  The stage will be reflected on the timer display and on the LED strips, if installed.  For the examples shown here, the default standard LED colors are shown, but these colors can be changed in the settings.

### Ready Stage

![08a_StageReady](https://github.com/user-attachments/assets/165f13c2-7db2-455f-bced-407316aa1f36)

The Ready stage is the default state entered whenever the system starts and the boot sequence completes. In this stage, the system is ready to begin timing.  When in auto-timing mode, the time will start and enter the active stage whenever the start line sensor is trippped.  When in manual mode, the time will start upon a press of the start/stop button on the timer.

### Active Race Stage

![08b_StageActive](https://github.com/user-attachments/assets/d24741c0-fe66-4b90-b6b4-1301c0df39f5)

The system is considered in the 'Active' stage whenever the timer is running and counting the time, regardless of the timing mode and how the time was started.  The active race stage is the only one that permits two colors for the LEDs that will alternate every 5 LED pixels.

### Completed Race Stage

![08c_StageComplete](https://github.com/user-attachments/assets/d4a190e8-50cb-44bb-8646-a6b492d23559)

When time is stopped (either by the finish line sensor or the start/stop button on the timer), the time will stop on the display, showing the final race time.  The LEDs, if used, will also change to the completed race color.  When in the completed race stage, both sensors and the timer start/stop button are inactive.  In effect, the system is "frozen" until the timer reset button in pressed, putting the system back into the Ready stage.

### Timed-Out Stage

![08d_StageTimeout](https://github.com/user-attachments/assets/bfddd278-f653-4ae8-844d-17c16a952470)

If an active race exceeds the maximum allocated race time or the maximum time that can be shown on the display (see Using the Web Settings), the display will switch to 'Timeout' and the LEDs will show the time-out color.  Similar to the completed stage, the system is "frozen" at this point and will remain timed-out until the reset button on the timer is pressed to put the system back to the 'Ready' stage.

See the Wiki section on Timing Modes and Controls for more info on using the timer controls for changing modes and stages.