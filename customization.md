## basic customization:

- adding scales. needs just two steps -- first, add the scale to `uint8_t scales[] = { ... ` in [ASR.ino](https://github.com/mxmxmx/O_C/blob/master/software/o_c_REV/ASR.ino#L27-49); then add the name (at the corresponding slot) to `const char *abc[MAXSCALES] = { ... ` in [menu.ino](https://github.com/mxmxmx/O_C/blob/master/software/o_c_REV/menu.ino#L25-46). 
- default is 7 notes / scale. if desired, this can be changed in ASR.ino -- `#define MAXNOTES 7` ; in this case, the scale array has to be adjusted accordingly, ie to match that max number.

- a quad quantizer mode should be easy to add on the basis of the default / ASR firmware; the latency should still be pretty ok (this is from the ASR, with no noticeable lag - blue channel is trigger pulse (~11Hz); the yellow channel is the ASR/DAC output (ie one channel thereof)):


![xx](https://farm4.staticflickr.com/3765/19902994532_e9d52f1e9c_b.jpg)

## usage: 

- in use, the thing essentially works like any old sample+hold module: feed a pulse into the leftmost digital input (**clk in**) and some signal (LFO, ADSR, etc) into the leftmost analog input (**sample in**).

- on receiving a/the clock, the DAC outputs will be updated, ASR-style: the current sample (`S(0)`) will be present at output A, the previous samples shifted down the remaining outputs (`S(-1) > B, S(-2) > C, S(-3) > D`). 

- select the scale by turning the left encoder; click to select. 

- move up or down an octave (or two or three) by pushing the buttons next to the display

- adjust quantization parameters by turning the right encoder; push to advance: 
      - **offset**: fine tune sample offset, this value will be added or subtracted to the incoming sample. 
      - **asr_index**: delay samples in ring buffer / where to tap the buffer of stored samples (1-64; total buffer length = 256); so with, say, index = i the outputs will update to `S(0) = A, S(-i*1) = B, S(-i*2) = C, S(-i*3) = D` (rather than `S(0) = A, S(-1) = B, S(-2) = C, S(-3) = D` (ie, zero delay)). 
      - **#/scale**: constrain notes in scale (2-7)
      - **attenuate/multiply**: scale incoming sample

- the remaining three CV inputs (bottom row, left side) map onto: **asr_index**, **#/scale** and **offset** (in octaves). those inputs are sampled at ~ 333 Hz; range is +/- 5V. 

- the remaining three **digital** inputs (top row, left side) are: **hold*, octave up (**oct+**), and octave down (**oct-**), respectively. whenever **hold** is high, incoming samples are ignored, instead the outputs cycle through what's in the buffer (use asr_index to move in that buffer). 'octave up' and 'octave down' just do that, ie move the output by +/- 12 semitones.
 
- here's a basic run down of the i/o:

![](https://c2.staticflickr.com/8/7566/15926879090_210e06f604_b.jpg)