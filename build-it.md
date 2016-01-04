# building the thing

### populate the board: 

- should be fairly straightforward: you can follow the values printed on the board. ignore the 3-pin header adjacent to the 2x14 teensy header, it's not needed; "Q" is where the four NPN transistors go. here is the [silkscreen](https://github.com/mxmxmx/O_C/blob/master/hardware/silkscreen_rev2c.pdf) (rev_2c).

- NB: **on rev2c boards**, the quad op amp is a MCP6004.

- on **pre-rev2c boards**, the quad op amp is a TL074. the four sot-23 parts in vicinity of the TL074 are the bat54s. 

- before installing the through-hole parts, check your soldering, especially around the dual op amps. some of the passives around them are a bit tricky to reach once the trimpots are in place. this is how it should look, with all the trimpots installed (pictured below is a rev2c pcb):

![](https://c2.staticflickr.com/6/5694/23848072780_bf8adec098_k.jpg)

- Vbias: the voltage divider (`47k*`, `47k*`) forming the bias voltage / determining the output range; it'll default to 1v25 = VREF/2, respectively -3v/6v output range. Also see [here](https://github.com/mxmxmx/O_C/wiki/hardware-basics#output).


============================================


- jacks: the jacks share the ground pad, facing each other:

![](https://farm8.staticflickr.com/7523/15841583607_9831411ac0_b.jpg)

- encoders: if using the bourns ones, they're not tall enough. you have to solder them onto the top side of the board, so that they line up with the jacks:

![](https://farm8.staticflickr.com/7481/15840079890_d7bf79a39f_b.jpg)

- OLED: use the upper connector; the OLED goes in between the two ^ marks -- ignore the right-most signal, that's MISO, which isn't needed for the display. also: **use a low profile socket!** you'll have to trim the pins somewhat so as to make things fit / line up with the other components (ie jacks, encoders):

![](https://farm8.staticflickr.com/7508/16027321145_e3c8ff81c2_b.jpg)

- ##if using an aluminium panel, make sure the OLED pins don't touch the panel! (ie cut them flush with the pcb)

- finally. prepare the teensy: **you have to cut one trace**:

![](http://www.teensypi.com/wp-content/gallery/teensy3-0/teensy3_0cut.png)