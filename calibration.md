#calibration:

- adjust the gain, DAC code and CV offset. you'll need: a good multimeter (ideally, 40000 counts +).

- there's a little calibration menu, which is entered by keeping the left encoder pushed down during start up. on the display, something like this should appear: 

`--> calibrate:`

etc.

- the procedure is fairly straightforward; there's three steps to it:

## step 1: calibrate gain. 

- now push the right encoder to continue. you'll see something like:

`trim to 0 volts`

- push the right encoder again, and you'll see `trim to -3v volts`; push it again, you'll see `trim to -2v volts` etc. pushing the left encoder will take you back one step; you should also see the CV outputs move up and down by approx. 1 volt. ignore what else is being said on the display for the time being. **at this point, we'd like to adjust the gain, so that 1v steps are seen at the outputs**: calibrate one output at a time, **using the respective trimpot** on the back (see pic below). go back and forth in the menu until the steps are close to being 1v apart. don't worry if the distance isn't exactly 1.0000v and don't worry about offset (eg 2.0034v, 3.0042v,...), we'll take care of that later; here we're interested in getting it **pretty much right**. when done, proceed to step 2.

![](https://farm1.staticflickr.com/490/19885560256_8f1951cc40_b.jpg)

- the channels map to the panel as follows: A (top left), B (top right), C (bottom right), D (bottom left).


## step 2: fine tuning. 

- in this second step, **we use the encoder (right) to adjust the DAC code**, to get rid of any offsets. go back to the first menu page (`trim to 0 volts`) and turn the encoder until you see 0.0000v with your multimeter (+/- 0.0001v, ish). push the encoder when done; now trim to -3.000v, etc. (6.000v is the last entry )

for instance:

![](https://farm8.staticflickr.com/7551/15841280319_d41dd15e3e_b.jpg)

## step 3: calibrate CV offset. 

- when done with the DAC outputs, we'll calibrate the CV (input) offset. that's the menu page saying `trim CV offset` ... make sure nothing is connected to the ADC inputs!

- step 1: turn the trimpot ('cv offset') until the numbers are equal. (if you can't manage, chances are that something's iffy with your input stage... check the soldering.). push the encoder when done.

- step 2: now we'll fine-tune the 4 inputs, again with the encoder. turn the encoder until you see ~ 0 on the display; the number might flip occasionally, but not much. push the encoder, and tune the next input. etc

## final step: save settings:

- the last menu page reads: `done?`. if done, push the right encoder again to save the DAC code and offsets to the EEPROM, and you're back in the main programme. 


 