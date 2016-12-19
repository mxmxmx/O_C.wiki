# dual quantizer

- works mostly similar to QQ mode, except there's only **two channels**. channel #1 defaults to: `TR1` (main clock), `CV1` (sample in), `output A` (quantizer #1 out), `output C` (trigger out #1). channel #2 defaults to: `output B` (quantizer #2 out), `output D` (trigger out #2).
- here's the i/o mapping (shown in blue is channel `#2` (with labels); channel `#1` (red) comes with symmetrical layout):

  <img src="https://c2.staticflickr.com/6/5808/31064395430_8af7338534_o.png" width="70%">

- the main difference to QQ is: in DQ, each channel comes with **four editable scale 'slots'** (= `scale #`). each of these slots `s#1 - s#4` can be mapped to any of the available preset and user scales and/or scale masks (via the main menu or scale editor); the four slots can then be sequenced by using either a clock signal (see the `seq mode` parameter), or modulated by using CV inputs `CV2` and `CV4`, respectively (see the `CV aux.` parameter). (as things are, `TR2` and `CV2` are hardcoded to service channel #1, `TR4` and `CV4` to service channel #2).
- `TR2` and `TR4` can be used to **cycle** through either 2, 3, or 4 scale slots (= `seq mode` settings `TR+1`, `TR+2`, `TR+3`)
- setting the `CV aux.` parameter to `scl#` (= scale #) allows to modulate the scale slot parameter with a CV signal applied to `CV2` (channel #1) or `CV4` (channel #2); alternatively, `CV aux.` can be routed to `root`, `mask` (= scale mask), `trns` (= transpose/semitones), or `oct` (transpose/octaves).
- when `trigger source` = `TR1` - `TR4`, the aux. outputs (C, D) simply pass through the main trigger signal (see `--> pw` settings); when set to `continuous`, the aux. output goes high if/when the note **changes** (= trigger-on-note-change). the aux. outputs can alternatively output a transposed copy of the main channel CV (`aux.output` = `copy`), or output said CV, delayed by one clock (`aux.output` = `asr`).     

### Inputs and outputs
|I/O|Function| - |
|---|---|---|
|TR1|clock input #1| - |
|TR2|scale sequencer clock #1| - |
|TR3|clock input #2| - |
|TR4|scale sequencer clock #2| - |
|CV1| sample in # 1| - |
|CV2| (mappable) | - |
|CV3| sample in # 2 | - |
|CV4| (mappable) | - |
|A, B| CV outputs #1, #2| - |
|C, D| aux outputs #1, #2 (default to gate output)| - |

### Available settings (per-channel)
|Setting | Meaning |
|---|---|
|`scale`| current scale |  
|`scale #`| selected scale slot (`#1` - `#4`) |  
|`--> edit` | edit scale mask (for details see QQ) |
|`seq mode`| advance scale slots via trigger input (`TR2` or `TR4`) |
|`root`| root note |
|`CV source`| sample input |
|`CV aux.`| aux CV input destination: `scale #`, `root`, `transpose`, `octave`, `mask` |
|`trigger source`| main trigger source: `TR1` - `TR4 `, `cnt+`, `cnt-` (†)|
|`--> latency`| quantization latency (default: 60 us)|
|`octave`| offset in octaves |
|`transpose`| offset in semitones |
| `aux.output` | aux channel output: `gate`, `copy`, `asr` (††) |
|`--> pw` | pulse-width of triggers at C/D outputs (`gate` mode) |
|`--> aux +/-` |  offset at C/D outputs (in octaves) (`copy` and `asr` modes) |

- notes:
  - (†) `cnt+` and `cnt-`= continuous quantization; in this case, a gate applied to `TR1` resp. `TR3` will shift the pitch up (`cnt+`) or down (`cnt-`) by one octave. 
  - (††) `copy` simply duplicates the main channel output to the aux channel output. `asr` does the same, but delayed by one clock.

### Controls:

#### main menu
|Control|Function|
|---|---|
|Left encoder (turn)| select channel |
|Left encoder (press)| toggle channel |
|Left encoder (long press)| copy selected scale/mask to _all_ channels/slots |
|Right encoder (turn)| Navigation mode: move up and down through the menu items. Edit mode: increase or decrease the value being edited |
|Right encoder (press)| Toggle between menu navigation (selection) mode and value editing mode |
|Right encoder (long press)| app selection menu |
|Up button| Transpose up: one octave (parameter menu)|
|Down button | Transpose down: one octave (parameter menu)|
|Up button (long press)| screensaver |
|Down button (long press) | - |

#### scale editor

- works **mostly** the same (as in the other quantizing modes). notably, the up and down buttons behave differently (= cycle through scale slots), as does the right encoder (= scale select).

|Control|Function|
|---|---|
|Left encoder (turn)| select note |
|Left encoder (press)| activate/de-active note |
|Right encoder (turn)| **select scale** |
|Right encoder (press)| exit editor |
|Up button| **go to next scale slot** (edit 'offline') |
|Down button| **go to previous scale slot** (edit 'offline') |
|Right encoder (long press)| -- (app selection menu) |
|Up button long press | -- (screensaver) |


# dual quantizing sequencer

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
