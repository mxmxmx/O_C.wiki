#decisions, decisions

###outputs/DAC

before building up things + sourcing parts, here's a basic decision you need to make; namely, how should the output stage behave?

there's three basic options:  output range is

- selectable by jumper: 0/+10v **or** -5v/+5v
- selectable by pcb mount switch: 0/+10v // -5v/+5v
- adjustable by trimpot : -2v/+8v (say)

the first option has the advantage that it's flexible and straightforward; the second offers much the same, but you have the switch accessible at the panel; the third doesn't have that flexibility but it offers ways to calibrate the output stage in a 'nicer' way (specifically, the offset. --- for all practical purposes it doesn't matter a great deal, as we're using a lookup table anyways. if you want to have zero offset though, option 3 will be it.)

this is the circuit we're looking at:

![](https://farm8.staticflickr.com/7518/15346231313_41df496655_h.jpg)


there's a few things to note. 

###inputs/ADC

- mods: lm4040; resistor changes
- input V/oct [change to 3v3]
