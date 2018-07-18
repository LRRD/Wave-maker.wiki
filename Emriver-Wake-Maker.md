The Emriver Wave-maker is an instrument for our river models.
It can me mounted shortways or longways in the em3 and em4.
It uses a paddle, stepper motor, stepper motor driver, two hall effect sensors, and our K500 PCB to do the work.
The operator adjusts settings using an optical encoder, and can see the settings updated on a 2x16 character display.

Current settings that can be adjusted are:
* Waves per minute
* Speed of paddle motion
* Range of paddle travel
* Range of acceleration/deceleration
* Rate of acceleration/decleration

The user switches between setting adjustments using a short click of the encoder (< .5 seconds).
The user starts/stop the paddle action with a medium click of the encoder (> .5 seconds & < 2.5 seconds).
(Not fully implemented) The user switches between default mode and tsunami mode with a long click of the encoder (> 2.5 seconds).

Upon being connected to the power supply, the user gets brief instructions, and the paddle runs a homing routine to make sure everything is working.
If the paddle cannot reach the home position, the display outputs error code 0.

The user can set all parameters mentioned above. The program that controls the wave action does math to calculate many different things. If the user sets two or more parameters to be incompatible, the display outputs error code 1. No waves will be made while error code 1 is active. This is common due to the wave speed being too slow for the current waves per minute setpoint. Change either parameter to a working range to fix this. Other parameter adjustments can also result in this error code. If settings to make a wave cannot be determined because too many parameters have been changed, power cycle the controller by unplugging and replugging the power cord.
