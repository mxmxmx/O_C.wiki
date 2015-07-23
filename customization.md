## basic customization:

- adding scales. needs just two steps -- first, add the scale to `uint8_t scales[] = { ... ` in [ASR.ino](https://github.com/mxmxmx/O_C/blob/master/software/o_c_REV/ASR.ino#L27-49); then add the name (at the corresponding slot) to `const String abc[MAXSCALES] = { ... ` in [menu.ino](https://github.com/mxmxmx/O_C/blob/master/software/o_c_REV/menu.ino#L25-46). 
- default is 7 notes / scale. if desired, this can be changed in ASR.ino -- `#define MAXNOTES 7` ; in this case, the scale array has to be adjusted accordingly, ie to match that max number.

- a quad quantizer mode should be easy to add on the basis of the default / ASR firmware; the latency should still be pretty ok (this is from the ASR, with no noticeable lag - blue channel is trigger pulse (~11Hz); the yellow channel is the ASR/DAC output (ie one channel thereof)):


![xx](https://farm4.staticflickr.com/3765/19902994532_e9d52f1e9c_b.jpg)

## usage: 

here's a basic run down of the i/o (ignore the 'bipolar switch', it's obsolete)

![](https://farm8.staticflickr.com/7566/15926879090_673f8eb527_c.jpg)