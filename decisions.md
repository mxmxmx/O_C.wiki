#decisions, decisions

###outputs/DAC

before building up things + sourcing parts, here's a basic decision you need to make; namely, how should the output stage behave?

there's three basic options:  output range is

- selectable by jumper: 0/+10v **or** -5v/+5v
- selectable by pcb mount switch: 0/+10v << >> -5v/+5v
- adjustable by trimpot : -2v/+8v (say)

the first option has the advantage that it's flexible and straightforward; the second offers much the same, but you have the switch accessible at the panel; the third doesn't have that flexibility but it offers ways to calibrate the output stage in a 'nicer' / proper way (specifically, it allows to adjust the offset. --- for all practical purposes it doesn't matter a great deal, as we're using a lookup table anyways. if you want to have truly zero offset though, option 3 will be it.). **note that obviously that'll have implications re: panel design**

this is the circuit we're looking at (not all caps are shown):

![](https://farm8.staticflickr.com/7518/15346231313_41df496655_h.jpg)


the first op amp provides the (negative) offset (and 2x gain), the second one is 2x gain again, with some fine tuning (all this could be had simpler, with just one op amp, but this is how i did it here).  there's a few things to note. first, note the resistors are all 10k (except the one 9k1+trimpot), so you could use pretty much any resistor value, what counts isn't the absolute value but how precise those values are (not too large/small of course; also the cap may need adjustment). you often can get weird values of 0.1% resistors on ebay for cheap, so that'll be an alternative to matching 0805 parts. second, the part on the lower left: **that's where you can put either the jumper, subminiature switch, or the (cermet type/'inline') trimpot** (*): the footprint is 3 pin / 2.54mm, so either of those can be fitted.


( * ) it needs to be really miniature, like this one: 

![](https://farm8.staticflickr.com/7516/15780258497_9d941f9715_t.jpg)


###inputs/ADC

- mods: lm4040; resistor changes
- input V/oct [change to 3v3]
