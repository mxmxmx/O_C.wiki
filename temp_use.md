## dual sequencer

dual quantized sequencer

### Inputs and outputs
|I/O|Function| - |
|---|---|---|
|TR1|clock input #1| - |
|TR2|reset/mute #1| - |
|TR3|clock input #2| - |
|TR4|reset/mute #2| - |
|CV1| (mappable) | - |
|CV2| (mappable) | - |
|CV3| (mappable) | - |
|CV4| (mappable) | - |
|A, B| CV outputs #1, #2| - |
|C, D| aux outputs #1, #2 (default to gate output)| - |

### Controls:

#### main menu
|Control|Function|
|---|---|
|Left encoder (turn)| select channel |
|Left encoder (press)| re-sync channels (reset)|
|Left encoder (long press)| copy selected scale to other channel |
|Right encoder (turn)| Navigation mode: move up and down through the menu items. Edit mode: increase or decrease the value being edited |
|Right encoder (press)| Toggle between menu navigation (selection) mode and value editing mode |
|Right encoder (long press)| app selection menu|
|Up button| Transpose up: one octave (parameter menu)|
|Down button | Transpose down: one octave (parameter menu)|
|Up button (long press)| screensaver |
|Down button (long press) | CV menu |

### CV menu
- **enter** the CV menu by holding down the `down` button for > 2 seconds. 
- use the `right` encoder to assign CV input channels 1-4 to a channel parameter (currently available parameters are: `transposition` (in octaves), `scale mask`, `sequence number` (1-4), `pulsewidth`, and `multiplier/divisor`.
- **return** to the main menu by either pressing the `up` or `down` buttons, or by moving the cursor to an empty field and then pressing the `right` encoder button.
- clear all mappings (per channel) by long pressing the `down` button (in CV menu)

|Control|Function|
|---|---|
|Left encoder (turn)| select channel |
|Left encoder (press)| re-sync channels (reset)|
|Left encoder (long press)| copy selected scale to other channel |
|Right encoder (turn)| Navigation mode: move up and down through the menu items. Edit mode: increase or decrease the value being edited |
|Right encoder (press)| toggle editing mode, if applicable; return to main menu otherwise |
|Right encoder (long press)| app selection menu|
|Up button| return to main menu |
|Down button | return to main menu |
|Up button (long press)| screensaver |
|Down button (long press) | clear CV mappings |

#### sequence editor
|Control|Function|
|---|---|
|Left encoder (turn)| select step |
|Left encoder (press)| activate/de-active step |
|Right encoder (turn)| adjust pitch in semitones; **hold left encoder** while turning to fine-tune; adjust sequence **length** by pointing the cursor to the far right, then turn |
|Right encoder (press)| exit editor |
|Up button| go to next sequence (edit 'offline') |
|Down button| go to previous sequence (edit 'offline') |
|Left encoder (long press)| **copy** selected pattern |
|Down button long press | **paste** previously copied sequence |
|Down button **and** Left encoder long press | **clear** sequence |
|Right encoder (long press)| -- (app selection menu) |
|Up button long press | -- (screensaver) |

### Available settings (per-channel)
|Setting | Meaning |
|---|---|
|`scale`| current scale |  
|`--> edit` | edit scale mask (for details see [here](#active-note-scale-mask-and-scale-editing)) |
|`sequence #` | select sequence #1 - #4|
|`--> edit `| edit sequence |
|`playmode`| chain sequences, and/or advance by trigger |
|`mult/div`| clock multiplier / divider |
| `mode` | aux channel output: gate, copy |
|`--> pw` | pulse-width of triggers at C/D outputs (gate mode) |
|`--> aux +/-` |  offset at C/D outputs (in octaves) (copy mode) |
| `reset/mute` | select reset/mute source (mute being more like 'pause') |
| `clock src` | choose channel clock source (TR1 or TR3) |
