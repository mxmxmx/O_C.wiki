##PCB versions:

###NB: prior to version `2.c`, the input stage was TL074+BAT54s, not a MCP6004. see [here for the legacy BOM](https://github.com/mxmxmx/O_C/wiki/BOM_legacy)


###rev 2.d (04/2016) 

- colour: red, labelled `rev 2.d`
- make everything 0805
- move 10n caps into feedback loop 
- works with the current firmware

###rev 2.c (12/2015) 

- colour: yellow, labelled `rev 2.c`
- move mounting hole -> improve mechanical stability
- ditch pull-up resistors (for switches, triggers)
- **replace TL074/bat54s with MCP6004**
- works with the current firmware

###rev 2.b (07/2015)

- colour: yellow, labelled `rev.2`
- ditch adafruit OLED header
- works with the current firmware

###rev 2.a (05/2015)

- colour: yellow, labelled `rev.2`
- change output stage (replace trimpot with divider).
- works with the current firmware

###rev 1 (11/2014)

- colour: yellow, labelled `rev.1`
- output stage with offset trimpot: needs **modification** of the output stage to work with the current firmware.