Ornaments & Crimes is free, open-source software (firmware) for the Ornament + Crime module. The licenses under which the software is released permit anyone to freely install and use the firmware on copies of the module, to modify it, and to provide copies to others. Third-party module manufacturers who re-use portions of the O+C software in their modules or devices should ensure that they meet the obligations imposed by the licenses under which the O+C source code is released - details are [here](https://github.com/mxmxmx/O_C/wiki/Licensing-of-Ornament(s)---and-Crime(s)).

### NB: The following instructions refer to the **extended** ornament**s** and crime**s** firmware.

- There are two ways of getting the firmware onto your module:
  - [Method A](https://github.com/mxmxmx/O_C/wiki/firmware#method-a-uploading-the-hex-file): upload a pre-compiled HEX file - this is easy and quick. or
  - [Method B](https://github.com/mxmxmx/O_C/wiki/firmware#method-b-compiling-the-firmware): install the Arduino IDE and the Teensyduino add-on and compile the code yourself. this option is required if you wanted to hack the code, etc.
- either way, you'll need: 
  - a micro usb cable. 
  - NB: the following steps assume that you have cut the **usb trace**. see [here](https://github.com/mxmxmx/O_C/wiki/build-it#finally-prepare-the-teensy).

## method A: uploading the HEX file

### step 1): install the Teensy Loader program

- the Teensy Loader is available at https://www.pjrc.com/teensy/loader.html

### step 2): download the binary HEX file

- download the latest released version of the Ornaments and Crimes firmware image file from https://github.com/patrickdowling/O_C/releases

### step 3): open the HEX file in the Teensy Loader

- open the HEX file in the Teensy Loader application
- make sure a USB cable is connected to the Teensy, and that the O+C module is powered up
- press the program push switch on the Teensy board (on the back of the O+C module)
- click the Program icon, or choose Program from the Operation menu in Teensy Loader
  - you should briefly see a progress bar as the firmware is uploaded
- click the reboot icon or chose Operation | Reboot
- your O+C should come to life
- proceed to Calibration

## method B: compiling the firmware:

### step 1): get the IDE

- if you don’t have it already, you need to install the [arduino IDE](https://www.arduino.cc/en/Main/Software) as well as the [teensyduino add-on](https://www.pjrc.com/teensy/td_download.html). Make sure you install a **compatible** version: at the time of writing, that's arduino 1.6.8 or 1.6.9 and teensyduino 1.30, respectively. (1.6.10 and later **won't** work, but throw a linker error. the fix will be merged into the code sooner or later.)

- with an eye to **step #2** below, when prompted during teensyduino installation procedure, choose to install the optional teensy **library** called **ADC**.

### step 2): install ADC library

- if you don't have it already (see above - it comes with teensyduino), you have to install this additional [library](https://github.com/pedvide/ADC). 

- an easy way to do so is by downloading the .zip file from github, then add it via the "library manager": 

  `Sketch` > `Include Library` > `Add .ZIP Library`

- or clone the repo (with git) and put the folder in your libraries folder.

### step 3): overclock

- NB: as of teensyduino 1.30, the option `120 MHz optimized (overclock)` is enabled by default; so the edits to boards.txt described below are no longer necessary.

- now, prepare to **overclock**. (overclocking is required to increase the SPI clock to 30MHz / make the firmware run properly). 

- to do so, find the file called **boards.txt**. on OSX, it lives in your Arduino.app folder: 

   `/Applications/Arduino.app/Contents/Java/hardware/teensy/avr/boards.txt `

  - (the path will be slightly different on linux or windows systems, of course).

  - now, **uncomment the line** that says: 

    `teensy31.menu.speed.120opt=120 MHz optimized (overclock)` 

  - (while you're at it, you may also want to change the optimization level: **-o2**)

    `teensy31.menu.speed.120opt.build.flags.optimize=-O2`

- restart the arduino IDE.

### step 4): clone or download the firmware source code repository to your computer
- clone from https://github.com/patrickdowling/O_C
- use the master branch (which is the default) - the master branch contains the latest "production" released code
- the develop and other branches contain bleeding-edge code which may or may not contain bugs
  
### step 5): compile

- once the libraries and the source code for Ornaments and Crimes are in place, you should be able to **compile** the Ornaments & Crimes firmware. Open the file called **o_c_REV.ino**. now make sure you:

      - 1) select teensy 3.2/3.1 in `Tools>Board`. and 
      - 2) select '120MHz optimzed (overclock)' in `Tools>CPU Speed`.

- things should look somewhat like this:

  ![pix](https://c2.staticflickr.com/2/1618/26563326745_d2d662877a_o.png)

- compile. and download to your board (since you've cut the usb trace, the module needs to be powered from your eurorack PSU): the display should come to life now.

- proceed to Calibration