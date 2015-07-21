# firmware

## basic setup:

- first, if you don’t have it already, you need to install arduino/teensyduino (https://www.pjrc.com/teensy/teensyduino.html). Make sure you install the latest version.
- you then need to install three [libraries](https://github.com/mxmxmx/O_C/tree/master/software/libraries): one for the encoders (**rotaryplus**); **spi4teensy** (needed for the DAC) and **u8g_teensy** to drive the display. put them in your libraries folder and restart the arduino IDE.
- once the libraries are there, you should be able to compile the o_c firmware; upload it to your board. the display should come to life now:


![](https://farm8.staticflickr.com/7520/15839908268_0a8cf8c521_b.jpg)

## customization:

- adding scales. needs just two steps -- first, add the scale to `uint8_t scales[] = { ... ` in ASR.ino; then add the name (at the corresponding slot) to `const String abc[MAXSCALES] = { ... ` in meno.ino . 
- default is 7 notes / scale. if desired, this can be changed in ASR.ino -- `#define MAXNOTES 7` ; in this case, the scale array has to be adjusted accordingly, ie to match that max number.