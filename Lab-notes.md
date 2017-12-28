## Background
I've started this project wanting to use some arcade buttons that I had lying around but the sheer estimated size of the timer was too big to fit on my kitchen bench. I've therefore scaled it down to a more suitable form factor, and that is why this is the documentation for the "Mini" model.

This is my first electronics project and I haven't been soldering much at all since high school, and I opted to only use through whole components. That had some implications where the part I selected are not the most modern, and are not as energy efficient as I would like. As a matter of fact, trying to be smart about energy usage have been the most challenging and fun part of the project. 


## From breadboard to completed product

I stared off by making multiple prototypes on breadboards. Having multiple breadboards for multiple experiments is highly recommended and don't skimp on the quality of the breadboards. I ended up using this three lane breadboard:
![Breadboard](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/history-breadboard.jpg)

The bottom part is the first working breadboard prototype, while the upper part is some leftovers after a previous experiment using the ATmega328. Notice that I've soldered the boost converter to a piece of protoboard because I was tired of recreating / moving all of those parts around to multiple bread boards.

The next step was to create a more permanent prototype and this is the result:
![Protoboard](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/history-protoboard.jpg)

I've printed an enclosure that works, but the form factor is not what I wanted. The next step was therefore to design a PCB and this is revision 01:
![PCB Revision 01](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/history-pcb-rev01.jpg)

I was able to get this working, but it had a couple of issues:
* I had switched two of the lines between ATTiny and the display driver in the schematic. This could be fixed in software, but the fix had a minor issue in that the lights were no longer turned on during programming (it is nice to see all lights turn on while programming the chip).
* I did not include the component values on the silk screen, and had to look at the schematics while soldering the components to the board.
* The display is not centered. This result in a larger enclosure than necessary to preserve symetry. 
* It was too big. The horizontal length is not an issue but the width require a larger enclosure than necessary.

I fixed these issues in revision 02 of the board, and here is the final result:
![Arcade Kitchen Timer Mini](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/arcade-kitchen-timer-mini.jpg)

Bottom part displaying rubber feed and compartment for Allen key:
![Arcade Kitchen Timer Mini Bottom](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/arcade-kitchen-timer-mini-bottom.jpg)

Open enclosure:
![Arcade Kitchen Timer Mini Open](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/arcade-kitchen-timer-mini-open.jpg)


## Trial and errors

These are a couple of eye openers that I had to discover for myself while working on this project.

### Using breadboard for prototyping

Breadboards are not created equal, and some of the cheap ones I bought fooled me multiple times by having bad connections on some of the pins. 

### Multiplexing 7 segment displays using Arduino IO

* I tried the feature rich 7-segment display controller library [SevSeg](https://github.com/DeanIsMe/SevSeg), but it resulted in visible flickering
* Tried to write an optimized driver logic, but a faster implementation resulted in ghosting instead of flickering. 

Until...

* A noob moment when I realized that even if we talk about digital logic, transition between the two states are not immediate. Instead of having a clean implementation that:
  1. Select next digit by disabling current and enabling next
  2. Enable and disable segments representing that digit
  3. Goto 1
I of course had to enable the segments after the previous segment was disabled but before the next one was enabled.

Here are two screenshots from my oscilloscope illustrating the issue. This is using a common diode (led low to enable) 4 digit 7 segment led, with the the two first digit selectors on channel 1 and 2 and the two first led segments on channel 3 and 4.

Example with ghosting shows that I enable digit 2 (cyan) before turning off segment 2 (blue):
![Visible ghosting](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/issue-display-ghosting.png)
This is however how it has to be done by first disable digit 1, then turn the correct led segments on, and then enable digit 2:
![No ghosting](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/issue-display-no-ghosting.png)


Even without ghosting, I knew that using Arduino IO to drive the 4 digit 7 segment display was not the best option, and opted to use the MAX7219. That freed up a lot of IO pins and I could run my project on an ATTiny85.


### Power consumption

As stated earlier, the older through hole parts are not as energy efficient as their modern counterparts. I did consider using 4 AA batteries or a 9V battery and a 5V power regulator instead of going for 2 AA and a boost converter. The latter option was however more challenging and the main goal of this project is to learn more about electronics so that is why I chose that option.

The ATTiny has a sleep mode and both input buttons are capable of waking it up from sleep. The inputs are connected to pin A2 and both buttons need voltage dividers of above 2.5 V to be able to trigger the wake interrupt. The display driver also has a sleep mode, but it basically just turns of all of the leds. The chip is still active and preserve the state of the digits. I don't need this and used the fact that the load pin is normally high to power the display driver using  a transistor. Adding a 10uF capacitor seems to do the trick when load pin is pulled low while refreshing the display. This interfered with programming the chip, and I added a jumper to disconnect this use of the load pin while still being able to power the display from VCC. 

Disclaimer: I'm writing this one week after completing the project, and I'm not sure about how energy efficient the design really is. I may have to revisit it in a few months after using it on a day to day basis and possibly after connecting it to a data logger to measure power consumption while in use and sleep. 
