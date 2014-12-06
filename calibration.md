#calibration:

- there's a little calibration menu, which is entered by keeping the left encoder pushed down during start up. on the display, something like this should appear: 

`--> calibrate:`

`use encoder (R)`

`switch left pos.`

- if installed, the panel switch should be in the left position (unipolar). it'll work much the same if you opted for bipolar, just subtract 5.000v (in each step); when using a trim-able offset, this too needs to be factored in. in this case, it's best to trim the offset to read **1.000v** first (at the centre of the trimpot), and proceed as per the 'unipolar' instructions; you then have to subtract 2.000v (in each step). either way, push the right encoder to continue:

`trim center value:`

`- > 5.000V`

`use trimpots!`

- in this first step, we use the four **trimpots** to adjust the four outputs, to get the gain approx. right. (the fifth is for the ADC, we'll do that later; the sixth, if present, is the offset; this should be set very close to 1.000V now). (the DAC code may also be adjusted in this step, but normally this should not be necessary). adjust until your (hopefully good) multimeter sees ~ 5.000V at each output. push the encoder when done.

- the next few steps are all identical; here's the first:

`trim to 1 volts`

`--> 1.000V / 6553`

`use encoder!`

- use your multimeter to adjust output A to read 1.000V (you might also use your ear or a tuner, of course) -- this time, we adjust the DAC code: turn the right encoder to change the output value to the desired value; push it, when done. tune the next octave.

- when done, push the encoder again, and you're back in the main programme. if not happy with the results (the extreme ends might need a little extra care / trim-pot adjustment), repeat.


 


