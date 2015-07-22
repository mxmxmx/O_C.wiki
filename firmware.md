# firmware

## basic setup:

- first, if you don’t have it already, you need to install arduino/teensyduino (https://www.pjrc.com/teensy/teensyduino.html). Make sure you install the latest versions.
- you then need to install three [libraries](https://github.com/mxmxmx/O_C/tree/master/software/libraries): one for the encoders (**rotaryplus**); **spi4teensy** (needed for the DAC) and **u8g_teensy** to drive the display. put them in your libraries folder and restart the arduino IDE.
- once the libraries are there, you should be able to compile the [o_c firmware](https://github.com/mxmxmx/O_C/tree/master/software/o_c_REV) (make sure you select teensy 3.1 in Tools>Board); download to your board. the display should come to life now:

![](https://farm8.staticflickr.com/7520/15839908268_0a8cf8c521_b.jpg)

- for best performance, compile the firmware with '120MHz optimzed (overclock)' (in Tools>CPU Speed). to do so, find the teensy boards.txt file and uncomment the line that says `teensy31.menu.speed.120opt=120 MHz optimized (overclock)`. (on osx, boards.txt can be found in your Arduino.app folder: eg /Applications/Arduino_XXXX.app/Contents/Java/hardware/teensy/avr/boards.txt ; that'll be different on other OSs) 

## customization:

- adding scales. needs just two steps -- first, add the scale to `uint8_t scales[] = { ... ` in ASR.ino; then add the name (at the corresponding slot) to `const String abc[MAXSCALES] = { ... ` in meno.ino . 
- default is 7 notes / scale. if desired, this can be changed in ASR.ino -- `#define MAXNOTES 7` ; in this case, the scale array has to be adjusted accordingly, ie to match that max number.

- a quad quantizer mode should be easy to add on the basis of the default / ASR firmware; the latency should still be pretty ok (this is from the ASR, with no noticeable lag - blue channel is trigger pulse (~12Hz); the yellow channel is the ASR/DAC output (ie one channel thereof)):


![xx](https://farm4.staticflickr.com/3765/19902994532_8d30fd749b_c.jpg)