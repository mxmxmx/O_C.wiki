#calibration:


- there's a little calibration menu, which is entered by keeping the left encoder pushed down during start up. on the display, something like this should appear: 

`--> calibrate:`

`use encoder (R)`

`switch left pos.`

- also you'll need: a good multimeter.

- if installed, the panel switch should be in the left position (unipolar). it'll work much the same if you opted for bipolar, just subtract 5.000v (in each step); when using a trim-able offset, this needs to be adjusted first. here's the trimpots in question (the mapping is #1: top left; #2: top right; etc):

![](https://farm8.staticflickr.com/7504/16025475221_d2666fe03c_b.jpg)


- 1/ adjusting the offset (if applicable). in the first menu page, turn the trimpot to take the offset to 0.000V, or as close as it gets:

![](https://farm8.staticflickr.com/7489/15840079730_16b3bbd7d4_b.jpg)


- 2/ when done (or you install a switch/jumper), push the right encoder to continue. you'll see something like:

`trim center value:`

`- > 5.000V`

`use trimpots!`

- 3/ in this first step, we use the four **trimpots** to adjust the four outputs (each), to get the gain approx. right. (the fifth is for the ADC, we'll do that later; the sixth, if present, is the offset. (the DAC code may also be adjusted in this step, but normally this should not be necessary). adjust until your (hopefully good) multimeter sees ~ 5.000V at each output. push the encoder when done.

- the next few steps are all identical:

`trim to 1 volts`

`--> 1.000V / 6553`

`use encoder!`

- use your multimeter to adjust output A to read 1.000V (you might also use your ear or a tuner, of course) -- **this time, we adjust the DAC code** (if necessary): turn the right encoder to change the output value to the desired value; push it, when done. tune the next octave. for instance:

![](https://farm8.staticflickr.com/7551/15841280319_d41dd15e3e_b.jpg)

- when done, push the encoder again, and you're back in the main programme. if not happy with the results (the extreme ends might need a little extra care / trim-pot adjustment), repeat.


 

