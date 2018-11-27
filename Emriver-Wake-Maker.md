The Emriver Wave-maker is an instrument for our river models.
It can be mounted shortways or longways in the em2, em3, and em4.
It uses a paddle, stepper motor, stepper motor driver, two hall effect sensors, and our K500 PCB to do the work.
The operator adjusts settings using an optical encoder, and can see the settings updated on a 2x16 character display.

Settings that can be adjusted are:
* Delay between waves (s)
* Wave speed (percent)
* Range of paddle travel (degrees)

The user switches between menu screens by rotating the encoder knob.
The user starts/stops the wave action by pressing the encoder button on the HOME screen.
The user toggles edit mode on the applicable screens by pressing the encoder button.
The user sends a tsunami wave by pressing the encoder button on the tsunami mode screen.

Upon being connected to the power supply the paddle runs a homing routine to make sure everything is working.
If the paddle cannot reach the home position, the display outputs error code 0.
If error code 0 is displayed the user should check for any physical obstructions that would prevent the paddle from moving.
If there are none, check for any damage to the hall effect sensors or the sensor wiring.
Power cycle the instrument to fix E0 after troubleshooting.

The home screen is indicated by the 'HOME' reference, and displays the status of 3 different measurements:
Top left corner: 0.0 WPM (Waves per minute, at current settings)
Top right corner: 0W (Total waves sent since last power cycle, max display 99999)
Bottom left corner: 0.0 DPS (Degrees per second, paddle speed)
Bottom right corner: / (Animated paddle character, indicates start/stop of wave action)
The data displays start at 0 when entering the HOME screen. It updates after the first wave is sent.

Delay between waves is measured in seconds. It is how long the paddle will remain in the drawn back position before sending the next wave.

Power of wave is a percent value. Ranges from 1 to 100%. 1 being the slowest possible wave. 100 being the fastest possible wave (excluding tsunami mode).
The power of the wave in tsunami mode is stronger than any possible setting in the standard operation mode.

Range of paddle travel is degrees of the full paddle range of motion. This is measured with respect to the rotating shaft that the paddle is connected to.

