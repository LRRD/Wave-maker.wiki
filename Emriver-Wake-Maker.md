The Emriver Wave-maker is an instrument for our river models.
It can be mounted shortways or longways in the em2, em3, and em4.
It uses a paddle, stepper motor, stepper motor driver, two hall effect sensors, and our K500 PCB to do the work.
The operator adjusts settings using an optical encoder, and can see the settings updated on a 2x16 character display.

Current settings that can be adjusted are:
* Delay between waves (s)
* Wave speed (microseconds)
* Range of paddle travel (degrees)

The user switches between setting adjustments using a short click of the encoder (< .5 seconds).
The user starts/stop the paddle action with a medium click of the encoder (> .5 seconds & < 2.5 seconds).
The user switches between default mode and tsunami mode with a long click of the encoder (> 2.5 seconds).
When in tsunami mode, the user sends a tsunami with a short click of the encoder (< .5 seconds).

Upon being connected to the power supply, the user gets brief instructions, and the paddle runs a homing routine to make sure everything is working.
If the paddle cannot reach the home position, the display outputs error code 0.
If error code 0 is displayed the user should check for any physical obstructions that would prevent the paddle from moving.
If there are none, check for any damage to the hall effect sensors or the sensor wiring.
Power cycle the instrument to fix E0 after troubleshooting.

Delay between waves is measured in seconds. It is how long the paddle will remain in the drawn back position before sending the next wave.

Power of wave is the number of microseconds of added delay per step. This means that higher power settings will result in a less powerful wave. Low power settings result in a more powerful wave.

Range of paddle travel is the number of steps to travel in each direction from the neutral sensor. Higher step range results in a longer travel.

Range of acceleration is measured as a % of travel for each step range. .35 will use 35% of the step range for acceleration/deceleration movements.

Rate of acceleration/deceleration is a constant for acceleration/deceleration math. Larger numbers make the acceleration/deceleration motions more prominent. This will result in choppiness at slower base wave speeds. Adjust this when adjusting wave power/speed to ensure smoothness.

